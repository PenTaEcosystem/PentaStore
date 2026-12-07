# Penta Store

Kho ứng dụng của **PentaOS**. Kho không có máy chủ riêng: mọi thứ chạy trên hạ tầng có sẵn.

- **Mã nguồn và bản phát hành** của từng app nằm trên GitHub Releases của app đó.
- **Danh mục app** là file [`index.json`](index.json) trong repo này, phát qua GitHub Pages.
- **Mô hình AI** tải từ Hugging Face.

## Nguyên tắc

1. **Không bắt đăng nhập.** App miễn phí, mô hình công khai và bản cập nhật cài được ngay. Chỉ hỏi đăng nhập GitHub hoặc Hugging Face khi thật sự cần (trường `needs`).
2. **Mọi file đều được kiểm tra.** Mỗi file tải về có mã SHA-256; danh mục được ký bằng khóa ed25519 của PentaOS.
3. **AI cài hộ nhưng luôn hỏi lại.** Kể cả ở chế độ Toàn quyền, PentaAI hiện tên app và nguồn để người dùng xác nhận trước khi cài.

## Loại app trong Store

| Loại (`type`) | Ví dụ | Định dạng |
|---|---|---|
| `app` | PentaPen | Flatpak |
| `system` | PentaKuru | Gói pacman |
| `suite` | Penta Business (ERP, chat, CRM) | Compose và Podman, image trên GHCR |
| `agent` | Agent viết báo cáo | Thư mục kèm manifest |
| `model` | Mô hình dịch, tóm tắt | Hugging Face |

## Đưa app lên Store

1. Thêm file `penta.toml` ở gốc repo app. Xem mẫu: [`examples/penta.toml`](examples/penta.toml) và mô tả: [`docs/penta-toml.md`](docs/penta-toml.md).
2. Gắn tag phiên bản (ví dụ `v1.0.0`) để CI của app tạo GitHub Release, kèm checksum.
3. Gửi pull request thêm app vào `index.json` (nhánh `dev`). Sau khi duyệt, app xuất hiện trên Store.

## Cấu trúc repo

```
index.json               danh mục app (chính thức)
schema/                  JSON Schema để kiểm tra danh mục
examples/                file mẫu: penta.toml, index mẫu
docs/                    tài liệu định dạng
.github/workflows/       CI kiểm tra danh mục
```

## Nhánh

| Nhánh | Dùng để |
|---|---|
| `main` | Bản ổn định, PentaOS đọc danh mục từ đây |
| `dev` | Phát triển, gom thay đổi trước khi lên `main` |
| `lab` | Thử nghiệm chức năng mới, có thể hỏng bất cứ lúc nào |

Quy trình: `lab` → `dev` → `main`. Chi tiết trong [CONTRIBUTING.md](CONTRIBUTING.md).

## Trạng thái

Đang dựng khung. App đầu tiên dự kiến: [PentaPen](https://github.com/PenTaEcosystem/PentaPen) (cần bổ sung bản Linux dạng Flatpak).
