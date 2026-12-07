# An Nhiên Audio · Mobile Web App PWA (Gói triển khai Vercel)

Ứng dụng điều khiển máy phát nhạc **Raspberry Pi Audiophile OS (`rtpi` / `Pi4DAT`)** trên điện thoại & máy tính bảng với 2 phong cách giao diện chuyển đổi 1 chạm:
- **✦ Roon / Apple Music**: Tối giản sang trọng, Sáng/Tối, nền ambient theo bìa album, Signal Path audiophile.
- **◉ Hi-Fi Cổ Điển · VU Meter**: Tông đen-đồng vàng champagne kèm **đồng hồ kim Analog VU đôi (Trái/Phải 60fps)**.

### Tính năng nổi bật
- **An Nhiên Connect (Wi-Fi/LAN, không cần Bluetooth)**: chuyển phát trực tiếp giữa **Pi4DAT DAC USB**, **Google Cast** (Google Home/Nest, Pioneer HM86, Android/LG TV), **Smart TV / Loa DLNA** và **Web Receiver (`/receiver`)** cho PC/Mac/iPad.
- **Thư viện, Hàng đợi & Danh sách đã lưu**: mở xem & chọn phát từng bài, lọc nhanh không dấu tiếng Việt, phát kế tiếp, sắp xếp thứ tự, lưu hàng đợi thành playlist và đổi tên playlist.
- **Điều khiển cảm ứng & Audiophile**: vuốt ngang chuyển bài, vuốt xuống thu gọn, tua nhanh `±10s`, **Khóa âm lượng 100% Bit-Perfect**, cài đặt **DAC USB**, **NAS** và **Cài đặt phần cứng & Giảm nhiễu (Wi-Fi · BT · 3.5mm · LED)** ngay trong app.

---

## 1. Cách đưa lên Vercel (30 giây)

### Cách A: Qua GitHub (khuyên dùng)
1. Đẩy thư mục `an-nhien-remote-vercel` lên 1 repo GitHub của bạn.
2. Vào [vercel.com/new](https://vercel.com/new) -> chọn **Import** repo đó.
3. Để mặc định **Framework Preset: Other** (không cần Build Command, Output Directory là `.`) -> bấm **Deploy**.

### Cách B: Deploy thẳng từ máy tính bằng Vercel CLI
Mở PowerShell trong thư mục `an-nhien-remote-vercel` và chạy:
```powershell
npx vercel --prod
```

---

## 2. Kết nối trang Vercel (`https://`) tới Raspberry Pi

> **Lưu ý kỹ thuật quan trọng của trình duyệt di động:**
> Trang trên Vercel chạy qua **HTTPS (`https://...vercel.app`)**. Trình duyệt trên iPhone/Android (Safari/Chrome) **chặn Mixed Content** nếu trang HTTPS gọi trực tiếp tới địa chỉ IP nội bộ `http://192.168.x.x`.

Bạn có **2 cách dùng mượt 100%**:

### Cách 1 (Khuyên dùng — Điều khiển trực tiếp trong Vercel PWA cả ở nhà lẫn 4G/5G): Bật HTTPS cho Pi
Pi đã được cấu hình sẵn **CORS** cho mọi tên miền `*.vercel.app` và `*.ts.net`. Bạn chỉ cần cấp 1 đường dẫn HTTPS miễn phí cho Pi bằng **1 trong 2 cách**:

1. **Dùng Tailscale HTTPS** *(đã cài sẵn `tailscale` trên Pi4DAT)*:
   ```bash
   ssh pi4dat
   sudo tailscale up
   sudo tailscale serve --bg 80
   ```
   -> Lấy link `https://pi4dat.<tailnet-cua-ban>.ts.net` dán vào mục **Kết nối Pi** trong app Vercel!

2. **Hoặc dùng Cloudflare Tunnel (`cloudflared`, miễn phí)**:
   ```bash
   ssh pi4dat
   curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64 -o /tmp/cloudflared
   sudo install -m 755 /tmp/cloudflared /usr/local/bin/cloudflared
   cloudflared tunnel --url http://127.0.0.1:80
   ```
   -> Lấy link `https://xxx.trycloudflare.com` (hoặc gắn tên miền riêng lâu dài miễn phí trên Cloudflare Zero Trust) dán vào mục **Kết nối Pi** trong app Vercel!

*(Nếu dùng tên miền riêng khác ngoài `*.vercel.app`, thêm 1 dòng tên miền vào `/etc/rtpi/cors.conf` trên Pi rồi `sudo systemctl restart giao-dien-thu-muc`.)*

### Cách 2 (Mạng LAN không cần HTTPS):
- Trong màn hình **Kết nối Pi** trên Vercel, nhập `http://192.168.1.27` -> bấm **"Mở thẳng PWA LAN trên Pi"** để mở `http://192.168.1.27/app` và cài ra màn hình chính điện thoại!
- Ngoài ra app Vercel còn có **Chế độ Xem thử (Demo)** để bạn test/giới thiệu giao diện Roon & Hi-Fi VU mọi lúc mọi nơi mà không cần kết nối Pi.
