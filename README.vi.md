[![English](https://img.shields.io/badge/lang-English-2ea44f?style=flat-square)](README.md) [![Tiếng Việt](https://img.shields.io/badge/lang-Ti%E1%BA%BFng%20Vi%E1%BB%87t-d73a4a?style=flat-square)](README.vi.md)

# Token Optimizer

Skill cho [OpenCode](https://opencode.ai) giúp giảm token đầu vào và đầu ra của LLM để tiết kiệm chi phí mà vẫn giữ câu trả lời đúng và đầy đủ.

## Vì sao cần

Context dài và câu trả lời dài là hai nguồn tốn chi phí chính. Skill này đưa ra quy tắc cụ thể để agent gửi **context vừa đủ** và trả về **câu trả lời vừa đủ**.

## Nội dung

- **Giảm token đầu vào** - đọc file có mục tiêu, dùng outline, lọc log, khử trùng lặp, sắp xếp thân thiện với prompt cache.
- **Giảm token đầu ra** - trả kết quả trước, ưu tiên diff thay vì viết lại, giới hạn danh sách, dùng định dạng gọn.
- **Chốt chất lượng** - không bao giờ bỏ ID, số liệu, thông báo lỗi, cảnh báo bảo mật hay acceptance criteria.
- **Checklist trước khi gửi** để chắc chắn không nén mất thông tin quan trọng.

## Cài đặt

Toàn cục (dùng cho mọi project):

```powershell
# Windows (PowerShell)
git clone https://github.com/Namtran592005/token-optimizer.git "$HOME\.config\opencode\skills\token-optimizer"
```

```bash
# macOS / Linux
git clone https://github.com/Namtran592005/token-optimizer.git ~/.config/opencode/skills/token-optimizer
```

Theo project (chỉ repo hiện tại):

```bash
git clone https://github.com/Namtran592005/token-optimizer.git .opencode/skills/token-optimizer
```

OpenCode tự động phát hiện skill trong các thư mục này.

## Cách dùng

- **Gọi trực tiếp** - nhắc `@token-optimizer` trong prompt.
- **Tự động** - agent tự load khi task khớp với mô tả của skill.

## Cấu trúc

| File | Mục đích |
| --- | --- |
| `SKILL.md` | Hướng dẫn skill mà OpenCode nạp |
| `README.md` | Tài liệu tiếng Anh |
| `README.vi.md` | Tài liệu tiếng Việt (file này) |

## Ghi chú

Ước lượng token chỉ là tương đối (khoảng 4 ký tự/token với tiếng Anh, 2-3 với tiếng Việt). Dùng tokenizer của provider khi cần con số chính xác.
