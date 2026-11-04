# Cài đặt và cập nhật

## Cần gì

- Windows 11, hoặc Windows 10 bản 2004 trở lên, 64-bit.
- Không cần cài .NET hay gì thêm: MusicBar đã gói sẵn.

## Tải bản nào

Vào trang [Releases](https://github.com/lvt1693/music-bar/releases/latest), kéo xuống mục **Assets**,
tải **một trong hai** (cùng một app):

| File | Dành cho ai |
| --- | --- |
| `MusicBar-x.y.z-Setup.exe` | Đa số mọi người. Cài như app bình thường, có mục trong Start, gỡ được trong Cài đặt Windows, **tự cập nhật** được. |
| `MusicBar-x.y.z-portable.zip` | Người không muốn cài: giải nén ra đâu cũng được, chạy `MusicBar.exe`. Bản này không tự cài bản mới, chỉ báo để bạn tải tay. |

## Cài

1. Mở file `Setup.exe` vừa tải.
2. Windows hiện màn hình xanh **"Windows protected your PC"**: bấm **More info** rồi **Run anyway**.
   MusicBar chưa có chữ ký số (tốn tiền), nên Windows hỏi lần đầu. Không có virus đâu.
3. Bấm Next tới hết. Không cần quyền admin: MusicBar cài riêng cho tài khoản của bạn, vào
   `%LOCALAPPDATA%\Programs\MusicBar`.
4. Lần đầu chạy, cửa sổ Cài đặt tự mở. Đổi ô ngôn ngữ (trên cùng bên trái) sang **Tiếng Việt**
   nếu muốn.

![Cửa sổ Cài đặt](images/cai-dat-cua-so.png)

> **Muốn MusicBar chạy mỗi khi mở máy?** Bật **Khởi động cùng Windows** ở tab [Chung](Tab-Chung).

Mở một bài trên Spotify, YouTube (trình duyệt nào cũng được), Apple Music, Media Player…, thanh
taskbar sẽ sáng lên. Không có nhạc thì MusicBar tự lặn, taskbar trở về như cũ.

## Cập nhật

Từ bản **1.4**, MusicBar tự hỏi GitHub mỗi khi mở (và mỗi ngày một lần khi đang chạy). Có bản mới
thì một thẻ nhỏ hiện ở góc phải màn hình, ngay trên khay:

![Thẻ báo có bản mới](images/the-cap-nhat.png)

| Nút | Làm gì |
| --- | --- |
| **Cập nhật ngay** (bản cài) | Tải bản mới, kiểm tra file có đúng là file trên GitHub không (mã SHA-256), cài êm rồi tự mở lại. Không phải bấm gì thêm. |
| **Tải về** (bản portable) | Mở trang tải. Bạn tải zip mới và giải nén đè lên. |
| **Để lần sau** | Lần mở sau hỏi lại. |
| **Bỏ qua phiên bản này** (tick rồi bấm Để lần sau) | Không nhắc bản này nữa, tới bản sau nữa mới nhắc. |

Muốn kiểm tra ngay, hoặc tắt hẳn việc tự kiểm tra: tab [Giới thiệu](Tab-Giới-thiệu) → mục **Cập nhật**.

> **Đang dùng bản 1.3 trở về trước?** Bản cũ chưa biết tự kiểm tra, nên tải tay bản mới nhất một
> lần (cài đè lên là được, cài đặt của bạn vẫn giữ nguyên). Từ đó về sau nó tự báo.

## Thoát và gỡ

- **Thoát:** chuột phải lên trình phát trên taskbar (hoặc biểu tượng MusicBar ở khay) → **Thoát MusicBar**.
  Taskbar trở về đúng như cũ.
- **Gỡ:** Cài đặt Windows → Ứng dụng → MusicBar → Gỡ cài đặt. Bản portable thì xóa thư mục là xong.
- Cài đặt, lời bài hát đã tải và nhật ký nằm ở `%LOCALAPPDATA%\MusicBar`. Gỡ app không xóa thư mục
  này; muốn sạch hẳn thì xóa tay.

## Dòng lệnh (cho ai thích)

```
MusicBar.exe --demo       # chạy bài mẫu có sẵn lời, không cần trình phát nào
MusicBar.exe --settings   # mở cửa sổ Cài đặt (cả khi app đang chạy)
MusicBar.exe --recap      # hiện ngay banner tổng kết năm
MusicBar.exe --exit       # thoát, trả taskbar về như cũ
```
