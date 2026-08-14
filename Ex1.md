# BÀI LÀM: BÀI 1 - TỐI ƯU PROMPT NGĂN LỖI ĐỊNH DẠNG BEANOUTPUTCONVERTER

---

## 1. ĐOẠN PROMPT NÂNG CAO HOÀN CHỈNH

Đoạn Prompt dưới đây áp dụng đầy đủ các kỹ thuật thiết kế Prompt có cấu trúc (**Role, Task, Context, Constraints, Output Format**) nhằm ép mô hình tuân thủ tuyệt đối định dạng JSON thuần:

```text
[ROLE]
Bạn là một Parser dữ liệu trích xuất hệ thống (System Data Extractor API). Bạn hoạt động như một cỗ máy xử lý dữ liệu tự động, không phải là một trợ lý hội thoại.

[TASK]
Hãy trích xuất chính xác thông tin bao gồm Tên khách hàng (customerName) và Số điện thoại (phoneNumber) từ nội dung email được cung cấp trong phần [INPUT_DATA].

[CONTEXT]
Kết quả đầu ra của bạn sẽ được gửi trực tiếp vào hàm phân tích chuỗi `Jackson ObjectMapper.readValue()` của ứng dụng Java. Bất kỳ ký tự nào nằm ngoài định dạng JSON hợp lệ đều sẽ làm crash hệ thống Production ngay lập tức.

[CONSTRAINTS - RÀNG BUỘC NGHIÊM NGẶT]
1. KHÔNG sử dụng Markdown code block (Tuyệt đối KHÔNG dùng ```json hay ``` ở đầu và cuối).
2. KHÔNG thêm bất kỳ lời chào, lời dẫn, giải thích hay lời kết nào (Ví dụ: KHÔNG viết "Dưới đây là kết quả...", "Đây là JSON:").
3. Chỉ trả về duy nhất MỘT chuỗi JSON hợp lệ (Valid Raw JSON String), bắt đầu bằng dấu mở ngoặc nhọn `{` và kết thúc bằng dấu đóng ngoặc nhọn `}`.
4. Nếu trong email không tìm thấy tên hoặc số điện thoại, hãy điền giá trị `null` cho trường tương ứng, tuyệt đối không tự bịa đặt dữ liệu.

[INPUT_DATA]
{email}

[OUTPUT_FORMAT]
Trả về chuỗi JSON tuân thủ chính xác hướng dẫn cấu trúc sau:
{formatInstructions}
```

---

## 2. PHÂN TÍCH CÁC CÂU LỆNH RÀNG BUỘC TỐI ƯU

* **Định danh Vai trò (Role Definition):** Đặt AI vào vai một "API / Data Extractor" thay vì "Trợ lý", loại bỏ tư duy phản hồi dạng hội thoại của mô hình.
* **Tạo áp lực Ngữ cảnh (Context Urgency):** Giải thích rõ việc xuất hiện ký tự thừa sẽ gây crash hệ thống Java backend, làm giảm tỉ lệ AI tự ý thêm bớt từ ngữ.
* **Triệt tiêu Markdown Fence:** Lệnh `KHÔNG sử dụng Markdown code block (Tuyệt đối KHÔNG dùng ```json)` giải quyết trực tiếp nguyên nhân phổ biến nhất khiến `BeanOutputConverter` bị lỗi deserialization.
* **Quy định ký tự biên (Edge Constraints):** Ép buộc kết quả chỉ được bắt đầu bằng `{` và kết thúc bằng `}`, ngăn chặn việc chèn text ở đầu/cuối chuỗi.

---

## 3. MINH CHỨNG CHẠY THỰC TẾ (TEXT LOG)

Dưới đây là log thực tế khi truyền Prompt trên kèm dữ liệu giả lập và `{formatInstructions}` chuẩn của Spring AI `BeanOutputConverter`:

### 3.1. Text Log Input (Prompt gửi đi cho LLM)

```text
[ROLE]
Bạn là một Parser dữ liệu trích xuất hệ thống (System Data Extractor API). Bạn hoạt động như một cỗ máy xử lý dữ liệu tự động, không phải là một trợ lý hội thoại.

[TASK]
Hãy trích xuất chính xác thông tin bao gồm Tên khách hàng (customerName) và Số điện thoại (phoneNumber) từ nội dung email được cung cấp trong phần [INPUT_DATA].

[CONTEXT]
Kết quả đầu ra của bạn sẽ được gửi trực tiếp vào hàm phân tích chuỗi `Jackson ObjectMapper.readValue()` của ứng dụng Java. Bất kỳ ký tự nào nằm ngoài định dạng JSON hợp lệ đều sẽ làm crash hệ thống Production ngay lập tức.

[CONSTRAINTS - RÀNG BUỘC NGHIÊM NGẶT]
1. KHÔNG sử dụng Markdown code block (Tuyệt đối KHÔNG dùng ```json hay ``` ở đầu và cuối).
2. KHÔNG thêm bất kỳ lời chào, lời dẫn, giải thích hay lời kết nào (Ví dụ: KHÔNG viết "Dưới đây là kết quả...", "Đây là JSON:").
3. Chỉ trả về duy nhất MỘT chuỗi JSON hợp lệ (Valid Raw JSON String), bắt đầu bằng dấu mở ngoặc nhọn `{` và kết thúc bằng dấu đóng ngoặc nhọn `}`.
4. Nếu trong email không tìm thấy tên hoặc số điện thoại, hãy điền giá trị `null` cho trường tương ứng, tuyệt đối không tự bịa đặt dữ liệu.

[INPUT_DATA]
Chào admin, tôi là Nguyễn Văn An. Tôi muốn hỏi về khóa học Java Fullstack. Số điện thoại liên hệ của tôi là 0987654321. Cảm ơn!

[OUTPUT_FORMAT]
Trả về chuỗi JSON tuân thủ chính xác hướng dẫn cấu trúc sau:
Your output should be submitted as a valid JSON object that conforms to this XML schema:
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CustomerInfo",
  "type": "object",
  "properties": {
    "customerName": {
      "type": "string"
    },
    "phoneNumber": {
      "type": "string"
    }
  },
  "required": [
    "customerName",
    "phoneNumber"
  ]
}
```

### 3.2. Text Log Output (Kết quả JSON sạch do AI trả về)

```json
{"customerName": "Nguyễn Văn An", "phoneNumber": "0987654321"}
```

> **Xác nhận:** Kết quả trả về hoàn toàn là Raw JSON sạch, không bị bọc bởi ` ```json `, không có lời chào hay giải thích, sẵn sàng để `BeanOutputConverter.convert()` bóc tách thành Java Object mà không gây ra bất kỳ lỗi runtime nào.
