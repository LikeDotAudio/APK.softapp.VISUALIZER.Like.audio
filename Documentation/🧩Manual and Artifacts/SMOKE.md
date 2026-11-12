# Smoke test — VISUALIZER.Like.audio

Is `VISUALIZER.Like.audio` deployed? Written by `.apk.scripts/smoke.py` from the module's own shape; what each check means is in that script's header.

← [Wiki home](../README.md)

**✅ PASS** — 6/6 checks, since 2026-11-12 00:15 EST

| Check | Target | Result | Detail |
|---|---|---|---|
| pushed | [APK.softapp.VISUALIZER.Like.audio](https://github.com/LikeDotAudio/APK.softapp.VISUALIZER.Like.audio.git) | ✅ | HEAD is on origin |
| web | [index.html](https://apk.audio/APK%3ASoftapps/VISUALIZER/VISUALIZER.Like.audio/index.html) | ✅ | HTTP 200 |
| app | `OS/Viz 2D` → `PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.Like.audio/dist/2d.html` | ✅ | present |
| app | `OS/Viz 3D` → `PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.Like.audio/dist/3d.html` | ✅ | present |
| app | `OS/Viz 4D` → `PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.Like.audio/dist/4d.html` | ✅ | present |
| app | `OS/Viz Analyzer` → `PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.Like.audio/dist/analyzer.html` | ✅ | present |

Re-run: `python3 .apk.scripts/smoke.py PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.Like.audio`

<!-- smoke:sig 31fe30faf2b7 since 2026-11-12 00:15 EST -->
