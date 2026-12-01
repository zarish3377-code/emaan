# For Mi Love — 2026 continuation

## Scope
Update the existing website in place. Keep the password gate, 2025 material, and existing experiences intact; make 2026 the default edition.

## Build
- Add a shared 2025/2026 edition choice to the existing homepage sections. Preserve the current sweater, letter, video, and hero content for 2025; add the supplied hand warmers, exact 2026 letter, and supplied 2026 video.
- Put the two exact diary entries before the homepage on every fresh visit after the existing access gate. Add a scrollable April 2019 page, an animated turn to July 2025, a closing transition, and a small diary revisit control. Pause music when the diary opens and do not restart it automatically.
- Add a music panel with exactly the existing background song and supplied new song. Default to the 2026 song, loop it, and wait for a user gesture before playback where required.
- Add installability and offline support with a guarded, generated service worker. Cache the app shell, local fonts, static assets, and the supplied media; include an offline fallback. Cache library books as they are opened unless the user chooses to download all 41.
- Update the app-specific page and social metadata without replacing the existing visual identity.

## Technical approach
Keep edition state and diary sequencing in the existing React homepage; leave original 2025 content in its current components. Store uploaded media through Lovable Assets pointers. Use `vite-plugin-pwa` with generated service-worker code and the required preview/dev registration guards. Cloud-backed features remain dependent on a connection when they need live backend data.

## Verification
Check exact diary and letter text, year switching, video/audio selection and pause behavior, mobile/tablet/desktop layouts, offline opening after an online cache pass, preview service-worker safety, and the latest preview error logs.
