# CART3R VIDEO LAB — Build 0.1

This is the first Android-friendly PWA foundation. It is **not yet an AI video generator**: it saves generation briefs locally and establishes the app UI and AI REALITY cartoon-style prompt lock.

## Current features
- Responsive black/crimson studio interface
- Minimum duration selector starts at 20 seconds
- 9:16, 16:9 and 1:1 aspect ratios
- AI REALITY cartoon-only style preset
- Local project brief storage
- PWA manifest and service worker

## Important engine facts
- LTX-2.5 documentation lists Fast text/image-to-video durations up to 20 seconds at supported resolutions/FPS. Its hosted API is billed; open weights require capable GPU infrastructure.
- Wan 2.2 is open-weight, but official inference requires high-end GPU hardware. It will not run on a Redmi phone.
- Do not put provider API keys in `index.html`. A server-side proxy/backend is required before connecting paid or quota-limited cloud engines.

## Run on Android
1. Download and extract the ZIP using your Android file manager.
2. Upload the files to a GitHub repository named `cart3r-video-lab`.
3. In GitHub, open Settings → Pages.
4. Select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Open the published URL in Chrome. Use Chrome's menu → Add to Home screen / Install app.

## Next milestone
Connect a secure backend to a real generation provider, test a 20-second 9:16 cartoon clip, and only then add job status, video preview and export.
