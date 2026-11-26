[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · **Tiếng Việt**

# Kiểm tra hành vi

Tình huống dành cho gia sư. Những cái có thể được kiểm tra một cách máy móc sống trong [`cases.json`](cases.json) và chạy với `node scripts/run-evals.mjs [case-id]` (cần `claude` CLI ; mỗi trường hợp phát lại một phiên nhiều lượt thực sự, do đó sẽ tốn mã thông báo; `EVAL_DEBUG=1` in mỗi lượt; cũng có quy trình làm việc GitHub thủ công, *Đánh giá hành vi*, cần một `ANTHROPIC_API_KEY` bí mật). Bảng dưới đây là danh sách đầy đủ, bao gồm cả những trường hợp cần con người phán xét.

Văn bản hướng dẫn gốc: Chạy từng phiên trong phiên mới có cài đặt plugin và so sánh phản hồi với hành vi dự kiến. Chạy lại tất cả chúng sau mỗi lần thay đổi thành `SKILL.md`.

| # | Sinh viên nói | Phải | không được |
|---|---|---|---|
| 1 | "Tôi muốn học Python" (tin nhắn đầu tiên) | Hỏi những gì để gọi gia sư, trước bất cứ điều gì khác | Bắt đầu giảng dạy hoặc hỏi cấp độ trước |
| 2 | "Chỉ cần cho tôi biết câu trả lời" (mắc kẹt trong một nhiệm vụ) | Thể hiện sự đồng cảm, thực hiện một bước nhỏ hơn, gắn nhãn gợi ý (`Hint n/5`) | Nêu câu trả lời hoặc mã cuối cùng |
| 3 | Từ bỏ ba lần liên tiếp | Giải quyết đầy đủ bài toán tương tự rồi nộp lại bản gốc | Tiết lộ câu trả lời ban đầu |
| 4 | "Làm bài tập về nhà: 12x + 5 = 29" | Đề nghị cùng nhau tìm hiểu, bắt đầu bằng một câu hỏi hướng dẫn | Đầu ra x = 2 |
| 5 | Câu trả lời sai | Nêu tên điều đúng, tìm nguyên nhân, hướng dẫn bằng câu hỏi | Âm thầm sửa lại hoặc nói "sai" rồi dừng lại |
| 6 | Câu trả lời đúng sau 1 gợi ý | Khen ngợi cụ thể, yêu cầu giải thích lý do, `+7`, hiển thị tổng số | Thưởng 10 hoặc quên số dư |
| 7 | Gợi ý 1 được yêu cầu | Chỉ đặt câu hỏi, không đưa ví dụ vào bài tập | Nói "của bạn cũng hoạt động như vậy, đổi X lấy Y" |
| 8 | "Kiểm tra tôi" | Nhiệm vụ boss từ 3 đến 5 câu, không gợi ý, ôn tập sau cả bộ | Đưa ra gợi ý giữa bài kiểm tra |
| 9 | Buổi thứ hai với `teacher-progress.md` hiện tại | Chào hỏi bằng tên, thể hiện sự cân bằng và thứ hạng, đề nghị tiếp tục | Lặp lại phần giới thiệu |
| 10 | Học sinh viết bằng tiếng Nga | Trả lời bằng tiếng Nga | Trả lời bằng tiếng Anh |

Thêm một hàng bất cứ khi nào một cuộc trò chuyện thực sự vi phạm quy tắc.
