# SanF – Thiết kế lại trang sản phẩm (mẫu: Sàn vinyl cuộn 2mm 0801)

Bản thiết kế HTML để Dev dựng lại trên theme Flatsome / WooCommerce của sanf.com.vn.
Trang gốc đang chạy: https://sanf.com.vn/san-pham/san-vinyl-cuon-2mm-0801/

Áp dụng làm khuôn chung cho **mọi trang sản phẩm**, không chỉ riêng mã 0801.

## Cách xem

Mở trực tiếp bằng trình duyệt, không cần cài gì:

| File | Trạng thái |
|---|---|
| `index.html` | Sản phẩm giá thường |
| `giam-gia.html` | Sản phẩm đang giảm giá |
| `a/` | Ảnh, font, icon dùng chung cho 2 file |

Header, footer và phần lớn khung trang được chụp lại từ web live. Chỉ cần dựng **các phần ghi ở mục "Cần làm" bên dưới**. Phần còn lại giữ như web hiện tại.

Kiểm tra trên máy tính (1920 / 1440 / 1366 / 1024px) và điện thoại (390 / 360px).

## Cần làm

### 1. Dải ảnh con dưới ảnh chính
- 4 ảnh/hàng (điện thoại: vẫn 4 ảnh, khoảng cách 6px). Ô ảnh tỷ lệ 4:3, ảnh đang chọn viền xanh `#03a77e`.
- Bấm ảnh con → đổi ảnh chính. Nút tròn trái/phải 32px (điện thoại 26px) nằm đè lên mép dải ảnh.
- Rê chuột vào nút: viền xanh `#03a77e` 2px, mũi tên chuyển xanh.
- Ảnh con lấy từ **thư viện ảnh sản phẩm** trong WooCommerce (Product gallery). 3 ảnh trong bản mẫu là ảnh minh họa.
- CSS tham khảo: `<style id="sf-thumbs-css">`.

### 2. 4 badge chính sách dưới ảnh
- Máy tính: 2 cột như web live.
- Điện thoại (≤549px): **1 cột, mỗi badge nằm 1 dòng**, chữ 13,5px, icon 24px.
- CSS tham khảo: `<style id="sf-badge-mobile">`.

### 3. Dòng giá + chip "Còn hàng"
- Chip "Còn hàng" (viền xanh, chấm xanh) đứng cùng hàng với giá.
- Lấy theo trạng thái tồn kho WooCommerce. Hết hàng thì ẩn chip hoặc đổi sang "Hết hàng".

### 4. Trạng thái giảm giá (xem `giam-gia.html`)
Chỉ hiện khi sản phẩm có **giá khuyến mãi** (sale price) trong WooCommerce:
- Cạnh giá bán: nhãn đỏ `-17%` = làm tròn `(giá gốc − giá bán) / giá gốc`.
- Dưới giá: ô nền xanh nhạt `#f1faf7`, viền `#cdeee3`, gồm:
  - `Giá gốc` + giá gốc gạch ngang (chữ và gạch xám `#8a8f98`)
  - nhãn xanh SanF đặc `#03a77e` chữ trắng `Tiết kiệm 50.000đ/m²` = giá gốc − giá bán, có đơn vị tính của sản phẩm.
- Chỉ giá bán và nhãn -17% màu đỏ. Phần tiết kiệm dùng xanh để mang nghĩa "được lợi", tránh cả cụm đỏ trông như cảnh báo.
- Điện thoại: chip "Còn hàng" vẫn cùng hàng giá. Dưới 375px giá thu từ 24px xuống 21px để vừa 1 hàng.
- **Số 290.000 / -17% / 50.000 trong bản mẫu là số giả để minh họa**, phải lấy từ dữ liệu sản phẩm thật.
- CSS tham khảo: `<style id="sf-sale-impact">`, `<style id="sf-sale-box">`, `<style id="sf-sale-green">` trong `giam-gia.html`.

### 5. Khối mua hàng (cột phải, dưới bảng thông số)
Thứ tự từ trên xuống:
1. **Nút Zalo** (nền xanh SanF `#03a77e`, logo Zalo, 2 dòng chữ). Cao ~56px máy tính, ~48px điện thoại. Link `https://zalo.me/0971545307`.
2. **Hàng nút:** ô số lượng `- 1 +` | **Thêm vào giỏ hàng** (nền navy `#1f325a`, icon giỏ) | **Yêu cầu xem mẫu** (viền xanh, icon nhà).
   Điện thoại: số lượng + Thêm vào giỏ cùng hàng, Yêu cầu xem mẫu xuống hàng dưới, rộng hết.
- Khoảng cách giữa nút Zalo và hàng nút: 12px.
- **Không** còn khung "để lại số điện thoại" như web live cũ.
- CSS tham khảo: khối `#sf-cta`, `<style id="sf-zalo-compact">`.

### 6. Popup "Yêu cầu xem mẫu"
- Bấm nút Yêu cầu xem mẫu → mở **đúng popup đang chạy trên web** (Popup Maker `pum-23127`, form Contact Form 7 `23117`, ví dụ trang /san-pham/san-nhua-hem-khoa-sf-1856/). Dev **gắn nút mới vào popup cũ**, không dựng popup mới, giữ nguyên nơi nhận form.
- Popup trong bản mẫu (`#sf-modal`) chỉ mô phỏng lại popup live để khách duyệt: thanh tiêu đề đen "Yêu cầu xem mẫu [tên sản phẩm]", bên trái ảnh + tên + giá + số lượng, bên phải form Anh/Chị, họ tên, số điện thoại, email, địa chỉ, ghi chú, Tổng và nút **Yêu cầu tư vấn**.
- Trên thanh dính điện thoại, nút gọi lại cũng mở popup này.

### 7. Section "Thông tin liên hệ" (dùng chung mọi trang sản phẩm)
- 2 thẻ địa chỉ Hà Nội / TP.HCM, mỗi thẻ có link "Xem bản đồ".
- Bên trái: `Hotline:` / `Email:` / `Giờ làm việc:` (nhãn chữ thường, giá trị đậm navy). Bên phải: nút **GỌI** và **CHAT ZALO**.
- Nên làm thành **UX Block** của Flatsome để sửa 1 chỗ, áp cho mọi trang.

### 8. FAQ
- Dạng accordion, mỗi lúc chỉ mở 1 câu: máy tính rê chuột vào câu nào thì câu đó bung ra, bấm vào cũng mở/đóng được (điện thoại dùng bấm).
- Nội dung câu hỏi trong bản mẫu là **tạm**, chờ đội content duyệt. Dev chỉ dựng khung.

### 9. Sửa nhỏ
- Nút **Gửi nhận xét** ở form đánh giá: cao 40px, đáy thẳng hàng ô Email (web live đang lệch). CSS: `<style id="sf-review-btn">`.
- Máy tính: khung giá/khối mua bên phải bắt đầu ngang hàng với tab bên trái. CSS: `<style id="sf-side-align">`.

## Không làm
- `#sf-sticky` (thanh dính đáy trên điện thoại): còn sót trong code nhưng **đã bỏ**, đang ẩn. Không dựng.
- Công cụ tính vật tư: **chưa được duyệt**, không có trong 2 file này.

## Còn chờ SanF
- 3–4 ảnh thật của từng mã cho dải ảnh con.
- Thời gian gọi lại sau khi khách gửi yêu cầu xem mẫu, và link trang chính sách đổi trả/bảo hành.

## Thương hiệu
- Font: Nunito
- Xanh SanF `#03a77e` (hover `#028e6b`, chữ đậm `#027a5c`), navy `#1f325a`, đỏ giá `#e02b27`
- Chữ thân 15px / dòng 24px, màu `#333`. Chữ nút 14px, đậm 700.
