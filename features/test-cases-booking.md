# Test Cases: Hoàn tiền khi hủy lịch khám

Tài liệu này liệt kê các kịch bản kiểm thử cho tính năng hoàn tiền phí khám dựa trên quy định hủy lịch tại `healthcare-logic.md`.

## 1. Hủy lịch trước 24 giờ (Hoàn tiền 100%)
*   **TC-01: Hủy thành công trước 24h**
    *   **Mô tả**: Bệnh nhân hủy lịch lúc 10:00 ngày 17/03 cho ca khám lúc 10:00 ngày 19/03 (còn 48 giờ).
    *   **Kết quả mong đợi**: Hệ thống chuyển trạng thái sang `Cancelled`, gửi lệnh hoàn tiền 100% qua Ví điện tử, thông báo cho bệnh nhân.
*   **TC-02: Hủy sát nút 24h (24h 5p)**
    *   **Mô tả**: Bệnh nhân hủy lịch lúc 10:00 ngày 17/03 cho ca khám lúc 10:05 ngày 18/03.
    *   **Kết quả mong đợi**: Hệ thống vẫn tính là trước 24h, hoàn tiền 100%.

## 2. Hủy lịch dưới 24 giờ (Hoàn tiền 50%)
*   **TC-03: Hủy khi còn 12 giờ**
    *   **Mô tả**: Bệnh nhân hủy lịch lúc 10:00 ngày 17/03 cho ca khám lúc 22:00 cùng ngày (còn 12 giờ).
    *   **Kết quả mong đợi**: Hệ thống tính phí phạt 50%, gửi lệnh hoàn tiền 50% qua Ví điện tử, thông báo trừ phí phạt.
*   **TC-04: Hủy khi còn 1 giờ**
    *   **Mô tả**: Bệnh nhân hủy lịch lúc 10:00 ngày 17/03 cho ca khám lúc 11:00 cùng ngày.
    *   **Kết quả mong đợi**: Hệ thống tính phí phạt 50%, hoàn tiền 50%. (Chú ý: Mặc dù quy tắc đặt lịch yêu cầu đặt trước 2h, nhưng quy tắc hủy áp dụng cho mọi ca đã Confirmed).

## 3. Lỗi Gateway thanh toán (Edge Cases)
*   **TC-05: Gateway phản hồi Timeout**
    *   **Mô tả**: Khi hệ thống gửi lệnh hoàn tiền, Gateway thanh toán không phản hồi trong 30 giây.
    *   **Kết quả mong đợi**: Hệ thống không chuyển trạng thái lịch sang `Cancelled` ngay lập tức, ghi log lỗi, hiển thị thông báo "Đang xử lý hoàn tiền, vui lòng thử lại sau" và thực hiện cơ chế Retry tự động.
*   **TC-06: Gateway báo lỗi "Số dư không đủ" (Tài khoản bệnh viện)**
    *   **Mô tả**: Tài khoản của bệnh viện trên Gateway không đủ tiền để hoàn trả.
    *   **Kết quả mong đợi**: Gửi cảnh báo (Alert) cho Admin bệnh viện, lưu trạng thái `CancellationPending` để xử lý thủ công, thông báo cho bệnh nhân việc hoàn tiền sẽ bị chậm trễ.
*   **TC-07: Lỗi kết nối mạng khi đang thực hiện hoàn tiền**
    *   **Mô tả**: Mất kết nối internet giữa Server và Gateway ngay sau khi gửi lệnh.
    *   **Kết quả mong đợi**: Đảm bảo tính Idempotency (không hoàn tiền 2 lần), kiểm tra trạng thái giao dịch trên Gateway trước khi thử lại.
