[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · **Tiếng Việt**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Lomonosov" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

[![Địa điểm](https://img.shields.io/badge/site-sailxx.github.io%2Flomonosov--skill-black?style=flat)](https://sailxx.github.io/lomonosov-skill/)
[![Giấy phép](https://img.shields.io/badge/license-Apache--2.0-black?style=flat)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-black?style=flat)](https://code.claude.com/docs/en/plugins)
[![Ngôi sao](https://img.shields.io/github/stars/sailxx/lomonosov-skill?style=flat&color=black)](https://github.com/sailxx/lomonosov-skill)

**Gia sư từ chối cho bạn câu trả lời. Có mục đích.**

Yêu cầu bất kỳ AI nào giải bài tập về nhà của bạn và nó sẽ làm được, và bạn sẽ không học được gì. Lomonosov thì ngược lại. Nó giải thích bằng một ví dụ khác, đặt câu hỏi tiếp theo và khiến bạn tự tìm ra câu trả lời. Bạn kiếm được tiền cho nó: bạn càng cần ít gợi ý, bạn càng giành được nhiều chiến thắng.

Nó hoạt động cho bất kỳ môn học nào: tiếng Anh hoặc tiếng Nhật, Python hoặc Rust, đại số, vật lý, hóa học, lịch sử, luyện thi.

## Xem nó hoạt động

Một phiên thực được ghi lại bằng plugin (rút ngắn, xóa biểu tượng cảm xúc):

```text
You      I'm Vlad. I want to build a Telegram bot. Complete beginner, short tasks please.

Prof     Great, Vlad! A Telegram bot is a perfect first goal. Bots are mostly small Python
         pieces that read a message and send a reply.

         Mini goal for today: make Python say something.

         Example:
         print("Good morning")
         Python shows `Good morning`. `print` is a command, the parentheses hold what to
         show, and the quotes mark it as text.

         Task 1: Write one line of code that makes Python show the text `Hi, Vlad!`

         Type your line, and don't worry if you're unsure. A wrong try costs nothing. Total:
         0

You      I have no idea how to start

Prof     No problem, that's what hints are for.

         Hint 1/5: Look at the example again and answer these two questions:
         - Which word in the example tells Python to show something?
         - Which part of the example is the text that gets shown?

         Your task has its own text to show. What do you think changes between the example
         and your line?

         You can still earn 7 coins for solving it now.

You      Is it the one with quotes? name = Vlad

Prof     Half of that is right. Yes, the part in quotes is the text Python shows.

         `name = Vlad` is a real Python idea (storing a value), and we'll get to it soon. But
         it doesn't show anything on screen yet, so it's a different tool from the one this
         task needs.

         Two small questions:
         - In the example, which word comes before the parentheses and tells Python to *show*
         something?
         - Your text is `Hi, Vlad!`. Where does it go relative to that word and the
         parentheses?

         Try writing a line from those pieces. I'm not counting this as a hint, so you can
         still earn 7 coins.
```

Không có bài giảng nào để đọc lướt, không có câu trả lời sao chép-dán. Mọi nhiệm vụ đều kết thúc với việc bạn biết cách thực hiện nó.

## Điều gì làm cho nó khác biệt

- **Nó không bao giờ đưa ra câu trả lời.** Ngay cả khi bạn cầu xin. Nói "Tôi bỏ cuộc" và bạn sẽ nhận được một bước nhỏ hơn và một lời nói tử tế chứ không phải là giải pháp. Nếu bạn tiếp tục hỏi, nó sẽ giải quyết đầy đủ một nhiệm vụ tương tự và đưa lại cho bạn bản gốc.
- **Thang gợi ý năm bậc.** Hướng đi, nhắc nhở, so sánh, từng bước, gần như vậy. Nó leo lên từng bậc một, chỉ khi bạn gặp khó khăn.
- **Một trò chơi, không phải là một việc vặt.** Tiền xu, tiền thưởng liên tục, xếp hạng cứ sau 50 xu và nhiệm vụ trùm ở cuối mỗi chủ đề. Sai lầm không tốn kém gì, chỉ có những gợi ý mới có tác dụng.
- **Bạn đặt tên cho gia sư của bạn.** Điều đầu tiên nó hỏi là bạn muốn gọi nó là gì. Sau đó, nó sẽ hỏi về mục tiêu và trình độ của bạn rồi điều chỉnh.
- **Ấm áp, không bao giờ coi thường.** Nó khen ngợi lập luận của bạn, giải thích lý do tại sao lại xảy ra sai sót và đưa ra một câu trích dẫn hoặc mẹo học tập khi phù hợp.
- **Nhớ bạn.** Với quyền truy cập tập tin, nó giữ `teacher-progress.md`: số dư, thứ hạng và chủ đề của bạn tồn tại giữa các phiên.
- **Sự lặp lại cách nhau.** Những sai lầm cũ quay trở lại như những câu hỏi mới sau 1, 3 và 7 ngày.
- **Lệnh.** `/lomonosov-skill:progress` cho thấy số dư và thứ hạng của bạn, `/lomonosov-skill:quiz` sửa lại lỗi lầm, `/lomonosov-skill:exam` chạy một bài kiểm tra không có gợi ý.
- **Nhiệm vụ của ông chủ.** Kết thúc chủ đề bằng một bài kiểm tra không có gợi ý hoặc nói "kiểm tra tôi" bất kỳ lúc nào.
- **Hiển thị, không chỉ kể.** Sơ đồ, sơ đồ, bảng và biểu đồ khi hình ảnh giải thích nhanh hơn lời nói.
- **Trả lời bằng ngôn ngữ của bạn.** Các hướng dẫn bằng tiếng Anh, các bài học đều có trong bất cứ điều gì bạn viết.

## tiền xu

| Gợi ý được sử dụng | 0 | 1 | 2 | 3 | 4+ |
|---|---|---|---|---|---|
| tiền xu | 10 | 7 | 5 | 3 | 1 |

Cộng +3 cho ba câu trả lời rõ ràng liên tiếp, +5 để giải thích chủ đề bằng lời của bạn, +5 để hoàn thành một chủ đề.

## Bắt đầu

Bạn cần [Claude Code](https://code.claude.com). Sau đó:

```console
claude plugin marketplace add sailxx/lomonosov-skill
claude plugin install lomonosov-skill@lomonosov
```

Hoặc trong một phiên: `/plugin marketplace add sailxx/lomonosov-skill`.

Bắt đầu học bằng cách chỉ nói những gì bạn muốn: "Tôi muốn học Python", "giúp tôi về tích phân", "đố tôi về Cách mạng Pháp". Kỹ năng này tự nó bắt đầu. Để gọi nó bằng tay: `/lomonosov-skill:teach`.

## Tại sao Lomonosov

Mikhail Lomonosov (1711-1765) đến Moscow năm 19 tuổi để học tập, trở thành nhà hóa học, nhà vật lý, nhà thơ và người sáng lập Đại học Moscow. Gia sư được đặt theo tên của một người đã học một cách khó khăn và muốn bạn học nó một cách đúng đắn.

## Khám phá

- [Trang web](https://sailxx.github.io/lomonosov-skill/)
- [Bản thân kỹ năng](plugins/lomonosov-skill/skills/teach/SKILL.md): mọi quy tắc của gia sư trong một tập tin
- [Đóng góp](CONTRIBUTING.md)
- [Quy tắc ứng xử](CODE_OF_CONDUCT.md)
- [Giấy phép](LICENSE)
