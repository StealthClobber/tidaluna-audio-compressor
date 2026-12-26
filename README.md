# Audio Compressor for Tidal Luna

A [Tidal Luna](https://github.com/Inrixia/TidaLuna) plugin that runs Tidal's audio through a dynamics compressor, evening out loud and quiet parts of tracks. The defaults match the audio compressor in the FrankerFaceZ Twitch add-on.

## Installing

Install from this repo's latest release by adding the store link in **Luna Settings → Plugin Store**:

```
https://github.com/StealthClobber/tidaluna-audio-compressor/releases/download/latest/store.json
```

2. The store appears in the list. Click **@stealth/audio-compressor** in it to install.


## Features

- **Compressor** with adjustable threshold, knee, ratio, attack, release and gain.
- **Player bar button** next to Repeat to switch the compressor on and off.
- **Volume bar controls Gain** while the compressor is on (optional). The middle of the bar is 100% (no change) and the top is 200%. Your normal volume comes back when you turn the compressor off.
- Works with the [HorizontalVolumeSlider](https://github.com/Foukapik/TidaLuna-Plugins) plugin: its number box shows Gain (0–200) and accepts typed Gain values.

## How it works

Tidal desktop normally plays lossless and hi-res tracks through a native player that runs outside the app, where plugins can't reach the sound. While this plugin is enabled, Tidal uses its browser player for every quality instead, the same player the Tidal web app uses. The plugin then routes that player's audio through a Web Audio `DynamicsCompressorNode` and a gain stage.

Things to know:

- **Exclusive mode isn't available** while the browser player is in use. Disabling the plugin switches Tidal back to the native player.
- **DRM-protected streams** can't be processed by Web Audio. If Tidal sends one, the plugin leaves it alone and it plays without compression.
- **Gapless playback:** the browser player normally cuts the last 250 ms of every track by overlapping it with the next one. The plugin removes that overlap. If you turn on Tidal's Crossfade setting, it's left as you set it.
- If a track is playing when the plugin loads, it's reloaded on the browser player at the same position.
- The plugin finds Tidal's player internals by what the code does, not by name, but a big Tidal update could still break that. If it does, the plugin's settings page shows the error.

## Settings

Open **Luna Settings → Plugins** and expand **@stealth/audio-compressor**:

| Setting | Default | What it does |
| --- | --- | --- |
| Compressor | On | Turns compression on or off (same as the player bar button). |
| Volume bar controls Gain | On | While the compressor is on, the volume bar sets Gain. |
| Gain | 100% | Volume after compression. |
| Threshold | -50 dB | Level above which compression starts. |
| Knee | 40 dB | Range over which compression fades in. |
| Ratio | 12:1 | Input dB needed for 1 dB more output. |
| Attack | 0 s | Time taken to turn the volume down by 10 dB. |
| Release | 0.25 s | Time taken to turn the volume back up by 10 dB. |

## License

[AGPL-3.0](LICENSE), from the [luna-template](https://github.com/Inrixia/luna-template).
