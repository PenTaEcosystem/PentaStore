# Định dạng `penta.toml`

File khai báo đặt ở gốc repo của mỗi app.

| Mục | Trường | Bắt buộc | Ý nghĩa |
|---|---|---|---|
| `[app]` | `id` | có | Tên định danh, chữ thường và dấu gạch ngang |
| | `name` | có | Tên hiển thị |
| | `type` | có | `app`, `system`, `suite`, `agent` hoặc `model` |
| | `summary` | không | Mô tả một dòng |
| | `license` | có | Mã giấy phép SPDX |
| `[store]` | `needs` | có | `none`, `github` hoặc `huggingface`: tài khoản cần có để cài |
| | `min_pentaos` | không | Phiên bản PentaOS tối thiểu |
| | `permissions` | không | Quyền app cần, ví dụ `files:documents`, `network`, `camera` |
| `[[release]]` | `arch` | có | `x86_64`, `aarch64` hoặc `any` |
| | `format` | có | `flatpak`, `pacman`, `compose`, `agent`, `hf-model` |
| | `asset` | có | Tên file trong GitHub Release, `{version}` được thay tự động |
| `[requires]` | `runtime`, `apps` | không | Chỉ cho `suite`: thành phần cần có |
| `[optional]` | `apps` | không | App có thì dùng thêm, không có vẫn chạy |
| `[modules]` | tên module | không | Tính năng bật tắt được, kèm `default` |
