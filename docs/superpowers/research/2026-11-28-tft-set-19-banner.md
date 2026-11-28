# Tham chiếu thiết kế banner ĐTCL Mùa 19

Banner hiện tại trong `tft-set-19.html` dùng ảnh WebP nhúng, tiêu đề “Nhạc Hội Muôn Màu” và dòng phiên bản PBE ở ngay trên bảng tộc/hệ. Bảng là nội dung người đọc cần tra cứu sau khi nhìn thấy banner.

## Quan sát từ nguồn chính thức

- **Tổng quan Nhạc Hội Muôn Màu.** Ở đầu trang, Riot đặt toàn bộ tranh chủ đề Mùa 19 với tia đèn xanh ngọc và hồng trước phần bài viết, dùng một lớp ảnh mờ để mở rộng nền. Riot mở bài bằng lời mời bước lên sân khấu trung tâm, nêu chất nhạc riêng của K/DA, Pentakill, Heartsteel và True Damage, rồi chuyển sang các mục về Mở Khóa, Nhiệm Vụ Kim Cương và nhạc biến chuyển theo đội hình. Riot mô tả các bản nhạc hòa vào nhau theo thời gian thực trong trận. Nhiều mục tộc/hệ có clip nhúng ngay sau mô tả. [Tổng quan Mùa 19 của Riot](https://teamfighttactics.leagueoflegends.com/vi-vn/news/media/tft-set-19-prismatic-tour-overview/)
- **Cinematic và Dev Drop.** Hình đại diện của cinematic chia ba nhân vật thành các mảng xanh ngọc, hồng và lam, với tên mùa màu trắng đặt về góc dưới trái. Riot giới thiệu phim bằng hình ảnh giành ánh đèn sân khấu, còn Dev Drop là mục giải thích cách phối đội hình và cơ chế mở khóa. [Mục tin TFT của Riot](https://teamfighttactics.leagueoflegends.com/en-us/news/), [cinematic chính thức](https://www.youtube.com/watch?v=W6YRmDZgQCQ), [hình đại diện cinematic](https://i.ytimg.com/vi/W6YRmDZgQCQ/maxresdefault.jpg), [Dev Drop chính thức](https://www.youtube.com/watch?v=hJKy8LXAr9k)
- **Convergence Fest.** Khu vực đầu trang dùng nền tím đậm với các dải sáng cong lớn. Logo chuyển từ cam sang xanh lam, còn tên sự kiện, ngày và nút mua vé được đặt thành một cụm cố định bên trái. Riot đặt DJ Sona vào lời giới thiệu phần tiệc bế mạc và dành mục riêng cho The Encore. [Trang Convergence Fest](https://convergencefest.riotgames.com/en-us/), [thông tin The Encore](https://teamfighttactics.leagueoflegends.com/en-us/news/community/convergence-fest-side-events-and-the-encore-details/)
- **Fortnite Festival.** Ảnh mở đầu cho thấy ban nhạc đang biểu diễn dưới bầu trời hồng tím. Trailer được nhúng sau đoạn giới thiệu, rồi đến các liên kết nhảy mục và phần giải thích Main Stage, Jam Stage. [Trang ra mắt Fortnite Festival của Epic](https://www.fortnite.com/news/take-your-stage-in-fortnite-festival?lang=en-US)

Các nhận xét về cinematic và Dev Drop dựa trên hình đại diện và mô tả của Riot. YouTube giới hạn truy cập video trong phiên kiểm tra này.

## Hai hướng thiết kế

1. **Sân khấu lên đèn.** Dùng lại tranh Mùa 19, đặt sân khấu và nhân vật chính ở nửa phải. Tên mùa và nhãn PBE nằm trên nền tím đậm bên trái. Khi mở trang, đèn xanh ngọc và hồng bật so le, rồi một vệt sáng quét qua ảnh. Toàn bộ chuyển động hoàn tất sau khoảng 3–4 giây. Nút “Xem bảng tộc/hệ” dẫn trực tiếp tới bảng. Đây là hướng đề xuất cho bản HTML hiện tại.
2. **Đổi tông theo ban nhạc.** Cho người dùng chọn K/DA, Heartsteel hoặc Pentakill để chuyển màu đèn và nhịp mở màn. Phương án này bám sát ý tưởng phối nhạc theo đội hình của Riot và cần thêm nút chọn cùng trạng thái cho từng ban. [Hệ thống âm nhạc theo đội hình của Riot](https://teamfighttactics.leagueoflegends.com/vi-vn/news/media/tft-set-19-prismatic-tour-overview/)

Với hướng sân khấu lên đèn, ưu tiên CSS nội tuyến, ảnh WebP đã nhúng và chuyển động nằm trong phần tranh. Giữ tiêu đề đọc được ngay và bố cục gọn trên điện thoại. Người dùng bật giảm chuyển động thấy luôn trạng thái cuối của banner. [Hướng dẫn giảm chuyển động của W3C](https://www.w3.org/WAI/WCAG22/Techniques/css/C39.html)
