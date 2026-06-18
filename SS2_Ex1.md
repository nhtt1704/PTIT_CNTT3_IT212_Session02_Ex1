# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

**Thông tin sinh viên:**
- Họ và tên: Phùng Quang Tiến
- Mã sinh viên: B24DTCN159
- Lớp: CNTT2

---

**Đáp án lựa chọn:** Phương án C

### Phân tích chi tiết lý do Phương án C là tối ưu nhất

Phương án C thể hiện chiến lược phân bổ công cụ thông minh, dựa trên việc hiểu rõ **phạm vi hiểu ngữ cảnh (Context Window)** của từng công cụ và giúp giảm thiểu tối đa sự phân tâm do **chuyển đổi ngữ cảnh (Context Switching)**. Cụ thể:

* **Viết tài liệu hướng dẫn API (Sử dụng Web Chat):** Các mô hình ngôn ngữ lớn trên giao diện Web Chat (như ChatGPT, Claude, Gemini) có khả năng lập luận ngôn ngữ tự nhiên xuất sắc và không gian hiển thị rộng rãi. Việc phác thảo tài liệu Markdown đòi hỏi tư duy tổng quát và trình bày văn bản dài, rất phù hợp để thực hiện trên giao diện này, giúp tách biệt luồng tư duy viết tài liệu khỏi luồng tư duy lập trình.
* **Tái cấu trúc lớp `Book` (Sử dụng Trợ lý lập trình cấp cao/Agentic):** Một sự thay đổi ở Entity (đối tượng `Book`) sẽ kéo theo hiệu ứng dây chuyền ở các tầng khác trong mô hình MVC (Repository, Service, Controller). Trợ lý cấp cao có Context Window bao quát toàn bộ dự án (Repository-wide context) sẽ tự động theo dõi, phân tích sự phụ thuộc và cập nhật đồng bộ logic ở cả 4 tệp tin cùng lúc. Lập trình viên không phải thao tác thủ công, tiết kiệm thời gian và tránh lỗi bất đồng bộ.
* **Sửa lỗi cú pháp nhỏ (Sử dụng Inline Code Assistant):** Với một lỗi thiếu dấu chấm phẩy hoặc sai kiểu dữ liệu ngay tại dòng đang code, Trợ lý tiêu chuẩn (Inline) có độ trễ (latency) cực thấp và nhận diện ngữ cảnh cục bộ rất nhanh. Việc sử dụng công cụ này giúp lập trình viên hoàn thành đoạn mã ngay tại chỗ, duy trì trạng thái "flow" (tập trung cao độ) và hoàn toàn triệt tiêu việc phải chuyển đổi ngữ cảnh.

---

### Nhược điểm và giới hạn của các phương án còn lại

**1. Phương án A (Sử dụng Web Chat cho cả 3 tác vụ):**
* **Tác hại của Context Switching:** Việc liên tục sao chép (Copy), chuyển cửa sổ (Alt+Tab) và dán (Paste) mã nguồn từ IDE sang trình duyệt và ngược lại sẽ làm gián đoạn nghiêm trọng luồng suy nghĩ của lập trình viên, gây hao mòn năng lượng (Context Switching Fatigue).
* **Giới hạn Context Window:** Với tác vụ tái cấu trúc 4 tệp tin, việc sao chép thủ công toàn bộ nội dung dán vào Web Chat rất dễ vượt quá giới hạn token của mô hình, khiến AI "quên" ngữ cảnh, sinh ra mã lỗi hoặc không đầy đủ.
* **Lãng phí nguồn lực:** Mất công sao chép một đoạn mã chỉ để sửa một dấu chấm phẩy là cực kỳ thiếu hiệu quả về mặt thời gian.

**2. Phương án B (Sử dụng Inline Code Assistant cho cả 3 tác vụ):**
* **Giới hạn ngữ cảnh cục bộ (Local Context Window):** Trợ lý Inline thường chỉ "nhìn" thấy ngữ cảnh ở tệp đang mở và một số tệp lân cận. Nó không đủ tầm nhìn toàn dự án để tự động nhận biết và sửa đổi đồng loạt `BookService`, `BookController`, hay `BookRepository` khi bạn vừa mới thay đổi `Book.java`. Lập trình viên vẫn phải mở từng file để gợi ý AI, rất dễ bỏ sót lỗi.
* **Không phù hợp để tạo văn bản dài:** Công cụ Inline được thiết kế chủ yếu để dự đoán và tự động hoàn thành các dòng code tiếp theo (autocomplete). Việc bắt nó sinh ra một tài liệu Markdown hướng dẫn API từ đầu sẽ rất khó khăn, đứt đoạn và thiếu tính cấu trúc toàn cục.