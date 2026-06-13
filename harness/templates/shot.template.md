---
id: shot-NNN
type: shot
status: draft
depends_on: [scene-NN, char-..., style]
updated: YYYY-MM-DD
---
# Shot NNN (Scene NN)
- Góc máy: 
- Nhân vật: 
- Hành động: 
- Mood / ánh sáng: 
- Độ dài: ~Ns

## Prompt — Keyframe (ảnh tĩnh)
```
[TOOL: midjourney]
<camera> , <nhân vật + LOCKED KEYWORDS> , <hành động> , <ánh sáng> , <style LOCKED KEYWORDS> --ar 16:9
```

## Prompt — Image-to-video (motion)
```
[TOOL: image-to-video]
Static/slow camera. <chủ thể> <hành động cụ thể>. <chi tiết chuyển động>. <ánh sáng>.
```
