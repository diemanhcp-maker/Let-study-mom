# Nói Tiếng Úc cừng Derick 🦘

Ứng dụng web học nghe và nói tiếng Anh Úc thực tế cho người Việt sống tại Úc.

- 10 chủ đề × 100 câu = 1.000 câu giao tiếp (tiếng Anh Úc, nghĩa tiếng Việt, ngữ cảnh, câu đáp mẫu kèm bản dịch)
- Nghe giọng en-AU (chọn nam/nữ, nghe chậm), luyện nói bằng micro hoặc bằng cách gõ câu
- Đóng vai AI người Úc (chế độ Demo chạy ngay, có sẵn chỗ nối Gemini)
- Streak: học tối thiểu 1 câu mỗi ngày là giữ chuỗi
- Giao diện Tiếng Việt / English, lưu tiến độ trong localStorage

## Chạy thử
Mở file `index.html` bằng Chrome hoặc Safari. Không cần cài đặt hay build.

## Đăng lên GitHub Pages
1. Tạo repository mới, tải `index.html` và `README.md` lên.
2. Vào Settings → Pages → Source: chọn nhánh `main`, thư mục `/ (root)` → Save.
3. Sau ít phút trang chạy tại `https://<tên-bạn>.github.io/<tên-repo>/`.

## Nối AI thật (tùy chọn)
Trong `index.html`, tìm `const API_KEY=''` và dán khóa Gemini vào để chạy thử trên máy.
Không đưa khóa thật lên GitHub. Khi triển khai công khai, hãy gọi AI qua một máy chủ trung gian giữ khóa.

## Lưu ý
Micro và nhận diện giọng nói cần Chrome hoặc Safari và quyền truy cập micro (trang phải chạy qua https hoặc mở từ máy).
Nếu không dùng được, ứng dụng tự chuyển sang chế độ gõ câu và nghe đối chiếu.
