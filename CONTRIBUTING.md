# Đóng góp cho Penta Store

## Nhánh

- **`lab`**: thử chức năng mới. Tạo nhánh con từ `lab` (ví dụ `lab/ai-cai-ho`), thử xong thì mở pull request vào `lab`.
- **`dev`**: chức năng đã thử ổn ở `lab` mới được đưa sang `dev` qua pull request.
- **`main`**: chỉ nhận pull request từ `dev` khi phát hành. Không commit thẳng vào `main`.

## Thêm hoặc cập nhật app

1. Sửa `index.json` trên một nhánh tách từ `dev`.
2. Chạy kiểm tra trên máy:
   ```
   pip install jsonschema
   python -c "import json,jsonschema;jsonschema.validate(json.load(open('index.json',encoding='utf-8')),json.load(open('schema/index.schema.json',encoding='utf-8')))"
   ```
3. Mở pull request vào `dev`. CI sẽ kiểm tra lại.

## Tiêu chí duyệt app

- Mã nguồn mở, giấy phép cho phép phát hành lại.
- Bản phát hành được build bằng CI từ mã nguồn, có SHA-256.
- Khai báo đủ `permissions`; app không làm gì ngoài các quyền đã khai.
- Không chứa khóa bí mật, mật khẩu, dữ liệu khách hàng.
