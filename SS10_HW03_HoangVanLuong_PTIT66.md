### Prompt thiết kế cho Antigravity

```text
# Role
Act as a Senior System Analyst và Business Analyst có kinh nghiệm phân tích mã nguồn Java và xây dựng tài liệu SRS.

# Objective
Phân tích đoạn mã CartService.java đã được index trong Antigravity. Xác định các lỗ hổng logic trong chức năng thêm sản phẩm vào giỏ hàng và xây dựng danh sách Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ vá lỗi.

# Context
Dự án: Guai-api
Module: Cart
Chức năng: addToCart(Long userId, Long productId, int quantity)

Hãy phân tích toàn bộ luồng xử lý của phương thức, bao gồm việc lấy Product, kiểm tra CartItem và lưu dữ liệu vào CartRepository.

# Tasks
1. Phân tích logic hiện tại và chỉ ra các điểm thiếu sót hoặc rủi ro.
2. Đặc biệt kiểm tra các trường hợp:
   - quantity <= 0 (bằng 0 hoặc âm).
   - quantity lớn hơn số lượng tồn kho (Inventory).
   - Tổng số lượng sau khi cộng vào giỏ vượt quá tồn kho.
   - Product không tồn tại.
3. Đề xuất cách xử lý phù hợp cho từng lỗi.
4. Sinh danh sách Business Rules theo chuẩn SRS để Dev có thể triển khai bản vá.
5. Nếu có giả định ngoài mã nguồn, ghi rõ trong mục Assumptions, không tự suy diễn.

# Output Format
## Logic Issues
- Issue ID
- Description
- Impact
- Recommendation

## Business Rules
- Rule ID
- Rule Name
- Rule Description

## Assumptions
```

---

### Business Rules do AI sinh ra

```text
# Business Rules

## BR-01: Kiểm tra sự tồn tại của sản phẩm
- Hệ thống phải xác minh sản phẩm tồn tại trước khi thêm vào giỏ hàng.
- Nếu sản phẩm không tồn tại, trả về lỗi "Product not found".

## BR-02: Số lượng thêm vào phải lớn hơn 0
- Giá trị quantity phải là số nguyên dương.
- Nếu quantity <= 0, hệ thống từ chối yêu cầu và trả về thông báo lỗi "Quantity must be greater than zero".

## BR-03: Không được vượt quá số lượng tồn kho
- Số lượng sản phẩm yêu cầu thêm không được lớn hơn số lượng tồn kho hiện có.
- Nếu vượt quá tồn kho, hệ thống từ chối yêu cầu và thông báo số lượng khả dụng.

## BR-04: Kiểm tra tổng số lượng trong giỏ hàng
- Nếu sản phẩm đã tồn tại trong giỏ hàng, hệ thống phải tính:
  Total Quantity = Current Quantity + Requested Quantity.
- Tổng số lượng sau khi cập nhật không được vượt quá Inventory.

## BR-05: Không cho phép tồn kho âm
- Hệ thống không được tạo trạng thái dẫn đến tồn kho âm hoặc bán vượt số lượng tồn kho.

## BR-06: Chỉ cập nhật giỏ hàng khi dữ liệu hợp lệ
- Chỉ thực hiện lưu CartItem khi tất cả các điều kiện kiểm tra đều thành công.
- Nếu bất kỳ điều kiện nào không hợp lệ, dữ liệu không được ghi xuống cơ sở dữ liệu.

## BR-07: Ghi nhận lỗi nghiệp vụ
- Các trường hợp vi phạm quy tắc nghiệp vụ phải được trả về thông báo lỗi rõ ràng và ghi log để phục vụ kiểm tra, giám sát.

## BR-08: Đảm bảo tính nhất quán dữ liệu
- Việc cập nhật số lượng trong giỏ hàng phải đảm bảo tính nhất quán, tránh phát sinh dữ liệu không hợp lệ khi có nhiều yêu cầu cập nhật đồng thời.
```
