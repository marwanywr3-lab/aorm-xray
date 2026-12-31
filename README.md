# AORM X-RAY // أشعة

نوافذ أشعة تفاعلية فوق الكاميرا: اسحب نافذة فوق وجهك أو يدك فتظهر الجمجمة وعظام اليد داخلها فقط، وتتبع حركتك وفكك.

Interactive X-ray windows over your camera: drag a window over your face or hand and a skull / hand skeleton appears inside it only, tracking your head pose and jaw.

Original implementation by Marwan's AORM series. Inspired by the general idea of camera X-ray effects; no third-party code, assets, or branding copied.

## المزايا / Features

- 📷 Camera mode (mirrored) with MediaPipe FaceMesh + Hands tracking: head yaw/pitch/roll, jaw-open, hand landmarks.
- 👻 Demo mode without camera: animated silhouette so the page always works.
- 🪟 X-ray windows: add, drag, resize from corner, duplicate (⧉), delete (✕), double-click to spawn.
- 🤏 Pinch-hold gesture: pinch and hold, then drag to create a window, or pinch inside a window to move it.
- ☠️ Photographic generated skull X-ray assets (front + side profile, skull-front.webp / skull-side.webp) composited with screen blend, yaw crossfade to profile, jaw split articulation, over inverted radiograph-film windows; realistic tapered hand bones with carpals, clipped inside windows only.
- 🦴 Hand skeleton bones along tracked landmarks, clipped inside windows.
- 📐 Ruler borders, corner brackets, live telemetry per window: yaw/pitch/roll, approximate range, size, jaw %.
- 🎛 Modes: **X-ray**, **Frame**, **Boxes**, **Smoke**, **Face** mesh, **Moon**, **Clones**, **Wall**.
- ⏺ Record the composite (camera + effects) with preview and download (MP4 if supported, else WebM). 📸 PNG screenshot.
- 📱 Mobile-friendly touch drag/resize. Arabic + English UI, white/violet X-ray glow on dark lab UI.

## التشغيل / Run

Static site, no build step:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Camera requires HTTPS or localhost and user permission. Tracking libraries load from jsDelivr CDN (MediaPipe FaceMesh + Hands). If the camera is denied or unavailable, demo mode runs automatically.

## النشر المقترح / Suggested deploy

New GitHub repository **`aorm-xray`**, GitHub Pages from `main` root, no custom domain:
`https://marwanywr3-lab.github.io/aorm-xray/`

## ملاحظات / Notes

- Range telemetry is an approximation from face size, not a real depth measurement.
- The skull is a stylized 2D drawing aligned to landmarks, not a medical image.
