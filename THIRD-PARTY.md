# Kiểm kê thành phần bên thứ ba

Kho này rất gọn về mặt bên thứ ba: **đúng hai mục**, cả hai đều là giấy phép
cho phép dùng lại, cả hai đều dùng **nguyên bản, không sửa một ký tự**, và cả
hai đều kèm toàn văn giấy phép ngay trong kho.

Tệp nhạc ở bàn nhân vật Minh không nằm trong số ấy. **Lời** bài hát là tác
phẩm của chính tác giả; **phần nhạc và bản thu** dựng bằng công cụ sinh nhạc —
tức một **phương tiện thực hiện**, không phải thành phần của bên thứ ba. Khi
đăng ký quyền tác giả, tác giả **chỉ khai phần lời** (tác phẩm viết), không
khai phần nhạc. Chi tiết ở
`ho-so-quyen-tac-gia/04-cong-cu-ho-tro.md` mục A.3b của kho
`thuyhuongctu/Je-mappelle-Huong`.

Đo trên tệp `index.html`, ngày 26/09/2026:

| | |
| --- | --- |
| `<script src>` / `<link href>` trỏ ra **ngoài kho** | **0** |
| Lời gọi mạng lúc chạy (`fetch`, `XMLHttpRequest`, `WebSocket`) | **0** |
| Mã phân tích lượt truy cập, quảng cáo, cookie bên thứ ba | **0** |

Đo bằng Chromium: sau khi trang nạp xong, **không một yêu cầu nào ra khỏi
máy khách**. Tệp nhạc ở mục 3 khai `preload="none"` nên nó **không** được tải
lúc nạp trang — đã đo: 0 yêu cầu `.mp3`. Khách bấm nút phát thì trình duyệt
mới tải tệp ấy, và tải **từ chính kho này**, không từ máy chủ của ai khác.
Phim giới thiệu cũng vậy: `preload="none"`, đã đo 0 yêu cầu `.mp4` lúc nạp trang.

---

## 1. three.js r128

| | |
| --- | --- |
| Đường dẫn | `assets/vendor/three-r128.min.js` |
| Nguồn | <https://github.com/mrdoob/three.js> |
| Giấy phép | MIT — Copyright © 2010–2021 three.js authors |
| Toàn văn giấy phép | `assets/vendor/three-LICENSE.txt` |
| Đã sửa? | **Không.** Nguyên bản phát hành. |

Chép trong kho chứ không nạp từ CDN. Lý do là chủ ý, không phải tiện tay:
một thẻ `<script src="https://cdnjs…">` gửi địa chỉ IP của mọi khách ghé sang
máy chủ của bên thứ ba trước khi trang kịp vẽ khung hình đầu tiên. Trang này
không có máy chủ, không đặt cookie, không có gì để bên nào cần biết.

## 2. Hai bộ chữ

### Be Vietnam Pro

| | |
| --- | --- |
| Tác giả | Be Type (Việt Nam) — Copyright 2021 The Be Vietnam Pro Project Authors |
| Nguồn | <https://github.com/bettergui/BeVietnamPro>, lấy qua kho `google/fonts` (`ofl/bevietnampro`) |
| Trong kho | `assets/fonts/bevietnampro-{400,500,600,700}-vn.woff2` |
| Giấy phép | SIL Open Font Licence 1.1 — toàn văn ở `assets/fonts/OFL-BeVietnamPro.txt` |

### Baloo 2

| | |
| --- | --- |
| Tác giả | Ek Type (Ấn Độ) — Copyright 2019 The Baloo 2 Project Authors |
| Nguồn | <https://github.com/EkType/Baloo2>, lấy qua kho `google/fonts` (`ofl/baloo2`) |
| Trong kho | `assets/fonts/baloo2-vn.woff2` (phông biến thiên, trục `wght` 500–800) |
| Giấy phép | SIL Open Font Licence 1.1 — toàn văn ở `assets/fonts/OFL-Baloo2.txt` |

**Đã sửa? Có — chỉ cắt bớt bảng mã.** Cắt xuống dải Latin + Latin mở rộng +
tiếng Việt, giữ nguyên bảng `mark`/`mkmk` để dấu tiếng Việt vẫn chồng đúng chỗ.
Không đụng tới hình chữ. OFL cho phép sửa và phát hành lại; điều kiện duy nhất
là không dùng lại Tên Dành Riêng, và kho này không đổi tên bộ chữ.

Cả năm tệp cộng lại 200 KB. Cũng tự chứa vì đúng lý do nêu ở mục 1 — không gọi
`fonts.googleapis.com`.

---

## 3. Phần lấy từ BizOn, và những thứ **không** có trong kho này

Mục này ghi ra để hồ sơ sở hữu trí tuệ khỏi phải đi đo lại.

### 3a. Phần dùng từ BizOn AIBIS (đồng sở hữu) — thêm ở bản nâng cấp giao diện

Bảng **Mô phỏng phương thức thâm nhập** (`#aibis` trong `index.html`, biến
`AB` và hàm `abDiem`) dùng ba thứ của BizOn AIBIS, chép từ
`js/aibis/entry-mode-preview-data.js` và `entry-mode-preview.js`:

1. bảng số liệu **minh hoạ** cho thị trường Nhật Bản và sáu phương thức;
2. **công thức chấm điểm** phương thức theo năm trọng số ưu tiên;
3. nhãn **«Lumina Insights»** (Lumina là nhân vật của BizOn).

Dùng **với sự đồng ý của đồng tác giả** Phan Anh Tú; trang ghi rõ điều ấy ở
chân bảng. Ba thứ này **không** thuộc phạm vi «của một mình tác giả» trong
`LICENSE`, và phải **loại ra** khi khai tác phẩm một tác giả trong hồ sơ đăng ký
quyền tác giả (hoặc khai đồng tác giả cho riêng phần ấy). Nên lưu văn bản đồng
ý của đồng tác giả cùng hồ sơ.

### 3b. Những thứ **không** lấy từ BizOn

Kho `thuyhuongctu/BizOn` là tài sản **đồng sở
hữu** — `LICENSE` của nó ghi «Bản quyền © 2026 Đỗ Thùy Hương *và Phan Anh Tú*»
và liệt kê «Tạo hình các nhân vật: Lumina…, Đội Demo 5 thành viên» trong phạm
vi bảo hộ. Ngoài mục 3a, ba thứ đã cân nhắc rồi **cố ý không lấy**:

1. **Tranh sáu nhân vật đã cắt nền.** Năm nhân vật ở đây là Mai, Linh, Tùng,
   An, Minh — nhân vật của cảnh «Trang viên tri thức» trong kho
   `thuyhuongctu/Je-mappelle-Huong`, tác phẩm một tác giả.
2. **Tên năm nhân vật đội demo** (Minh Long, Thu Hà, Lan Chi, Bảo Ngọc, Gia
   Hân). Đã thay hẳn.
3. **Bảng số liệu bảy thị trường của BizOn Go Global.** Bảng thang phương thức
   thâm nhập ở đây là **kiến thức giáo trình phổ thông** — Uppsala, chi phí
   giao dịch, lý thuyết đại diện, khung CAGE, quan điểm dựa trên nguồn lực,
   born-global, mô hình OLI. Cách trình bày là của tác giả; bản thân các lý
   thuyết thì không ai độc quyền.

**Công cụ AI là phương tiện thực hiện, không phải tác giả.** Tác phẩm ban đầu
có một bản nháp do máy sinh; bản ấy **đã bỏ hẳn, dựng lại từ đầu**, và ba thứ
trong bản nháp bị loại bỏ chứ không phải sửa cho gọn: một lời gọi API của hãng
AI ngay trong trình duyệt khách, three.js nạp từ cdnjs, và tên của những người
có thật. Lịch sử đầy đủ ở kho gốc, `THIRD-PARTY.md` mục 4b.

Bản nâng cấp giao diện (tách `assets/js/office-builder.js`,
`assets/js/characters.js`, thêm bảng cài đặt và bảng mô phỏng) được tác giả
dựng với một công cụ thiết kế có hỗ trợ AI — cũng như tệp nhạc, đó là
**phương tiện thực hiện** theo chỉ đạo, lựa chọn và biên tập của tác giả.
Huy hiệu quảng bá mà công cụ ấy chèn vào bản xuất đã được **gỡ bỏ**; trang
không còn liên kết hay mã nào trỏ tới nhà cung cấp công cụ.

Logo «Le Bureau de Hương» (`assets/img/logo/`, biểu tượng trong `icons/` và
`favicon.ico`) dựng bằng mã vẽ SVG theo tên gọi, bảng màu và bố cục tác giả
chọn; mã vẽ do công cụ AI viết theo yêu cầu của tác giả. Logo không chứa quốc
kỳ hay biểu tượng nhà nước, và dùng bộ chữ Baloo 2 (OFL 1.1) ở mục 2.

**Phim giới thiệu 63 giây** (`assets/video/le-bureau-intro.mp4`, ảnh bìa
`le-bureau-intro-poster.webp`) do tác giả dựng với cùng công cụ thiết kế ở trên,
theo kịch bản lời dẫn của tác giả. Ảnh người dẫn là hình nhân vật Hương của tác
giả; giọng đọc tiếng Anh và nhạc nền («Returning to Shore», lời của tác giả)
do tác giả cung cấp. Phim khai `preload="none"` nên **không** được tải lúc nạp
trang; chỉ khi khách bấm «Watch the intro» trình duyệt mới tải tệp, và tải từ
chính kho này. Hai hình đứng của An và Tùng (`npc-an-dung.webp`,
`npc-tung-dung.webp`) được thay bằng bản tách nền mới cùng đợt.
Ngày 17/12/2026, ảnh của năm nhân vật và ảnh Hương AI được thay bằng bản tách
nền đã sửa viền ở trang jemappellehuong.com (`npc-*-v2.webp`, `npc-*-dung-v2.webp`,
`huong-ai-chao-v3.webp`), cùng nguồn và cùng tác giả; tệp cũ giữ nguyên trong kho.

**Không có ảnh, nhạc hay video của bên thứ ba.** Tệp nhạc ở bàn nhân vật Minh
và nhạc nền của phim có lời của tác giả, nhạc dựng bằng công cụ (xem đầu tệp này).

---

## Bản đồ Việt Nam in chìm (`assets/js/ban-do-chim.js`)

Đường bờ đất liền và đảo ven bờ giản lược từ Natural Earth 1:10m
(<https://www.naturalearthdata.com/>), phạm vi công cộng. Quần đảo Hoàng Sa và
quần đảo Trường Sa do tác giả đặt theo kinh vĩ độ.

---

## Ngoài kiểm kê: công cụ làm việc trong `.claude/skills/`

Thư mục `.claude/skills/` chứa 15 skill của K-Dense (MIT) cho trợ lý AI dùng
khi làm bài nghiên cứu. Chúng **không** thuộc văn phòng nghiên cứu nên không
tính vào hai mục kiểm kê ở trên: không được trang tải, bị loại khỏi trang
Pages và khỏi bản lưu Zenodo. Chi tiết ở `.claude/skills/README.md`.
