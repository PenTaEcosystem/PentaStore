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

## Hệ sinh thái PentaOS

Store chia app thành ba nhóm theo nguồn code:

1. **App của PentaOS**: code nằm trong tài khoản [PenTaEcosystem](https://github.com/PenTaEcosystem), Store tải bản phát hành từ chính repo đó.
2. **Bộ chuẩn PentaOS**: gom app gốc (ERPNext, Chatwoot, Mattermost…) với code riêng của PentaOS thành một bộ cài sẵn.
3. **App gốc (upstream)**: Store **không chép code về**, mà trỏ thẳng tới repo gốc của tác giả và tải bản phát hành hoặc image chính thức của họ. Nhờ vậy app luôn mới nhất và giữ đúng giấy phép.

### 1. App của PentaOS

| Repo | Là gì | Ngôn ngữ | Giấy phép | Nền tảng | Loại trong Store | Tình trạng |
|---|---|---|---|---|---|---|
| [pentakuruV7](https://github.com/PenTaEcosystem/pentakuruV7) | **PentaKuru**: trợ lý lõi trên desktop. Ghi chú và Kanban, tìm kiếm nhanh, chat AI, đọc bằng Edge TTS, Penta Music, Penta Clip, Office (LibreOffice), tích hợp Sally, đồng hồ Amazfit. Hai bản Full và Lite | Rust | GPL-3.0 | Windows, macOS, Linux | `system` | Đã phát hành (v0.2.5), có bộ cài EXE |
| [PentaPen](https://github.com/PenTaEcosystem/PentaPen) | Vẽ và ghi chú tay, vẽ hình học trên dữ liệu. Phát triển tiếp từ [Rnote](https://github.com/flxzt/rnote) | Rust (GTK4) | GPL-3.0 | Windows, macOS | `app` | Đã phát hành (v0.20.2). **Cần thêm bản Linux dạng Flatpak** để lên Store |
| [pentaTTS](https://github.com/PenTaEcosystem/pentaTTS) | Thử nghiệm agent giọng nói tiếng Việt chạy offline: nhận dạng giọng nói, LLM nhỏ trên máy, gọi công cụ từng bước | Python | Chưa có | Mọi nền tảng có Python | `agent` | Thử nghiệm, chưa dùng cho dịch vụ thật |
| [Sally](https://github.com/PenTaEcosystem/Sally) | Ghi biên bản và dịch trực tiếp cuộc họp: thu âm hệ thống và micro, hiện bản gốc kèm bản dịch, lưu Markdown. Fork từ [cpbrr/Sally](https://github.com/cpbrr/Sally) | Rust (Tauri 2), React | GPL-3.0 | Windows, macOS | `app` | Đã tích hợp vào PentaKuru (Alt+T) |
| [Pentamiv1](https://github.com/PenTaEcosystem/Pentamiv1) | **pentaKURUMI**: hệ sinh thái AI thế hệ trước. Máy chủ AI trên Mac (Hormone Engine), app iPhone điều khiển bằng giọng nói, launcher Windows | Python, Swift, C++ | Chưa có | macOS, iOS, Windows | — | Thế hệ trước, giữ để tham khảo |
| [PentaAutoCLI-CD](https://github.com/PenTaEcosystem/PentaAutoCLI-CD) | Bộ máy chuyển đổi và hiện đại hóa mã nguồn tự động bằng nhiều CLI AI, có dashboard web | Python | Chưa có | Mọi nền tảng có Python | `agent` | Đang phát triển (bản v2 nằm ngoài repo này) |
| [PenTaEcosystem](https://github.com/PenTaEcosystem/PenTaEcosystem) | Trang giới thiệu tác giả và hệ sinh thái | — | — | — | — | Trang hồ sơ |
| [PentaStore](https://github.com/PenTaEcosystem/PentaStore) | Repo này: danh mục và quy chuẩn của Store | JSON | MIT | — | — | Đang dựng khung |

### 2. Bộ chuẩn PentaOS

| Repo | Gồm | Loại | Tình trạng |
|---|---|---|---|
| [PentaBusiness](https://github.com/PenTaEcosystem/PentaBusiness) | **ERPNext** + Frappe HR (kế toán, bán hàng, kho, nhân sự) · **Chatwoot** (hộp thư chăm sóc khách hàng) · **Mattermost** (chat nội bộ) · **Bridge** (bot AI nối Chatwoot với ERPNext, bot Telegram nội bộ, nhận cuộc gọi) · **CRM thoại** | `suite` | Đã mở public. Bộ dùng chung: tên, tài liệu AI và sản phẩm của từng công ty nằm trong cấu hình riêng, không nằm trong code. Đã có trong Store app; chưa vào `index.json` vì chưa có bản cài dựng sẵn (image trên GHCR và file compose) |

Bộ dùng image chính thức của ERPNext, Chatwoot và Mattermost; repo chỉ chứa file compose, phần tùy biến và code riêng của PentaOS. Người dùng chọn thành phần nào cần (xem `penta.toml` của bộ).

### 3. App gốc (upstream): Store trỏ thẳng về repo của tác giả

| App | Repo gốc | Là gì | Ngôn ngữ | Giấy phép | Cách Store cài | Dùng trong |
|---|---|---|---|---|---|---|
| ERPNext | [frappe/erpnext](https://github.com/frappe/erpnext) | ERP mã nguồn mở | Python (Frappe) | GPL-3.0 | Image `frappe/erpnext` | PentaBusiness |
| Frappe HR | [frappe/hrms](https://github.com/frappe/hrms) | Nhân sự, chấm công, lương | Python (Frappe) | GPL-3.0 | Build kèm image ERPNext | PentaBusiness |
| Chatwoot | [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) | Hộp thư chăm sóc khách hàng đa kênh | Ruby on Rails | MIT (trừ `enterprise/`) | Image `chatwoot/chatwoot` + compose gốc | PentaBusiness |
| Mattermost | [mattermost/mattermost](https://github.com/mattermost/mattermost) | Chat nội bộ | Go | MIT / AGPL-3.0 | Image `mattermost-team-edition` | PentaBusiness |
| AnythingLLM | [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | Chat với tài liệu (RAG), quản lý agent | Node.js | MIT | Image Docker chính thức hoặc bản desktop | Penta AI |
| CrewAI | [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | Khung nhiều agent AI phối hợp | Python | MIT | `pip install crewai` | Penta AI |
| Pipecat | [pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat) | Khung agent giọng nói thời gian thực | Python | BSD-2-Clause | `pip install pipecat-ai` | Penta AI |
| Postiz | [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | Lên lịch đăng bài mạng xã hội | Node.js (NestJS, Next.js) | AGPL-3.0 | Image Docker chính thức | Penta Team |
| secret-project-331 | [rage/secret-project-331](https://github.com/rage/secret-project-331) | LMS của ĐH Helsinki (courses.mooc.fi) | Rust (Actix), Next.js | Apache-2.0 (CMS: GPL-3.0) | Kubernetes; cần bản rút gọn | Penta Learn |
| Oxide LMS | [Vancoola/oxide-lms](https://github.com/Vancoola/oxide-lms) | LMS nhẹ, giao diện WebAssembly | Rust (Axum, Leptos) | Apache-2.0 | Build từ nguồn | Penta Learn (thử nghiệm) |
| Rnote | [flxzt/rnote](https://github.com/flxzt/rnote) | App ghi chú tay gốc của PentaPen | Rust (GTK4) | GPL-3.0 | Flatpak trên Flathub | Nguồn của PentaPen |

**Quy tắc với app gốc:**
- Không sao chép code app gốc vào tài khoản PenTaEcosystem, trừ khi PentaOS thật sự sửa code (khi đó fork và ghi rõ nguồn).
- Giữ nguyên giấy phép và ghi công tác giả. App AGPL hoặc GPL mà PentaOS sửa thì phải công khai phần sửa.
- Mục app gốc trong `index.json` ghi `repo` là repo của tác giả, `downloads` trỏ tới bản phát hành hoặc image chính thức của họ.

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

Đang dựng khung. App đầu tiên dự kiến lên Store: [PentaPen](https://github.com/PenTaEcosystem/PentaPen) (cần bổ sung bản Linux dạng Flatpak). Bộ đầu tiên: [PentaBusiness](https://github.com/PenTaEcosystem/PentaBusiness).
