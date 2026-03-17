# US-001: Ưu tiên đặt lịch cho người cao tuổi (> 70 tuổi)

**Story:** As a Patient/Doctor/Admin, I want to allow patients over 70 years old to have priority booking slots, so that they can be served faster and more conveniently.

## Business Rules & Constraints
*   **Đối tượng**: Bệnh nhân có độ tuổi >= 70 tính từ ngày sinh đến ngày đặt lịch.
*   **Slot dự phòng**: Mỗi bác sĩ sẽ có 2 slot mỗi buổi (ví dụ: slot lúc 10:00 và 15:00) được đánh dấu là `isPriorityOnly`.
*   **Quy tắc slot**: Các slot này chỉ cho phép bệnh nhân > 70 tuổi đặt. Nếu còn dưới 2 tiếng trước giờ khám mà slot vẫn trống, hệ thống sẽ mở ra cho tất cả các loại bệnh nhân.
*   **Chống đặt trùng**: Hệ thống vẫn tuân thủ quy tắc không cho phép đặt trùng (Double-booking) cho các slot thông thường.

## Data Requirements
* Field name | Type | Mandatory | Description
* --- | --- | --- | ---
* `birthDate` | Date | Yes | Dùng để tính toán độ tuổi của bệnh nhân.
* `isPriorityOnly` | Boolean | Yes | Đánh dấu slot dành riêng cho người cao tuổi.

## Acceptance Criteria (Given-When-Then)
*   **AC1: Đặt lịch thành công cho người cao tuổi**
    *   **Given**: Bệnh nhân có độ tuổi 75.
    *   **When**: Bệnh nhân chọn một slot được đánh dấu `isPriorityOnly`.
    *   **Then**: Hệ thống cho phép đặt lịch thành công.
*   **AC2: Từ chối đặt lịch cho người trẻ tại slot ưu tiên**
    *   **Given**: Bệnh nhân có độ tuổi 30.
    *   **When**: Bệnh nhân chọn một slot được đánh dấu `isPriorityOnly`.
    *   **Then**: Hệ thống báo lỗi "Slot này dành riêng cho người cao tuổi".
*   **AC3: Giải phóng slot ưu tiên**
    *   **Given**: Một slot `isPriorityOnly` hiện đang trống và chỉ còn 1 giờ 30 phút là đến giờ khám.
    *   **When**: Một bệnh nhân 30 tuổi cố gắng đặt vào slot này.
    *   **Then**: Hệ thống cho phép đặt lịch thành công (vì đã dưới 2 giờ).
