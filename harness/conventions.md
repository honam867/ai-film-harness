# conventions.md — Quy ước dùng chung cho mọi artifact

## 1. Front-matter status (mọi file artifact đều có ở đầu)
```
---
id: <slug duy nhất, không dấu, vd: char-an-doctor>
type: bible | script-scene | character | style | shot | audio
status: draft | in-review | approved | stale
depends_on: [danh sách id upstream]
updated: YYYY-MM-DD
---
```
- `draft`     : agent vừa tạo, chưa ai xem.
- `in-review` : đã trình người, đang chờ duyệt.
- `approved`  : người đã chốt. Chỉ artifact approved mới được dùng làm input phase sau.
- `stale`     : một upstream trong `depends_on` đã đổi sau khi mình approved → cần xem lại.

## 2. Staleness — "yếu tố quay lại"
Khi người sửa & approve lại một artifact X:
1. Agent tìm mọi artifact có `X` trong `depends_on`.
2. Đổi status của chúng thành `stale`.
3. Ghi vào state/STATE.md danh sách stale + đề xuất regenerate.
Ví dụ: đổi tóc nhân vật "An" → mọi shot có An thành stale → prompt phải cập nhật.
=> Đây là cơ chế giữ tính nhất quán khi mở rộng / quay lại sửa.

## 3. [CẦN XÁC NHẬN]
Khi agent thiếu dữ kiện và bị cám dỗ "bịa cho liền mạch":
- KHÔNG bịa. Ghi `[CẦN XÁC NHẬN: câu hỏi cụ thể]` ngay tại chỗ.
- Liệt kê mọi mục này vào state/STATE.md để người trả lời 1 lượt.
- Sau khi người trả lời → cập nhật artifact + ghi vào state/DECISIONS.md.

## 4. Prompt block — format chuẩn để copy
Mọi prompt cuối cùng bọc trong block, kèm tool đích, để copy nguyên khối:
~~~
[TOOL: midjourney]
<prompt text ...>
~~~
Quy tắc viết prompt: cụ thể camera + chủ thể + hành động + ánh sáng + style.
Tránh prompt mơ hồ kiểu "animate this character". Chi tiết → xem prompt-recipes/.

## 5. Naming
- character slug: char-<tên>  (vd char-an)
- scene: scene-NN (2 chữ số)
- shot: shot-NNN trong thư mục scene-NN/
- Mọi id chỉ dùng a-z, 0-9, dấu gạch ngang. Không dấu tiếng Việt trong id (nội dung thì có dấu).

## 6. Khoá-cứng consistency
Mỗi character file & style guide chứa một khối "LOCKED KEYWORDS" — cụm từ BẮT BUỘC
copy y nguyên vào mọi prompt liên quan (vd: "purple short bob hair, round glasses,
mustard yellow coat"). Đây là vũ khí chính chống character drift ở tầng prompt.
