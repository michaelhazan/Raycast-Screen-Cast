# Screen Casting Changelog

## [Initial Version] - {PR_MERGE_DATE}

- Cast Screen: low-latency screen mirroring to Google Cast devices (Cast Streaming, like Chrome), with a video-stream fallback
- Native screen capture for Google Cast mirroring (ScreenCaptureKit + VideoToolbox): 60 fps, GPU scaling, key frames on request, adaptive bitrate, and a still screen sends almost nothing
- Your Mac's audio is cast along with the screen (Opus), with an Audio preference to turn it off; the sound plays on the device instead of the Mac, and the Mac's volume and mute control the device's volume
- Frame Rate preference (60 / 30 fps); the device's own limits on size, frame rate and bitrate are respected
- Latency preference (Auto / Lowest / Balanced / Smooth); Auto adjusts the device buffer live from packet loss and ack times; frames sent as soon as they're encoded
- Cast Screen: mirror the display to DLNA smart TVs and Roku
- AirPlay (macOS) and Miracast (Windows) displays listed with a handoff to system mirroring
- Stop Casting: stop the stream and close the receiver app
- Google Cast devices asleep on Wi-Fi power save get up to 20 s to wake before casting gives up
- No external dependencies: Google Cast mirroring needs no download; for the video stream, the screen encoder is downloaded and verified automatically on first use
- Works on macOS (Windows support is untested and not yet listed)
- Stream is only reachable by the chosen Cast device (interface-bound, random port, per-session token)
