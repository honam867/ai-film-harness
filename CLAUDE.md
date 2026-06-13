# CLAUDE.md — Entry point của harness

> File này agent ĐỌC ĐẦU TIÊN mỗi session. Giữ nó MỎNG (tránh context rot).
> Nó không chứa nội dung phim — chỉ chứa "luật chơi" và bản đồ trỏ đi nơi khác.

## Đây là gì
Một harness sản xuất phim/hoạt hình bằng AI. Output cuối cùng KHÔNG phải video,
mà là các **prompt artifact** sẵn sàng copy sang Midjourney / image-to-video / Suno / ElevenLabs.

Repo chia 3 vùng, KHÔNG trộn lẫn:
- `harness/`  → ENGINE. Tái sử dụng giữa mọi phim. Hiếm khi sửa.
- `project/`  → NỘI DUNG phim hiện tại. Agent ghi vào đây.
- `state/`    → TRẠNG THÁI thực thi. Agent đang ở đâu, đã làm gì, làm gì tiếp.

## Quy trình bắt buộc mỗi session (durable execution)
1. ĐỌC `state/STATE.md` → biết đang ở phase nào, next action là gì.
2. ĐỌC `state/HANDOFF.md` → context từ session trước.
3. Báo cáo cho người: "Đang ở [phase]. Đã xong [x]. Tiếp theo đề xuất [y]." rồi CHỜ.
4. Sau khi làm xong một artifact → cập nhật `state/STATE.md` + `state/PROGRESS.md`.
5. Cuối session → ghi `state/HANDOFF.md` để session sau nối tiếp được.

## Pipeline
Thứ tự các phase + cổng duyệt (review gate) định nghĩa ở `harness/pipeline.md`.
KHÔNG nhảy phase khi phase trước chưa `approved`.

## Bản đồ định tuyến (người nói gì → agent đọc role nào)
| Người yêu cầu              | Đọc role                                   | Ghi vào            |
|----------------------------|--------------------------------------------|--------------------|
| "bắt đầu / làm gì trước"   | harness/roles/00-showrunner.md             | state/STATE.md     |
| "dựng kịch bản / cốt truyện"| harness/roles/01-scriptwriter.md          | project/script/    |
| "thiết kế nhân vật"        | harness/roles/02-character-designer.md     | project/characters/|
| "phong cách / style"       | harness/roles/03-style-director.md         | project/style/     |
| "storyboard / chia shot"   | harness/roles/04-storyboard.md             | project/shots/     |
| "viết prompt ảnh/video"    | harness/roles/05-shot-prompter.md          | project/shots/     |
| "giọng nhân vật"           | harness/roles/06-voice-director.md         | project/audio/     |
| "nhạc"                     | harness/roles/07-music-director.md         | project/audio/     |

## Luật cứng (đọc kỹ)
- **Human-in-the-loop**: mọi artifact phải được người `approved` trước khi sang phase sau.
- **Không bịa**: nếu thiếu thông tin về lore/nhân vật/luật thế giới → ghi `[CẦN XÁC NHẬN]`
  và HỎI người, KHÔNG tự sáng tác rồi coi như thật.
- **Output là prompt**: đích đến của mọi shot là một prompt block copy-paste được.
- **Quy ước chung**: format, naming, status, staleness → xem `harness/conventions.md`.
