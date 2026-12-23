# CEF with H.264 / AAC for Cortex Next

Builds the Chromium Embedded Framework that CefSharp 158.0.70 uses -
**158.0.7+g8900448+chromium-158.0.8127.108**, Windows x64 - from source, with the proprietary
codecs switched on (`is_official_build=true proprietary_codecs=true ffmpeg_branding=Chrome`).
Nothing else is changed. Cortex Next copies the result's `libcef.dll` (and the files beside it)
over the ones CefSharp ships, so Twitch, news video and most movie files play.

Built on GitHub's own runners (about a day, a chain of jobs), never on a 187DK PC:
Actions > Build CEF > Run workflow (platforms: windows64).

Based on Kodein Koders' BoCEFwPC (MIT, see LICENSE). Changes for Cortex: CEF_VERSION pinned to
CefSharp 158.0.70's CEF, default platform windows64, the nightly "Watch CEF" workflow removed.

Licence note: H.264 and AAC are patent-pooled (Via LA). Checked before Cortex Next is sold.
