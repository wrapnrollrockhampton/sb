# Tax Invoice: web app xuất hoá đơn dịch vụ (PDF / Email)

Cấu trúc giống Lantern Mart: **một file `index.html`** (PWA, chạy trên GitHub Pages) và **một file `Code.gs`** (Apps Script gắn với Google Sheet). Không có server và không tốn phí hosting. Email được gửi từ **Gmail cá nhân** của người deploy Apps Script.

Phiên bản: **1.0.2**

## Các file

| File | Nội dung |
|---|---|
| `index.html` | Toàn bộ giao diện (HTML + CSS + JS trong cùng một file) |
| `Code.gs` | Toàn bộ backend: dán vào Apps Script rồi deploy dạng Web App |
| `vendor/html2pdf-0.14.0.bundle.min.js` | Thư viện tạo PDF trong trình duyệt, chỉ tải khi bấm PDF hoặc Email |
| `sw.js`, `manifest.json`, `version.json` | PWA: cài lên màn hình điện thoại, tự cập nhật (giống Lantern Mart) |
| `logo-192.png`, `logo-512.png` | Icon app (logo trên hoá đơn upload trong Admin) |

## Cài đặt (khoảng 10 phút)

### 1. Backend: Google Sheet + Apps Script
1. Đăng nhập **Gmail cá nhân dùng để gửi hoá đơn**, tạo một Google Sheet mới (ví dụ "Tax Invoice DB").
2. Vào **Extensions → Apps Script**, xoá code mẫu, dán **toàn bộ** `Code.gs`, rồi bấm Save.
3. Chọn hàm **`authorize`** ở thanh trên, bấm **Run**, rồi cho phép quyền (Sheets + Gmail). Bước này tạo sẵn các sheet và dữ liệu mẫu.
   *Nếu Google báo "unverified app": bấm Advanced → Go to … (unsafe). Đây là script của chính bạn.*
4. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone** (chọn khác thì trình duyệt sẽ bị chặn CORS)
5. Copy URL `/exec`.

### 2. Frontend: GitHub Pages
1. Tạo repo mới (ví dụ `tax-invoice`) rồi upload tất cả file trong thư mục này, giữ nguyên thư mục `vendor/`.
2. Mở `index.html`, tìm `DEFAULT_API_URL = ''` rồi dán URL `/exec` vào giữa hai dấu nháy. Như vậy mọi máy sẽ tự kết nối mà không cần nhập.
   *(Hoặc để trống và nhập ở màn hình đăng nhập → ⚙ Server URL.)*
3. Settings → Pages → Deploy from branch `main` / root.

### 3. Lần đăng nhập đầu
- Username **`admin`**, PIN **`1234`**. App sẽ bắt đổi PIN ngay.
- Vào **Admin** để nhập toàn bộ thông tin thật:
  - **Business**: tên pháp lý, tên thương mại, ABN, logo, email nhận reply, tiêu đề hoá đơn, định dạng số hoá đơn, GST
  - **Branches**: từng cơ sở (địa chỉ, điện thoại)
  - **Providers & fund numbers**: từng therapist, và bảng mã health fund. Cột *All branches* dùng chung; cột của từng branch dùng khi mã khác nhau theo cơ sở
  - **Health funds**: thêm, bớt, đổi tên, sắp xếp thứ tự in, ẩn/hiện
  - **Services**: danh mục và dịch vụ (thời lượng, đơn vị, giá, có GST hay không, item code)
  - **Email templates**: tiêu đề và nội dung, có biến `{client_first_name}`, `{invoice_number}`, …
  - **Users**: thêm nhân viên (staff chỉ tạo, in, gửi hoá đơn và quản lý khách hàng)

Dữ liệu mẫu (clinic, giá 45/65/85, danh sách quỹ) chỉ để thử. Sửa hoặc xoá trong Admin.

## Cách dùng
1. **New invoice**: chọn branch, provider, ngày; tìm khách cũ hoặc gõ tên khách mới; bấm dịch vụ để thêm dòng (có thể sửa giá, số lượng, GST từng dòng).
2. **Review invoice**: xem hoá đơn y như bản in.
3. Bấm **Print**, **PDF** hoặc **Email**. Lần bấm đầu tiên sẽ **lưu và cấp số hoá đơn**.
4. **Email**: màn hình soạn thư kiểu Gmail. Ô To nhận nhiều email (Enter hoặc dấu phẩy sau mỗi địa chỉ), có Cc/Bcc, tiêu đề và nội dung điền sẵn từ template, file PDF đính kèm sẵn.
5. **History**: tìm lại, in lại, gửi lại, Duplicate, Void (chỉ admin).

## Quy tắc tính GST
- Mặc định **giá đã gồm GST**: GST = tổng × 10/110, làm tròn từng dòng đến cent. Ví dụ $45 có GST $4.09.
- Có thể đổi sang "giá chưa gồm GST" (GST cộng thêm) trong Admin → Business.
- Dịch vụ không chịu GST: bỏ chọn "GST applies" ở dịch vụ, hoặc bỏ tick GST trên từng dòng.

## Số hoá đơn
Định dạng mặc định `{YYYY}{MM}{DD}{DSEQ:2}`, tức ngày + số thứ tự trong ngày (ví dụ `2026120701`), giống kiểu số trên mẫu.
Có thể đổi thành `INV-{SEQ:5}` (số chạy liên tục), v.v. Số được cấp trên server có khoá (lock) nên không bị trùng.

## Lưu ý kỹ thuật
- Mỗi hoá đơn lưu **snapshot** thông tin doanh nghiệp, branch, provider và mã quỹ tại thời điểm xuất. Sau này có đổi mã trong Admin thì hoá đơn cũ in lại vẫn đúng như lúc phát hành.
- Các ô trong Sheet được lưu dạng **text**, nên ABN, số điện thoại có số 0 đầu và mã quỹ dạng số không bị Google Sheets đổi định dạng.
- Sheet được truy cập theo **tên cột** (code tự tạo cột còn thiếu). Đừng đổi tên dòng tiêu đề.
- PDF được tạo trong trình duyệt nên giống hệt bản xem trước, và file đính kèm email là cùng một file. Nếu thư viện PDF không tải được, server sẽ tự dùng bộ chuyển HTML→PDF của Google.
- Gmail cá nhân gửi tối đa khoảng **100 người nhận/ngày** qua Apps Script. Số lượt còn lại hiển thị trong màn hình Email.
- Cập nhật backend: Deploy → **Manage deployments** → sửa deployment cũ. **Không** tạo deployment mới vì URL sẽ đổi.
- Cập nhật frontend: tăng phiên bản ở **cả 3 chỗ**: `version.json`, `CACHE_NAME` trong `sw.js`, `APP_VER` trong `index.html`.
- Đăng nhập bằng PIN (hash SHA-256 có salt), khoá 10 phút sau 5 lần sai, phiên đăng nhập 30 ngày.
