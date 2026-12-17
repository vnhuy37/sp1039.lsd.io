# SP1039 Exam Hub – Ôn thi Lịch sử Đảng Cộng sản Việt Nam

Ứng dụng web tĩnh (Single-File HTML) hỗ trợ sinh viên ôn tập và thi thử trắc nghiệm môn **Lịch sử Đảng Cộng sản Việt Nam (SP1039)** với giao diện hiện đại, hỗ trợ Dark Mode và lưu tiến độ tự động trên trình duyệt.

## Tính năng nổi bật

- **Tổng quan:** Theo dõi tiến độ học tập theo chương, độ chính xác, số thẻ Flashcard đã thuộc, điểm thi cao nhất và lịch sử 5 lần thi gần nhất.
- **Đề thi mẫu:** Tạo đề thi ngẫu nhiên (20 / 40 / 60 câu), chọn phạm vi theo từng chương, đồng hồ đếm ngược, bảng điều hướng câu hỏi, đánh dấu xem lại, chấm điểm tự động và xem lại chi tiết kèm giải thích.
- **Ngân hàng câu hỏi (130 câu):** Đã kiểm chứng và đính chính theo giáo trình. Hỗ trợ tìm kiếm không dấu, lọc theo chương/câu đính chính/câu hay sai/đã lưu, chế độ *Luyện tập* hoặc *Xem đáp án*, và xáo trộn câu hỏi.
- **Flashcard C1–C3 (36 thẻ):** Thẻ lật 3D tổng hợp các mốc trọng tâm của 3 chương, phân loại *Cần ôn lại* / *Đã thuộc*.
- **Sổ tay & Mốc lịch sử:** Dòng thời gian lịch sử (1930–nay) có bộ lọc tìm kiếm và 4 bảng so sánh kinh điển (Cương lĩnh 2/1930 vs Luận cương 10/1930, 3 bước đột phá trước Đổi mới, Cương lĩnh 1991 vs 2011, các chiến lược chiến tranh của Mỹ).

## Phím tắt hỗ trợ

| Ngữ cảnh | Phím tắt | Chức năng |
| :--- | :--- | :--- |
| **Đề thi mẫu** | `A–D` / `1–4` | Chọn đáp án |
| **Đề thi mẫu** | `←` / `→` | Chuyển câu trước / sau |
| **Đề thi mẫu** | `F` | Đánh dấu xem lại |
| **Flashcard** | `Space` | Lật thẻ |
| **Flashcard** | `←` / `→` | Chuyển thẻ trước / sau |
| **Flashcard** | `1` / `2` | Đánh dấu *Cần ôn lại* / *Đã thuộc* |

## Triển khai trên GitHub Pages

1. Tạo một repository mới trên GitHub và tải lên hai tệp `index.html` và `README.md`.
2. Vào **Settings** → **Pages**.
3. Tại mục **Build and deployment**, chọn Branch `main` (thư mục `/root`) rồi nhấn **Save**.
4. Chờ vài phút để GitHub xuất bản đường dẫn trang web.

---
*Lưu ý: Mọi tiến độ học tập được lưu cục bộ bằng `localStorage` trên trình duyệt của người dùng.*
