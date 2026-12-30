# SOL-CAMPING-BOOKING
Dành cho nhân viên Booking, khách hàng đặt chỗ dịch vụ tại SOL Camping

## Cập nhật hằng năm
- Ngày lễ/Tết: sửa mục `holidays` trong `prices.json` (định dạng `YYYY-MM-DD`) mỗi năm một lần, theo thông báo của Bộ Nội vụ.
- Giá: sửa số sau chữ `price` trong `prices.json`. Không cần sửa `index.html` (bản nhúng trong `index.html` chỉ là dự phòng khi không tải được `prices.json`).

## Các tùy chọn trong `prices.json`
- Món ăn có 2 kiểu nấu cùng giá: thêm `"variants": ["rán", "sốt cà chua"]` vào món, tên món chỉ ghi phần chung (vd: `"Cá thu 1 nắng"`). Web tự tách thành 2 món, tên hiện trên bill là `Cá thu 1 nắng rán`.
- Thiết bị có chọn khu sử dụng (bàn gỗ lớn): `variants` gồm `id` và `label`, lựa chọn đầu tiên là mặc định. `aloneAs` là tên hiện ở "Loại hình lều/sàn" khi khách chỉ thuê mỗi món đó. `asStay` (tự camp) là tên luôn hiện ở "Loại hình lều/sàn".
- Gói qua đêm: thêm `"night": true` vào mục lưu trú. Nút "Qua đêm" lấy giờ nhận và số giờ ở `nightStart`, `nightHours` trong `settings`.

## Giao diện (cập nhật 30.12.2026)
- Cột phải là 1 card: Tổng, cọc, còn lại cố định ở đầu; 4 tab Chi tiết, Bill, Xác nhận, Sheet; 3 nút Copy cố định ở chân. Trên điện thoại bấm "Xem bill & copy" để mở ngăn kéo.
- Ô tiền nhận "200.000", "100k", "1.5tr", "1,5tr", "2m". Chỉ ô Phụ thu nhận số âm.
- Nút tròn nhỏ ở góc trái dưới (hiện khi cuộn xuống) để lên đầu trang.
- Nội dung Bill, Xác nhận, cột Sheet và cột Ghi chú không đổi so với bản trước.
