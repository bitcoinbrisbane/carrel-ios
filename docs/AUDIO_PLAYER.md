# Listen mode: a podcast-style player

Any LBRY stream can be played as audio. This adds a player that keeps going when you leave a screen or lock the phone, lock-screen controls, chapters, a queue, speed and sleep timer settings, and a "Shows" view of the channels you follow. It covers #22 (background audio and lock-screen controls) and gets #21 (picture-in-picture) most of the way there.

## Screens

The mocks are on the design canvas **"Carrel — Audio Player"**: <https://claude.ai/artifact/HYN4CQaFjoyxw2bLwuei11>. The source for each screen is in [`docs/mocks/audio-player/`](mocks/audio-player/), as one `.dc.html` file per screen plus `canvas.json`.

| Screen | File | What it shows |
|---|---|---|
| Now Playing | `Main.dc.html` | An Audio/Video switch, cover art with the current chapter, title and channel, like (feeds the taste profile), a progress bar split into chapters, speed, back 15 s and forward 30 s, play/pause, sleep timer, output device, Tip LBC, downloaded state, and a Chapters/Up next button |
| Home and mini player | `MiniPlayer.dc.html` | A "Listen" chip on Home, a Continue listening row, New from your shows, and a mini player docked above the tab bar (tap it to open Now Playing) |
| Chapters and Up next | `Queue.dc.html` | Chapters taken from the timestamps in the description (tap one to jump to it), a queue you can reorder and clear, and Autoplay from your taste profile |
| Library, Shows | `Shows.dc.html` | A Videos / Shows / Downloads switch, followed channels as shows with counts of new episodes, and the latest episodes with progress and download state |
| Playback options | `Options.dc.html` | Speed (remembered for each channel), sleep timer (including end of chapter and end of episode), Skip silence, Voice boost, and Keep playing when locked |

The design keeps the five existing tabs. Listening lives on Home (the Listen chip) and in Library (Shows), not in a new tab.

## How playback works today

- `ClaimDetailView` makes its own `AVPlayer`, shows it with `VideoPlayer`, and stops it in `.onDisappear`. Playback ends as soon as you leave the page.
- `ShortsView` has a second, separate `AVPlayer` drawn on an `AVPlayerLayer`.
- Resume position and progress go through `model.recordProgress` every 10 s into `UserLibrary.history`. Continue listening can reuse this as it is.
- Downloads already cover files and HLS (`DownloadManager.startHLS`), and there is a Wi-Fi-only setting.
- **Watch out:** `Carrel/Info.plist` lists `UIBackgroundModes: audio`, but `project.yml` has that line commented out (pointing to #22). `Info.plist` is generated from `project.yml`, so the next time `xcodegen` runs it will drop the mode. Turn it back on in `project.yml` in the same PR as background playback, so App Review sees the mode next to a feature that actually uses it.

## Architecture

### 1. One shared player: `PlaybackController`

Add an `@Observable @MainActor final class PlaybackController` to `AppModel`, next to `downloads` and `wallet`. It owns the app's only `AVQueuePlayer`. Views no longer create players; they tell the controller what to play.

```swift
@Observable @MainActor
final class PlaybackController {
    enum Mode { case video, audio }
    private(set) var current: Claim?
    private(set) var queue: [Claim] = []
    private(set) var isPlaying = false
    private(set) var position: Double = 0
    private(set) var duration: Double?
    private(set) var chapters: [Chapter] = []
    var mode: Mode = .video
    var rate: Float = 1.0          // remembered for each channel
    var sleepTimer: SleepTimer?    // .minutes(n), .endOfChapter, .endOfEpisode

    let player = AVQueuePlayer()

    func play(_ claim: Claim, from: Double? = nil) async
    func enqueue(_ claim: Claim, next: Bool = false)
    func toggle(); func skip(by seconds: Double); func seek(to seconds: Double)
    func jump(to chapter: Chapter)
}
```

- It finds the URL the same way `ClaimDetailView.load()` does now: a downloaded file if there is one, otherwise `client.streamingURL`, then it seeks to `library.resumePosition`.
- One periodic time observer handles three things: saving progress through `model.recordProgress`, updating the current chapter, and checking the sleep timer.
- `ClaimDetailView` puts `VideoPlayer(player: model.playback.player)` into its 16:9 frame and stops calling `stop()` when it disappears. Leaving the page hands playback to the mini player.
- Shorts keeps its own short-lived player (clips that autoplay and loop are a different job), but pauses the shared player when Shorts appears.

### 2. Background audio and lock-screen controls (#22)

- `AVAudioSession.sharedInstance().setCategory(.playback, mode: mode == .audio ? .spokenAudio : .moviePlayback)` and `setActive(true)` when playback starts.
- Turn `UIBackgroundModes: [audio]` back on in `project.yml`, then run `xcodegen`.
- When the app goes to the background, or Audio is selected, set the `AVPlayerLayer`/`VideoPlayer`'s player to `nil` so the video track stops drawing and the audio keeps playing. Attach it again when the app comes back to the foreground.
- `MPNowPlayingInfoCenter`: title, channel, artwork (the claim thumbnail, cached), duration, elapsed time, rate, and chapter title.
- `MPRemoteCommandCenter`: play, pause and toggle, `skipBackwardCommand` (15 s), `skipForwardCommand` (30 s), `changePlaybackPositionCommand`, `changePlaybackRateCommand`, and `nextTrackCommand` to move through the queue.
- Handle `AVAudioSession.interruptionNotification` (calls, Siri) and `routeChangeNotification` (pause when headphones are unplugged).
- Apple TV gets Now Playing and Siri Remote controls from the same code, so `PlaybackController` should live where `CarrelTV` can share it.

### 3. Audio only and data use

LBRY streams are usually muxed MP4, so choosing **Audio** does not download any less. It only saves battery and screen. Two ways to make listening lighter:

- **HLS streams:** pick the audio-only or lowest-bitrate variant with `AVPlayerItem.preferredPeakBitRate` when `mode == .audio`.
- **Downloads:** an "Audio only" download option that exports with `AVAssetExportSession` (`AVAssetExportPresetAppleM4A`) after the file arrives, then deletes the video. An episode becomes a few tens of MB instead of hundreds. This needs a `kind` field on `DownloadRecord`.

### 4. Chapters (`LBRYKit/Text/ChapterParser.swift`)

- Parse lines in the description that start with a timestamp (`0:00 Intro`, `12:34 - Topic`, `1:02:03 Topic`), the same convention YouTube uses. Only accept them when the first one is `0:00` and the times go up, so random times in the text aren't read as chapters.
- `public struct Chapter: Equatable { let start: Double; let title: String }`, plus `ChapterParser.chapters(in:duration:)`.
- Add tests in `LBRYKitTests`, next to `LinkifierTests`. Linkifier can also make timestamps in the description tappable seek links.

### 5. Queue, Autoplay and the sleep timer

- The queue lives in `PlaybackController`, with "Play next" and "Add to queue" in each row's menu.
- Autoplay: when the queue runs out, take the next item from `HomeFeed` / `FeedRanker`, using what's already there for For you.
- Sleep timer: after `n` minutes, at the next chapter boundary, or at the end of the item. Fade the volume over the last 5 s, then pause.

### 6. Speed, Skip silence, Voice boost

- Speed: `player.rate` with `currentItem.audioTimePitchAlgorithm = .timeDomain` so voices don't change pitch. Save it for each channel (`[channelID: Float]`) in `Persistence.swift`.
- Skip silence and Voice boost need an audio tap (`MTAudioProcessingTap` on an `AVAudioMix`) or switching to `AVAudioEngine` for audio-only items. This is the riskiest piece, so it comes last, behind a feature flag.

### 7. Mini player

- iOS 17 is the deployment target, so use a custom bar above the `TabView` (an overlay or `safeAreaInset(edge: .bottom)` on each tab's content) that shows when `playback.current != nil`.
- On iOS 26+, `TabView`'s `.tabViewBottomAccessory` gives the system placement. Use it with `if #available`.
- Tapping the bar opens Now Playing as a full-screen cover. Swiping down closes it.

### 8. Shows (Library)

- Shows = `library.following`. Get new episodes with `claim_search` (`channel_ids`, `order_by: release_time`, `stream_types: [video, audio]`), making one batched call for every followed channel.
- Counts of new episodes: save `lastOpened` for each channel and count releases after it.
- Auto-download on Wi-Fi: the newest unplayed episode for each show, an opt-in setting for each show, using the Wi-Fi-only rule `DownloadManager` already has.
- Pure audio claims (`stream_type: audio`, from LBRY podcasters) open straight into Audio mode.

## Phases

**Phase 1: the player keeps going (closes #22)**
- [ ] `PlaybackController` in `AppModel`. `ClaimDetailView` uses it and no longer stops on disappear.
- [ ] Audio session, `UIBackgroundModes: [audio]` back in `project.yml`, and the layer detached in the background
- [ ] Now Playing info, remote commands, and interruption and route handling
- [ ] Mini player above the tab bar, opening a first version of Now Playing (art, title, progress bar, ±15/30, play/pause)

**Phase 2: the podcast features**
- [ ] `ChapterParser` with tests. Chapters on the progress bar and the Chapters list.
- [ ] Queue: Play next, Add to queue, reorder, clear. Autoplay from the feed.
- [ ] Speed (remembered for each channel) and sleep timer
- [ ] Audio/Video switch. Lowest bitrate in Audio mode for HLS.
- [ ] Picture-in-picture from the same player (#21)

**Phase 3: Shows and offline**
- [ ] Library: Videos / Shows / Downloads, counts of new episodes, the latest-episodes list
- [ ] The Listen chip on Home and the Continue listening row
- [ ] Audio-only downloads (M4A export) and auto-download for each show on Wi-Fi
- [ ] Apple TV: Now Playing and remote controls through the shared controller

**Phase 4: polish (behind a flag)**
- [ ] Skip silence and Voice boost
- [ ] CarPlay audio app (needs the CarPlay audio entitlement from Apple)

## Open questions

- Should Listen get its own tab later, or stay as a chip on Home and the Shows view in Library?
- Should Autoplay use the For you ranking, or stay within the current channel first?
- Should likes made in the player count the same as likes in Shorts in `TasteProfile`?
