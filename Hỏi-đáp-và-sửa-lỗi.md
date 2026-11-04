# Hỏi đáp và sửa lỗi

**Mục lục:** [Không thấy MusicBar](#không-thấy-musicbar-đâu-cả) ·
[Không có lời](#không-có-lời-bài-hát) · [Lời sai bài](#lời-ra-sai-bài) · [Lời lệch](#lời-chạy-lệch-so-với-nhạc) ·
[Không trong suốt](#taskbar-không-trong-suốt-thanh-tiến-trình-bị-mờ) · [Chữ khó đọc](#chữ-khó-đọc) ·
[Windows chặn](#windows-báo-windows-protected-your-pc) · [Wi-Fi](#danh-sách-wi-fi-trống) ·
[Tắt tạm](#muốn-tắt-tạm-musicbar) · [Báo lỗi](#báo-lỗi-thế-nào)

---

### Không thấy MusicBar đâu cả

- MusicBar **chỉ hiện khi có nhạc**. Mở một bài trên Spotify, YouTube… là thấy. Muốn lúc nào cũng
  hiện thì tắt **Ẩn khi không có nhạc** ở [Tab Chung](Tab-Chung).
- Xem có biểu tượng MusicBar ở khay hệ thống không (bấm mũi tên **^**). Không có tức là MusicBar
  chưa chạy: mở lại từ Start.
- Đang mở game hay video toàn màn hình thì MusicBar tự ẩn.
- Mở Cài đặt, nhìn ô **Đang phát** ở góc dưới bên trái. Nếu ghi "Chưa có gì" trong khi nhạc đang
  chạy, app nhạc đó không báo cho Windows. Hầu hết app đều báo; với trình duyệt, thử bấm dừng rồi
  phát lại.

### Không có lời bài hát

- Bài đó chưa có trên [LRCLIB](https://lrclib.net), hoặc chỉ có lời không kèm thời gian. Thử
  [tìm tay](Bảng-lời-cả-bài#ra-sai-bài-hoặc-không-có-lời) với tên ngắn hơn.
- Máy không vào được lrclib.net (mạng công ty, trường học)? Điền proxy ở [Tab Lời bài hát](Tab-Lời-bài-hát).
- Nhạc không lời thì MusicBar ghi "♪ Nhạc không lời".
- Bài vừa không tìm thấy được nhớ 3 ngày để khỏi hỏi lại. Muốn tìm lại ngay: chuột phải →
  **Lời bài hát** → **Tải lại từ LRCLIB**.

### Lời ra sai bài

Mở [bảng lời cả bài](Bảng-lời-cả-bài), bấm **Tìm lyrics khác**, chọn đúng bài (ưu tiên kết quả
có dấu ✓ và nhãn "Chạy theo nhạc"). MusicBar nhớ lựa chọn này.

### Lời chạy lệch so với nhạc

- Một bài lệch: **lăn chuột trên lời** ở taskbar (lên là sớm hơn, xuống là trễ hơn).
- Bài nào cũng lệch như nhau (hay gặp khi dùng loa / tai nghe Bluetooth): chỉnh **Độ lệch thời gian
  chung** ở [Tab Lời bài hát](Tab-Lời-bài-hát).

### Taskbar không trong suốt, thanh tiến trình bị mờ

- Bật **Làm taskbar trong suốt** ở [Tab Taskbar](Tab-Taskbar).
- Vừa lên đời từ bản 1.1 trở về trước: khởi động lại máy (hoặc đăng xuất rồi vào lại) một lần.
- Đang chạy TranslucentTB thì MusicBar để TranslucentTB lo phần trong suốt.
- Không làm trong suốt được thì đặt **Lớp MusicBar so với icon taskbar** thành **Phủ mờ lên
  taskbar**: MusicBar phủ một lớp nhạt lên trên, icon vẫn rõ.

### Chữ khó đọc

- Thử nền **Theo Windows** hoặc **Tối** ở [Tab Taskbar](Tab-Taskbar).
- Bật **Viền chữ** và tăng **Độ đậm viền** ở [Tab Lời bài hát](Tab-Lời-bài-hát).
- Giảm **Độ đậm** của thanh tiến trình ở [Tab Thanh tiến trình](Tab-Thanh-tiến-trình).
- Taskbar trong suốt thì MusicBar tự đổi chữ tối / trắng theo hình nền phía sau.

### Windows báo "Windows protected your PC"

MusicBar chưa có chữ ký số (phải trả phí hằng năm), nên SmartScreen cản lần đầu. Bấm **More info**
→ **Run anyway**. Phần mềm diệt virus có thể để ý việc MusicBar nạp một module nhỏ vào Explorer:
đó là module làm taskbar Windows 11 trong suốt, mã nguồn có trên GitHub.

### Danh sách Wi-Fi trống

Từ Windows 11 24H2, Windows chỉ cho app xem danh sách Wi-Fi khi được dùng **vị trí**. Bật vị trí
(Cài đặt Windows → Quyền riêng tư và bảo mật → Vị trí), hoặc cứ bấm: MusicBar sẽ mở danh sách Wi-Fi
của Windows.

### Muốn tắt tạm MusicBar

Chuột phải lên trình phát hoặc biểu tượng ở khay → **Thoát MusicBar**. Taskbar, khay hệ thống và
nút mạng / âm lượng trở về đúng như Windows sắp xếp.

### Phiên âm tiếng Nhật còn để nguyên chữ Hán

Windows chỉ đọc được kanji khi máy có cài tiếng Nhật: Cài đặt Windows → Thời gian và ngôn ngữ →
Ngôn ngữ và vùng → Thêm ngôn ngữ → Tiếng Nhật. Kana thì luôn ra romaji.

### Báo lỗi thế nào

1. Mở [Tab Giới thiệu](Tab-Giới-thiệu) → **Thư mục dữ liệu** → **Mở thư mục**.
2. Lấy file `musicbar.log`.
3. Mở [issue mới trên GitHub](https://github.com/lvt1693/music-bar/issues/new): kể bạn làm gì thì
   bị lỗi, dùng Windows mấy, taskbar nằm đâu, mấy màn hình, rồi đính kèm file log.
