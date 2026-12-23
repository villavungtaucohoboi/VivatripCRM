# Website Lan Hoàng Gia

Trang tĩnh, không cần cài đặt. Đưa cả thư mục `lan-hoang-gia` lên hosting (GitHub Pages, Netlify, Vercel...) là chạy.

- **Số điện thoại, Zalo, Facebook, địa chỉ:** mở `index.html`, tìm `LIEN_HE`, điền vào giữa hai dấu nháy. Điền Zalo xong, nút ở phiếu thiết kế sẽ sao chép phiếu và mở khung chat Zalo.
- **Tác phẩm:** tìm `TAC_PHAM` trong `index.html` để sửa tên, lời, ảnh. `tach` là ảnh đã tách nền (kèm bản nhỏ đuôi `-s`), `anh` là ảnh trong không gian thật.
- **Chuyện hoa lan và cách giữ hoa:** hai khối `<template>` gần cuối `index.html`.
- **Thay ảnh:** ghi đè file cùng tên trong `images/`.
- **Đếm ngày tới Tết:** đang đặt mốc 6/2/2027, tìm `new Date(2027, 1, 6)` để đổi cho năm sau.
- **Đổi sang tên miền riêng:** sửa hai địa chỉ ở thẻ `og:url` và `og:image` đầu `index.html`, để ảnh xem trước trên Zalo, Facebook vẫn hiện.

## Nguồn ảnh

| Ảnh | Nguồn |
| --- | --- |
| `tac-*`, `nha-man-duong*`, `nha-tu-van`, `nha-luong-nghi`, `nha-ngu-phuc*`, `nghe-*`, `chat-*`, `cham-hong`, `cham-phan` | Ảnh của Lan Hoàng Gia |
| `dau*` | [Pexels, Cedé Joey](https://www.pexels.com/photo/black-background-with-orchids-16411547/) |
| `sac-*`, `cham-trang`, `cham-vang`, `cham-tim`, `cham-do` | [Pexels, Jan Kopřiva](https://www.pexels.com/photo/a-close-up-shot-of-white-orchids-in-bloom-11577348/), ba sắc vàng, tím, đỏ hồng được đổi màu từ ảnh gốc |
| `chuyen-6` | [Pexels](https://www.pexels.com/photo/close-up-photo-of-white-flowers-6135016/) |
| `nha-a-dong`, `nha-dong-duong`, `nha-tan-co-dien`, `nha-hien-dai`, `rung`, `chuyen-1` đến `chuyen-5` | Ảnh AI, chỉ để minh họa |

Ảnh Pexels được dùng miễn phí cho mục đích thương mại. Khi có ảnh thật của khách và nghệ nhân, nên thay dần các ảnh AI.
