# Tự luyện đề

Trang web tự học: dán đề trắc nghiệm hoặc tự luận có sẵn hoặc mở tệp Word, PDF, trang tự tách câu, chia theo chương rồi cho luyện từng câu, điền phiếu trả lời, học thẻ và thi thử. Câu tự luận có gợi ý từng ý, đối chiếu với bài mẫu và ôn lại ý còn thiếu.

- Cả trang là một tệp `index.html`, không cần cài đặt hay build. Mở tệp bằng trình duyệt là chạy.
- Câu hỏi và kết quả nằm trong trình duyệt của người dùng, không gửi lên máy chủ. Mục **Sao lưu** lưu tất cả thành một tệp để chuyển sang máy khác.
- Kho này không chứa câu hỏi hay tài liệu môn học.

## Format câu hỏi

```
Chương 1. Hồ quang điện
Câu 1. Hồ quang điện là gì?
A. Hiện tượng phóng điện trong chất khí
B. Hiện tượng cảm ứng điện từ
Đáp án: A
Giải thích: Chất khí bị ion hóa nên dẫn điện.

Câu 2. Trình bày các cách dập hồ quang.
Đáp án:
- Kéo dài hồ quang
- Làm nguội thân hồ quang

Thuật ngữ :: định nghĩa
```

## Đưa lên Vercel

Import kho này, để Framework Preset là **Other**, không cần lệnh build. Mỗi lần nhánh `main` thay đổi, Vercel tự cập nhật trang.
