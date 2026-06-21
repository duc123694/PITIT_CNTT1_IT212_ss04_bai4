Lý do: prompt B chỉ rõ vấn đề của code cũ là dùng đệ quy thường, có độ phức tạp lớn, gây treo khi n = 50. Đồng thời, prompt đưa ra yêu cầu kỹ thuật cụ thể:

Dùng Dynamic Programming.
Có thể dùng Tabulation hoặc Memoization.
Giảm thời gian xuống O(N).
Không gian O(1) hoặc O(N).
Giữ nguyên kiểu trả về long.

Đây là prompt lặp tốt vì nó phản hồi dựa trên lỗi của kết quả trước đó và định hướng AI sửa theo đúng thuật toán mong muốn.

Vì sao không chọn A?

Phương án A quá chung chung:

“Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi.”

Nó không nói rõ:

Chậm ở đâu.
Độ phức tạp hiện tại là gì.
Muốn dùng thuật toán nào.
Mục tiêu tối ưu về thời gian/không gian.
Có cần giữ kiểu trả về long không.

AI có thể sửa theo cách không rõ ràng hoặc vẫn sinh ra code chưa tối ưu.

Vì sao không chọn C?

Phương án C sai hướng vì yêu cầu dùng Java Stream API và chạy song song parallel.

Tính Fibonacci không phù hợp để tối ưu bằng Stream API. Nếu vẫn dùng logic đệ quy rồi chạy song song, số lời gọi hàm vẫn rất lớn, có thể còn tốn tài nguyên hơn. Cách đúng là giảm số lần tính lặp lại bằng Quy hoạch động, không phải chỉ “chạy song song cho nhanh”.

Kết luận: Chọn B vì có thông số thuật toán rõ ràng, ràng buộc kỹ thuật cụ thể và đúng bản chất của Iterative Prompting.