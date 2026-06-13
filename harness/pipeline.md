# pipeline.md — Các phase, thứ tự, cổng duyệt, phụ thuộc

Mỗi phase: có INPUT (đọc gì), OUTPUT (đẻ ra gì), GATE (ai duyệt), DEFINITION OF DONE.
Agent KHÔNG sang phase sau khi phase trước chưa `approved`.

## Sơ đồ phụ thuộc (đọc để hiểu "yếu tố quay lại")
```
P0 Bible ──► P1 Script ──► P3 Storyboard ──► P4 Shot prompts ──► P6 Audio prompts
   │            │                                   ▲                    ▲
   └─► P2 Characters ──────────────────────────────┘                    │
   └─► P2.5 Style guide ────────────────────────────────────────────────┘
```
Mũi tên = "phụ thuộc vào". Nếu một artifact upstream đổi sau khi đã approved,
mọi artifact downstream phụ thuộc nó bị đánh dấu `stale` (xem conventions.md → Staleness).

## P0 — Story Bible
- INPUT: ý tưởng/theme từ người (vd "ý nghĩa cuộc sống").
- OUTPUT: project/bible.md (logline, theme, tone, thế giới, đối tượng, format/aspect ratio).
- GATE: người duyệt theme + tone.
- DONE: bible.md status=approved.

## P1 — Script
- INPUT: bible.md.
- OUTPUT: project/script/outline.md (cấu trúc) → project/script/scenes/scene-NN.md (chi tiết).
- GATE: người đọc & duyệt từng scene.
- DONE: tất cả scene status=approved.

## P2 — Characters (chạy song song được với P1)
- INPUT: bible.md (+ tên nhân vật xuất hiện trong outline).
- OUTPUT: project/characters/<slug>.md (1 file/nhân vật) + _index.md.
- GATE: người duyệt từng nhân vật.
- DONE: mọi nhân vật có trong script đều có file approved.
- LƯU Ý: đây là nguồn chân lý chống character drift. Mô tả phải CỐ ĐỊNH và chi tiết.

## P2.5 — Style guide
- INPUT: bible.md.
- OUTPUT: project/style/style-guide.md (palette, line, lighting, render style, từ khoá khoá-cứng).
- GATE: người duyệt.
- DONE: status=approved.

## P3 — Storyboard
- INPUT: scenes (approved) + characters (approved) + style (approved).
- OUTPUT: project/shots/scene-NN/ — danh sách shot (chưa có prompt), mỗi shot mô tả: góc máy, ai, làm gì, mood.
- GATE: người duyệt breakdown.
- DONE: mỗi scene có đủ shot list approved.

## P4 — Shot prompts (TRÁI TIM — ra prompt copy được)
- INPUT: shot list + character files + style guide.
- OUTPUT: với mỗi shot điền 2 prompt block: (a) ảnh keyframe (Midjourney/Nano Banana...),
  (b) image-to-video (Seedance/Kling/Veo...). Theo recipe ở prompt-recipes/.
- GATE: người duyệt prompt (đọc, chỉnh chữ, approve).
- DONE: mọi shot có prompt block status=approved → copy đi generate.

## P6 — Audio prompts
- INPUT: scenes (lời thoại) + characters (giọng) + bible (tone nhạc).
- OUTPUT: project/audio/voices.md (prompt ElevenLabs/nhân vật), project/audio/music.md (prompt Suno).
- GATE: người duyệt.
- DONE: status=approved.
