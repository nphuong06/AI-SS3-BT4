### **Đáp án lựa chọn: Phương án C**

## **Phân tích chi tiết**

### **Vì sao Phương án C đúng với quy trình Iterative Prompting?**

**Quy trình Iterative Prompting gồm 3 bước:**

1. Đánh giá: Xem xét kết quả AI trả về, nhận ra rằng thuật toán duyệt từ `2 → n-1` quá chậm.  
2. Nhận diện lỗi: Chỉ rõ vấn đề: vòng lặp duyệt toàn bộ số lớn gây độ phức tạp O(n).  
3. Tinh chỉnh: Đưa ra chỉ dẫn bổ sung: yêu cầu AI sửa vòng lặp chỉ chạy đến `Math.sqrt(n)`, giảm độ phức tạp xuống O(√n).

**→** Phương án C giữ nguyên phiên chat, phản hồi trực tiếp, giúp AI học từ ngữ cảnh trước đó và cải thiện kết quả. Đây chính là tư duy lặp – tối ưu: không bỏ đi, không làm lại từ đầu, mà tinh chỉnh dựa trên phản hồi.

### **Tại sao Phương án A không hiệu quả?**

* Bỏ cuộc: Không áp dụng Iterative Prompting. Người dùng tự viết lại code → mất đi lợi ích của AI.  
* Không học hỏi: AI không được hướng dẫn để cải thiện, dẫn đến lãng phí công cụ.

### **Tại sao Phương án B không hiệu quả?**

* Mở phiên mới: Mất ngữ cảnh trước đó, AI không biết bạn muốn tối ưu gì.  
* Đổi từ viết hoa: Không phải tinh chỉnh logic, chỉ thay đổi hình thức → không giúp AI hiểu yêu cầu mới.  
* Kết quả: AI có thể trả về cùng đoạn code chậm như trước.

## **Kết luận**

* Phương án C là lựa chọn tối ưu vì thể hiện đúng quy trình Iterative Prompting: Đánh giá → Nhận diện lỗi → Tinh chỉnh.  
* Phương án A và B không mang lại hiệu quả thực tế vì hoặc bỏ qua AI, hoặc không cung cấp chỉ dẫn logic rõ ràng.

