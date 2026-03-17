# Quy định Nghiệp vụ Đặt lịch Khám

## 1. Phân loại Bệnh nhân
* Bệnh nhân Mới: Chưa có mã định danh y tế (PID), cần lấy thông tin CCCD/Hộ chiếu.
* Bệnh nhân Cũ: Đã có PID, hệ thống tự động truy xuất tiền sử bệnh.

## 2. Quy tắc Đặt lịch (Business Rules)
* Thời gian tối thiểu: Phải đặt trước ít nhất 2 giờ so với giờ khám.
* Slot khám: Mỗi bác sĩ có slot 15 phút. Không cho phép đặt trùng slot (Double-booking).
* Trạng thái: `Pending` (Chờ xác nhận), `Confirmed` (Đã xác nhận), `Cancelled` (Đã hủy), `No-show` (Bệnh nhân không đến).

## 3. Quy định Hủy lịch
* Hủy trước 24h: Hoàn tiền 100% (nếu có thanh toán trước).
* Hủy dưới 24h: Phí phạt 50% phí khám.