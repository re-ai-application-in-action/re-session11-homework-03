# BÀI 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Lý do thất bại của cách tiếp cận cũ (Giao phó hoàn toàn cho AI)
Nếu chỉ đưa prompt *"Tìm lỗi và sửa code giúp tôi"*, AI sẽ bị "mù nghiệp vụ" (Business Blindness). AI luôn ngầm định rằng cấu trúc logic (> 500000) do con người viết ra là **đúng ý đồ kinh doanh**, và nó chỉ làm nhiệm vụ dọn dẹp các lỗi cú pháp (Syntax Error) hoặc tối ưu code cho ngắn gọn (ví dụ: dùng toán tử 3 ngôi `return order.getTotalAmount() > 500000;`). 
Để AI có thể bắt được lỗi "Logical Bug", chúng ta BẮT BUỘC phải cung cấp "Luật nghiệp vụ (Business Rule)" làm hệ quy chiếu cho AI so sánh và tự phát hiện điểm bất thường.

## 2. Nội dung Prompt nâng cao (Dò lỗi + Refactor)

```text
Hãy đóng vai trò là Senior QA Engineer và Clean Code Specialist. 
[Ngữ cảnh]: Khối mã nguồn dưới đây dùng để kiểm tra xem một đơn hàng có được hưởng đặc quyền Miễn phí vận chuyển (Freeship) hay không. 
[Luật nghiệp vụ (Business Rule)]: Theo chính sách công ty, "Đơn hàng có tổng giá trị từ 500.000 VNĐ trở lên (tức là LỚN HƠN HOẶC BẰNG) mới đủ điều kiện freeship".
[Mục tiêu]:
1. So chiếu mã nguồn hiện tại với Luật nghiệp vụ để tìm ra lỗi sai logic (Logical Bug). 
2. Tái cấu trúc (Refactor) lại hàm để loại bỏ khối if-else thừa thãi, giúp code ngắn gọn và tuân thủ Clean Code.
[Ràng buộc & Định dạng]: Trình bày ngắn gọn lỗi sai ở 1 dòng. Sau đó cung cấp đoạn mã Java đã được sửa lỗi và tối ưu bên trong code block.

Mã nguồn hiện tại:
public boolean isEligibleForFreeship(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

## 3. Kết quả đầu ra (Dò lỗi & Code đã Refactor của AI)

**Lỗi phát hiện (Bug Identified):**
Đoạn mã hiện tại sử dụng toán tử `>` (lớn hơn), điều này bỏ sót trường hợp đơn hàng tròn 500.000 VNĐ, vi phạm luật nghiệp vụ. Cần sửa thành toán tử `>=` (lớn hơn hoặc bằng). Đồng thời, khối `if-else` trả về `true/false` là không cần thiết vì biểu thức so sánh đã tự trả về `boolean`.

**Mã nguồn đã Refactor (Clean Code):**
```java
public boolean isEligibleForFreeship(Order order) {
    // Sửa lỗi toán tử và trả về trực tiếp kết quả của biểu thức boolean
    return order.getTotalAmount() >= 500000;
}
```
