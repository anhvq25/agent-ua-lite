# Agent UA Lite

Ứng dụng macOS quản lý **App Store Connect** — Phát hành, Phê duyệt, và Cài đặt — gọi thẳng App Store Connect API (không cần server trung gian).

## Tải về

**Bản mới nhất: 1.0.1** — thêm TestFlight, Users & Access, Devices.

➡️ Vào [**Releases**](../../releases/latest) tải file `.dmg` mới nhất.

Ứng dụng đã được **ký Developer ID + notarize bởi Apple** nên chạy trực tiếp trên máy Mac (Apple Silicon), không bị Gatekeeper chặn.

## Cài đặt

1. Mở file `.dmg`, kéo **Agent UA Lite** vào thư mục **Applications**.
2. Mở app từ Launchpad/Applications.

## Cấu hình lần đầu

Vào **Cài đặt** và nhập App Store Connect API Key (tạo ở App Store Connect → Users and Access → Integrations → App Store Connect API, cần quyền App Manager/Admin):

- **Issuer ID**
- **Key ID**
- Bấm **Chọn .p8…** chọn file `AuthKey_XXXX.p8`
- Bấm **Kiểm tra kết nối**

Sau đó vào **Phát hành** để quản lý version / build / metadata; mọi thay đổi đi qua hàng đợi **Phê duyệt** trước khi ghi lên Apple.

## Yêu cầu

- macOS (Apple Silicon)
- App Store Connect API Key (.p8)
