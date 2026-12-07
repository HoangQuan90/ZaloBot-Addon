# Zalo Bot Add-on — HoangQuan90

Đây là mã nguồn Add-on Home Assistant từ snapshot commit
`04975aa7ebd138989a1ed45e761274b2fac31df1`, đổi thông tin repository sang
`HoangQuan90/has-addons`.

## Cài đặt không cần GitHub Personal Access Token

1. Đưa toàn bộ nội dung thư mục này lên repository công khai
   `https://github.com/HoangQuan90/has-addons` (giữ `repository.yaml` ở thư mục gốc).
2. Trong Home Assistant: Settings → Add-ons → Add-on Store → dấu ⋮ → Repositories.
3. Thêm `https://github.com/HoangQuan90/has-addons`.
4. Cài Zalo Bot. Vì `zalo_bot/config.yaml` không khai báo `image:`, Supervisor sẽ
   build image từ `zalo_bot/Dockerfile` trên máy Home Assistant. Không cần PAT.
5. Giữ nguyên `data_directory: /config/zalo_bot` để dùng dữ liệu hiện có.

## Lưu ý quan trọng

- Trước khi thay bản đang chạy: tạo backup HA và sao chép riêng `/config/zalo_bot`.
- Dừng Add-on cũ trước khi chạy bản mới. Không chạy hai bản cùng lúc trên cùng
  thư mục dữ liệu hoặc cùng tài khoản Zalo.
- Nếu cài mới mà giữ nguyên `/config/zalo_bot`, cookie/session và dữ liệu cũ
  được dùng lại; không xóa thư mục này.
- Zalo vẫn cần đăng nhập QR/session. “Không cần token” ở đây nghĩa là không cần
  GitHub Personal Access Token để tải mã nguồn hoặc build add-on.
- Tích hợp HACS `custom_components/zalo_bot` là thành phần riêng của Home
  Assistant, không nằm trong container Node.js Add-on. Cần cài/cập nhật riêng
  qua HACS hoặc chép vào `/config/custom_components/zalo_bot`, sau đó restart HA.
  Gói ZIP này hiện chứa mã nguồn Add-on; không tuyên bố đã ghép mã nguồn
  Integration vì file ZIP Integration trước đó không có trong lượt tải lên hiện tại.

## Kiểm thử đã thực hiện khi đóng gói

- Kiểm tra cấu trúc repository và sự tồn tại của `repository.yaml`,
  `zalo_bot/config.yaml`, `Dockerfile`, `package.json`, `package-lock.json`.
- Kiểm tra cú pháp JSON của `package.json`.
- Kiểm tra cú pháp JavaScript bằng `node --check` (nếu Node.js có sẵn trong
  môi trường đóng gói).
- Chưa chạy `npm ci`, Docker build hoặc kiểm thử runtime trong Home Assistant;
  các bước đó cần tải dependencies và môi trường Docker/HA thực tế.
