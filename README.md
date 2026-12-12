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

Mở `index.html` trong trình duyệt hoặc đăng lên GitHub Pages.

- Mở trong Claude: tự đồng bộ theo tài khoản Claude.
- Mở ngoài Claude khi chưa cấu hình Firebase: dữ liệu lưu trong trình duyệt (localStorage) của từng máy.
- Mở ngoài Claude khi đã cấu hình Firebase: trang hiện cửa sổ đăng nhập Google trước khi học, rồi đồng bộ giữa các máy.

## Đồng bộ bằng Firebase

1. Tạo project ở https://console.firebase.google.com (tắt Google Analytics cũng được).
2. **Build → Authentication → Get started → Sign-in method → Google → Enable → Save.**
3. **Authentication → Settings → Authorized domains → Add domain:** `nguyenphanphuocthang.github.io`.
4. **Build → Firestore Database → Create database** (chọn vùng `asia-southeast1`, chế độ production).
5. Tab **Rules** của Firestore, dán và bấm **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

6. **Project settings → Your apps → Web (</>)**, đặt tên app, rồi chép đối tượng `firebaseConfig`.
7. Trong `index.html`, thay `const FB_CONFIG=null;` bằng `const FB_CONFIG={...};` với nội dung vừa chép.

Dữ liệu mỗi người nằm ở `users/{uid}` và chỉ chính người đó đọc, ghi được.
Thư viện Firebase 10.14.1 (bản compat) để sẵn trong thư mục `vendor/`, chỉ tải khi trang mở ngoài Claude và đã có cấu hình.
