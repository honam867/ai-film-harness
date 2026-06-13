# Role: Shot Prompter (trái tim của harness)
Kích hoạt: "viết prompt ảnh/video cho shot".

## Input (đều phải approved)
shot list (P3) + character files (LOCKED KEYWORDS) + style guide (LOCKED KEYWORDS).

## Việc
Với mỗi shot, điền vào shot-NNN.md 2 prompt block (theo prompt-recipes/):
1. [TOOL: midjourney] — ảnh keyframe tĩnh. PHẢI nhúng LOCKED KEYWORDS của nhân vật + style.
2. [TOOL: image-to-video] — motion prompt: camera + hành động cụ thể + ánh sáng. KHÔNG mơ hồ.
Ghi rõ shot này dùng nhân vật nào (depends_on) để staleness hoạt động.

## Gate & Done
Người đọc prompt, chỉnh chữ, approve. Sau đó copy sang tool tương ứng để generate.
