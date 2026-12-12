# Thanh Mai's study corner

Trang web học bài, ôn tập bằng thẻ ghi nhớ và làm bài trắc nghiệm. Dùng được trên máy tính và điện thoại.

## Tính năng

- **Học bài:** đọc ghi chú bài học (hỗ trợ `# tiêu đề`, `- gạch đầu dòng`, `**đậm**`, `==tô màu==`).
- **Ôn tập:** lật thẻ, đánh dấu "Nhớ rồi / Chưa nhớ"; thẻ nhớ rồi quay lại sau 1, 3, 7, 14, 30 ngày.
- **Trắc nghiệm:** 4 đáp án, giải thích ngay, làm lại câu sai, lịch sử điểm.
- **Bộ bài:** tạo / sửa / xóa bộ bài, thêm nhanh nhiều câu theo dạng
  `Câu hỏi | Đáp án | đáp án sai 1; đáp án sai 2 | giải thích`.

## Bộ câu hỏi có sẵn

Ôn thi viên chức y tế, môn Kiến thức chung (168 câu, soạn từ tài liệu tóm tắt):

| Bộ | Số câu |
|---|---|
| Đề thi thử tổng hợp (gộp tất cả) | 168 |
| Luật Khám bệnh, chữa bệnh 2023 | 64 |
| Luật Bảo hiểm y tế sửa đổi 2024 | 19 |
| Nghị định 115/2020 về viên chức | 49 |
| Luật Viên chức 2025 | 36 |

Câu hỏi gốc nằm trong thư mục `data/`, mỗi dòng: `Câu hỏi | Đáp án | sai 1; sai 2; sai 3 | giải thích`.

## Chạy

Chỉ là một file `index.html`, mở trực tiếp trong trình duyệt hoặc đăng lên GitHub Pages.
Khi mở ngoài Claude, dữ liệu được lưu trong trình duyệt (localStorage) của từng máy.
