# ai-film-harness

Harness (bộ khung) sản xuất phim/hoạt hình bằng AI agent. Output là **prompt artifact**
sẵn sàng copy sang Midjourney / image-to-video / Suno / ElevenLabs — không phải video.

## Dùng thế nào
1. Clone repo này cho mỗi phim mới:  `git clone ... y-nghia-cuoc-song`
2. Mở bằng Claude Code trong thư mục đó. Agent tự đọc `CLAUDE.md`.
3. Nói "bắt đầu" → agent đọc `state/STATE.md`, báo đang ở đâu, đề xuất bước tiếp.
4. Bạn duyệt từng artifact; chỉ cái `approved` mới được dùng cho phase sau.

## 3 vùng
- `harness/` — engine tái sử dụng (pipeline, roles, templates, prompt-recipes). Đẩy lên GitHub, ít sửa.
- `project/` — nội dung phim hiện tại (bible, script, characters, style, shots, audio).
- `state/`   — STATE / PROGRESS / HANDOFF / DECISIONS: agent biết đã/đang/chưa làm gì.

## Triết lý
- Tách engine ↔ nội dung ↔ trạng thái (để 1 khung chạy nhiều phim).
- Human-in-the-loop: mọi thứ qua review gate.
- Không bịa: thiếu dữ kiện → `[CẦN XÁC NHẬN]`.
- Staleness: sửa upstream → downstream tự đánh dấu `stale` (yếu tố quay lại).
