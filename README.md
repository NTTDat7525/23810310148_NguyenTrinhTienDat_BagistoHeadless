---
# Họ và tên: Nguyễn Trịnh Tiến Đạt
# Mã sinh viên: 23810310148
# Lớp: D18CNPM2
---

# Ảnh minh họa
- Phần 1: cài đặt hệ thống [Click here](Picture1.png)
- Phần 2 (lỗi phiên bản)

- ---

# Trả lời câu hỏi
- So sánh REST và GraphQL về Payload:
Khi dùng REST API để “lấy tất cả”, server sẽ trả về toàn bộ dữ liệu của resource, kể cả những trường không cần thiết. Điều này làm payload lớn, tốn băng thông và thời gian xử lý. Ngược lại, GraphQL cho phép client chỉ định chính xác trường cần lấy (ví dụ chỉ lấy name và price thay vì toàn bộ sản phẩm). Nhờ đó payload nhỏ hơn, truyền tải nhanh hơn, giảm chi phí mạng và tăng hiệu năng ứng dụng.
- Thay đổi giá sản phẩm qua Headless API:
Trong GraphQL, hành động thay đổi dữ liệu (thêm, sửa, xóa) được thực hiện bằng Mutation. Query chỉ dùng để đọc dữ liệu, không làm thay đổi trạng thái hệ thống. Vì việc cập nhật giá sản phẩm là thao tác ghi dữ liệu mới vào database, nên phải dùng Mutation. Mutation đảm bảo server hiểu đây là yêu cầu thay đổi và thực hiện cập nhật đúng logic nghiệp vụ.
