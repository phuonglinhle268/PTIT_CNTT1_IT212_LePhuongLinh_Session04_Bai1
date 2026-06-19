# Bài 1: Phân tích & Lựa chọn Prompt tối ưu hóa mã nguồn

## 1. Đáp án lựa chọn

**Đáp án: B**

---

## 2. Lí do

### Prompt B

> "Hãy đóng vai trò là một Java Senior Developer. 
Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService 
trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm). 
Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, 
sử dụng Java 11. 
Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Phương án B là prompt tối ưu nhất vì nó chứa đầy đủ 5 thành phần quan trọng của một Prompt hiệu quả 
gồm: Vai trò (Role), Mục tiêu (Task), Ngữ cảnh (Context), Ràng buộc (Constraint) và Định dạng đầu ra (Format).

### 2.1 Vai trò (Role)

Prompt quy định:

> "Hãy đóng vai trò là một Java Senior Developer."

Điều này giúp AI:

* Áp dụng tư duy của một lập trình viên có kinh nghiệm.
* Tuân theo các nguyên tắc Clean Code.
* Ưu tiên khả năng đọc hiểu và bảo trì mã nguồn.
* Đưa ra giải pháp phù hợp với thực tế dự án.

---

### 2.2 Mục tiêu (Task)

Prompt xác định rất rõ:

> "Tái cấu trúc logic rẽ nhánh lồng nhau thành guard clauses (return sớm)."

AI biết chính xác cần:

* Loại bỏ các if-else lồng nhau.
* Chuyển sang sử dụng Guard Clauses.
* Giữ nguyên mục đích của hàm.
* Không thay đổi thuật toán nghiệp vụ.

Mục tiêu rõ ràng giúp AI tránh sinh ra lời giải sai hướng.

---

### 2.3 Ngữ cảnh (Context)

Prompt cung cấp:

> "Class DiscountService có logic rẽ nhánh phức tạp."

AI hiểu được rằng:

* Đây là mã nguồn của dự án cũ.
* Mục tiêu là refactor.
* Cần giữ nguyên nghiệp vụ tính toán chiết khấu.
* Không phải viết lại toàn bộ chương trình.

Ngữ cảnh giúp AI tạo ra kết quả sát với yêu cầu thực tế.

---

### 2.4 Ràng buộc (Constraint)

Prompt quy định:

* Giữ nguyên logic nghiệp vụ.
* Không thay đổi kiểu dữ liệu đầu vào.
* Không thay đổi kiểu dữ liệu đầu ra.
* Sử dụng Java 11.

Đây là thành phần rất quan trọng vì:

* Tránh AI thay đổi thuật toán.
* Tránh thay đổi chữ ký phương thức (method signature).
* Đảm bảo code tương thích với hệ thống hiện có.
* Giảm nguy cơ phát sinh lỗi nghiệp vụ.

---

### 2.5 Định dạng đầu ra (Format)

Prompt yêu cầu:

> "Trình bày dưới dạng khối mã Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Điều này giúp:

* Dễ dàng sao chép vào IDE.
* Dễ đưa vào báo cáo.
* Người đọc hiểu được lý do refactor.
* Đảm bảo kết quả có cấu trúc rõ ràng.

---

## 3. Phân tích lý do loại trừ phương án A

### Prompt A

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

#### a. Không có Vai trò (Role)

AI không biết:

* Đóng vai Senior Developer hay Junior Developer.
* Có cần áp dụng Clean Code hay không.

Do đó kết quả có thể không ổn định.

---

#### b. Mục tiêu mơ hồ

Cụm từ:

> "Đẹp hơn"

là một khái niệm rất chung chung.

AI có thể:

* Chỉ đổi tên biến.
* Chỉnh format.
* Thêm comment.
* Hoặc viết lại hoàn toàn.

Không có gì đảm bảo AI sẽ sử dụng Guard Clauses như yêu cầu đề bài.

---

#### c. Không có Ràng buộc

AI có thể:

* Đổi kiểu dữ liệu.
* Đổi tên phương thức.
* Thay đổi logic tính chiết khấu.

Điều này dễ gây sai lệch nghiệp vụ.

---

#### d. Không có Định dạng đầu ra

AI có thể:

* Trả lời bằng văn bản.
* Chỉ đưa đoạn code ngắn.
* Không giải thích.

Điều này gây khó khăn khi sử dụng trong báo cáo.

---

## 4. Phân tích lý do loại trừ phương án C

### Prompt C

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

#### a. Sai mục tiêu kỹ thuật

Đề bài yêu cầu:

* Sử dụng Guard Clauses (return sớm).

Trong khi đó Prompt C lại yêu cầu:

* Sử dụng Stream API.

Đây là hai hướng tiếp cận hoàn toàn khác nhau.

---

#### b. Stream API không phù hợp với bài toán

Stream API thường dùng để:

* Xử lý Collection.
* Filter dữ liệu.
* Map dữ liệu.
* Reduce dữ liệu.

Trong khi đoạn code đang xử lý:

* Điều kiện nghiệp vụ.
* Rẽ nhánh if-else.
* Quy tắc tính chiết khấu.

Việc ép sử dụng Stream API:

* Không giúp code dễ đọc hơn.
* Làm tăng độ phức tạp.
* Đi ngược nguyên tắc Clean Code.

---

#### c. Tiêu chí "ngắn gọn nhất có thể" tiềm ẩn rủi ro

AI có thể tạo ra đoạn code như:

```java
return type.equals("VIP")
       ? (amount > 1000 ? (isHoliday ? amount * 0.25 : amount * 0.20) : amount * 0.15)
       : (amount > 500 ? (isHoliday ? amount * 0.10 : amount * 0.05) : 0);
```

Mặc dù ngắn nhưng:

* Khó đọc.
* Khó bảo trì.
* Khó mở rộng.
* Không đáp ứng mục tiêu Clean Code của đề bài.

---

## 5. Kết luận

Phương án **B** là lựa chọn tối ưu nhất vì đáp ứng đầy đủ 5 thành phần của một Prompt hiệu quả:

| Thành phần             | Có trong Prompt B |
| ---------------------- | ----------------- |
| Vai trò (Role)         | Có                |
| Mục tiêu (Task)        | Có                |
| Ngữ cảnh (Context)     | Có                |
| Ràng buộc (Constraint) | Có                |
| Định dạng (Format)     | Có                |

Trong khi đó:

* Phương án A quá chung chung, dễ tạo ra kết quả không ổn định.
* Phương án C sử dụng kỹ thuật không phù hợp với yêu cầu Guard Clauses và có thể làm giảm tính dễ đọc của mã nguồn.

**=> Đáp án cuối cùng: B.**
