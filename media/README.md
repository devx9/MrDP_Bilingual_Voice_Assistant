# Media

Put photos and videos of the working project here.

```
media/
├── photos/    real photos (JPEG/PNG/JPG)
└── videos/    demo videos (MP4)
```

**Suggested file names**

| File | What it shows |
|---|---|
| `photos/01_assembled_device.jpeg` | Finished device on the dot PCB |
| `photos/02_soldering_back_side.jpeg` | Back side of the dot PCB |
| `photos/03_Wifi_Portal.jpg` | Take Wifi credentials |
| `videos/01_demo_english.mp4` | Asking a question in English |
| `videos/02_demo_hindi.mp4` | Asking a question in Hindi |

**Tips**
- Keep each file under 25 MB if you upload through the GitHub website.
- Compress a video on Mac with: `ffmpeg -i input.mov -vcodec libx264 -crf 28 -vf scale=1280:-2 output.mp4`
- Do not show WiFi names, passwords, IP addresses or API keys on screen when recording.
