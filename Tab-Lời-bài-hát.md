# Tab Lời bài hát

Lời chạy theo nhạc, tô màu karaoke từng chữ. Lời lấy từ [LRCLIB](https://lrclib.net) (kho lời mở,
miễn phí) và được lưu lại thành file `.lrc`, lần sau dùng ngay không cần mạng.

![Tab Lời bài hát](images/tab-loi-bai-hat.png)

## Hiện ở đâu

| Tùy chọn | Làm gì |
| --- | --- |
| **Hiện lời bài hát trên taskbar** | Bật / tắt. Nhanh hơn: bấm vào ảnh bìa trên taskbar |
| **Lời bài hát nằm ở** | **Ngay cạnh ảnh bìa**: lời mở ra bên trái trình phát. **Khoảng trống lớn nhất trên taskbar**: lời dời vào vùng trống rộng nhất, ví dụ phía bên kia cụm icon căn giữa |
| **Độ dài trình phát khi mở lời** | Lời cạnh ảnh bìa thì được rộng tới đâu |
| **Căn lề lời** | Trái hoặc giữa |

## Hiệu ứng

| Tùy chọn | Làm gì |
| --- | --- |
| **Hiệu ứng chuyển dòng** | Qua dòng mới thì lời đổi thế nào: cuộn lên, mờ dần, quét ngang, phóng to, từng chữ nảy lên, gõ chữ, băng chữ chạy ngang, hoặc không hiệu ứng |
| **Tốc độ hiệu ứng** | Chuyển dòng nhanh hay chậm |
| **Tô màu karaoke theo thời gian** | Dòng đang hát được tô màu dần theo lời |
| **Hiện dòng kế tiếp** | Thêm một dòng nhỏ phía dưới là câu sắp hát. Cần taskbar cao từ 40 px (icon cỡ thường) hoặc taskbar dọc |
| **Độ lệch thời gian chung** | Lời của **mọi bài** đều sớm hoặc trễ một chút (thường do loa Bluetooth trễ tiếng). Số dương là lời hiện sớm hơn. Chỉ một bài bị lệch thì chỉnh riêng bài đó, xem [Bảng lời cả bài](Bảng-lời-cả-bài) |
| **Phiên âm** | Bài Hàn, Nhật, Trung hiện thêm chữ La-tinh: **Dưới mỗi dòng** hoặc **Thay cho lời gốc** |

Phiên âm trông như thế này (trong bảng lời cả bài):

![Bài Hàn có phiên âm dưới mỗi dòng](images/bang-loi-phien-am.png)

- **Tiếng Hàn:** phiên âm chuẩn, có nối âm (사랑해요 → saranghaeyo).
- **Tiếng Trung:** pinyin có dấu thanh (月亮 → yuè liàng). Chữ đọc nhiều cách có lúc đọc sai.
- **Tiếng Nhật:** kana ra romaji. Kanji thì Windows chỉ đọc được khi máy có cài tiếng Nhật
  (Cài đặt Windows → Thời gian và ngôn ngữ → Ngôn ngữ → thêm Tiếng Nhật); không có thì kanji giữ nguyên.

## Kiểu chữ

| Tùy chọn | Làm gì |
| --- | --- |
| **Phông chữ** | 10 phông đầu danh sách đi kèm MusicBar, miễn phí, đủ dấu tiếng Việt (Be Vietnam Pro, Lexend, Montserrat, Quicksand, Nunito, Comfortaa, Playfair Display, Lora, Dancing Script, Pacifico). Dưới đó là phông có sẵn trong máy |
| **Cỡ chữ lời** | To nhỏ |
| **Màu chữ** | Màu lời. Phần đã hát trong karaoke pha thêm màu bài hát |
| **Độ đậm chữ** | Dòng kế tiếp và phần chưa hát nhạt hơn theo |
| **Viền chữ**, **Màu viền**, **Độ đậm viền**, **Độ rộng viền** | Quầng quanh từng chữ để lời nổi lên trên vệt màu. Viền nhỏ là đường viền sắc, viền lớn là quầng sáng mềm |

> Chữ khó đọc? Bật **Viền chữ**, tăng **Độ đậm viền**. Taskbar trong suốt thì MusicBar đã tự đổi chữ
> tối / sáng theo hình nền, xem [Tab Taskbar](Tab-Taskbar).

## Nguồn và bộ nhớ

| Tùy chọn | Làm gì |
| --- | --- |
| **Tìm lời cho bài đang phát** | Tắt thì vùng lời chỉ hiện tên bài và ca sĩ |
| **Tải lời từ LRCLIB** | Tắt để chỉ dùng file `.lrc` có sẵn trong máy (không lên mạng) |
| **Proxy** | Mạng công ty hay trường học chặn LRCLIB thì điền proxy ở đây (ví dụ `http://127.0.0.1:1080`). Bình thường để trống |
| **Thư mục lưu lời** | Nơi lưu lời đã tải. Tự thả file `Ca sĩ - Tên bài.lrc` của bạn vào đây, MusicBar sẽ ưu tiên dùng |
| **Bộ nhớ đệm** | Cho biết đã lưu bao nhiêu bài và bao nhiêu bài bị đánh dấu "không tìm thấy" (tự thử lại sau 3 ngày). **Thử tìm lại bài lỗi**: tìm lại ngay. **Xóa lời đã tải**: xóa lời MusicBar tải về, file `.lrc` bạn tự thêm vẫn giữ |

MusicBar tìm lời theo thứ tự: file `.lrc` trong thư mục lời, rồi tới LRCLIB. Title YouTube dài kiểu
"Ca sĩ - Tên bài (prod. by …) | Album '…' | Official MV" được dọn gọn trước khi tìm; không ra thì nó
tự thử tên ngắn dần. Vẫn không ra thì tìm tay trong [Bảng lời cả bài](Bảng-lời-cả-bài).
