# Phân tích bố cục website Trường Quốc tế - ĐHQGHN

**Website tham chiếu:** [is.vnu.edu.vn](https://www.is.vnu.edu.vn/)  
**Phạm vi:** Trang chủ, quan sát ngày 06/10/2026. Nội dung tin, banner tuyển sinh, số liệu và popup có thể thay đổi theo thời điểm.

## 1. Mục tiêu và đặc điểm tổng thể

Trang chủ phục vụ đồng thời nhiều nhóm người dùng: thí sinh và phụ huynh, sinh viên, học viên sau đại học, giảng viên, đối tác và khách truy cập. Vì vậy bố cục không chỉ là trang giới thiệu trường mà là cổng thông tin gồm:

- Nhận diện trường và truy cập nhanh các hệ thống/dịch vụ.
- Điều hướng tới các nhóm thông tin lớn và menu nhiều cấp.
- Đưa banner, thông tin tuyển sinh và các nút đăng ký lên khu vực đầu trang.
- Cập nhật tin tức, thông báo, sự kiện và câu chuyện cộng đồng.
- Giới thiệu chương trình đào tạo, quy mô, đối tác quốc tế.
- Cung cấp địa chỉ, bản đồ, liên hệ và liên kết tổ chức ở cuối trang.

Trang dài theo chiều dọc, các khối nội dung thường có tiêu đề và liên kết xem thêm. Nội dung dạng danh sách/card được đặt trong các cột; ảnh banner, ảnh bài viết và logo đối tác tạo nhịp thị giác. Một số biểu mẫu tư vấn được hiển thị dưới dạng popup/modal hoặc lớp phủ độc lập với luồng nội dung chính.

## 2. Phân tích bố cục từ trên xuống

### 2.1. Dải tiện ích đầu trang

Nằm trên header chính, tập hợp các lối tắt và liên kết bên ngoài như VNU, E-GOV, E-Office, LMS, tài nguyên số, thư viện, việc làm/sinh viên, tra cứu văn bằng, lựa chọn ngôn ngữ và đăng ký tư vấn tuyển sinh. Dải này có mật độ liên kết cao, chữ nhỏ hơn menu chính.

**Bootstrap đề xuất:** `container-fluid` hoặc `container`, `d-flex`, `justify-content-between`, `align-items-center`, `gap-*`, `small`; nhóm liên kết dùng `nav`/`nav-link`. Nếu nhiều liên kết, cho phép cuộn ngang hoặc ẩn bớt ở màn hình nhỏ thay vì ép tràn.

### 2.2. Header thương hiệu và điều hướng chính

Header gồm logo/nhận diện Trường Quốc tế, các liên kết ngôn ngữ/tiện ích và thanh menu chính. Menu có nhiều nhóm chuyên môn và một số nhánh con; các liên kết nhìn thấy trên trang gồm nhóm về LAB/nghiên cứu, tổ chức đoàn thể, tuyển dụng, học giả quốc tế, thư viện, kiểm định chất lượng, tin tức và tuyển sinh. Nên gom các nhóm dài thành dropdown/mega-menu thay vì để tất cả thành một hàng ở mobile.

**Bootstrap đề xuất:** `navbar navbar-expand-xl`, `navbar-brand`, `navbar-toggler`, `collapse navbar-collapse`, `navbar-nav`, `nav-item`, `nav-link`, `dropdown`, `dropdown-menu`, `dropdown-item`. Dùng `data-bs-toggle="dropdown"` và bundle JS của Bootstrap cho dropdown; ở mobile, menu thu gọn thành offcanvas là lựa chọn phù hợp nếu cần nhiều mục.

### 2.3. Banner/hero tuyển sinh

Ngay dưới điều hướng là ảnh banner ngang lớn (ảnh tham chiếu có tỷ lệ gần 1920 x 630), nội dung truyền thông theo chiến dịch. Banner có thể đổi theo thời điểm và liên kết sang trang tuyển sinh. Nút/đường dẫn đăng ký tư vấn là CTA chính; cần bảo đảm chữ trên banner đọc được nếu ảnh có nội dung chữ.

**Bootstrap đề xuất:** `carousel slide` nếu có nhiều banner luân phiên; `carousel-inner`, `carousel-item`, `img.w-100`, `carousel-control-prev`, `carousel-control-next`, `carousel-indicators`. Với một banner tĩnh chỉ cần `.container-fluid px-0` và ảnh responsive. Dùng CSS riêng cho `aspect-ratio`, `object-fit: cover`, vị trí nội dung/CTA; không dùng `card` để bọc hero.

### 2.4. Tin tức nổi bật

Khối tin tức có tiêu đề chuyên mục, đường dẫn tới danh sách tin và bài nổi bật với ảnh, nhãn chuyên mục, ngày đăng, tiêu đề, đoạn giới thiệu hoặc liên kết đọc tiếp. Bố cục phù hợp cho một bài chính lớn kèm các tin phụ hoặc danh sách nhiều tin.

**Grid đề xuất:** `container > row g-4`; cột bài chính `col-12 col-lg-8`; cột danh sách bài phụ `col-12 col-lg-4`. Mỗi bài phụ có thể dùng `row g-2` để ghép ảnh thumbnail và phần chữ. Dùng `card h-100` cho các card đồng dạng; phần bài chính có thể dựng bằng `card border-0` hoặc layout riêng để tránh card lồng card.

### 2.5. Thông báo

Khối thông báo là các tin ngắn có tính thời hạn, chẳng hạn học bổng, chương trình trao đổi hoặc lịch tuyển sinh. Mỗi mục nên thể hiện tiêu đề, ngày, nhãn phân loại và link chi tiết; có thể dùng danh sách gạch phân cách thay vì card lớn để chứa được nhiều mục.

**Bootstrap đề xuất:** `row`; chia hai cột `col-12 col-lg-6` nếu trang thể hiện hai danh sách song song; danh sách `list-group list-group-flush` hoặc `<ul class="list-unstyled">`; nhãn dùng `badge text-bg-*` nếu cần. Nếu có các tab lọc, dùng `nav nav-tabs` cùng `tab-content`/`tab-pane` và thuộc tính `data-bs-toggle="tab"`.

### 2.6. Humans of VNU-IS / câu chuyện nhân vật

Khối nội dung nhận diện cộng đồng, tập trung vào ảnh nhân vật và một bài kể chuyện, kèm liên kết xem chuyên mục. Đây là nội dung biên tập, nên ưu tiên ảnh lớn và tiêu đề dễ đọc hơn một danh sách văn bản thuần.

**Bootstrap đề xuất:** `container > row align-items-center g-4`; ảnh `col-12 col-md-5`, nội dung `col-12 col-md-7`. Có thể dùng `ratio ratio-4x3` hoặc `ratio ratio-1x1` để giữ khung ảnh ổn định; CTA dùng `btn btn-outline-primary` hoặc link có mũi tên.

### 2.7. Sự kiện

Danh sách sự kiện trình bày ngày/tháng rõ ràng, tiếp theo là tên sự kiện và đường dẫn. Một vài sự kiện nổi bật có thể đặt cạnh nhau; trên màn hình nhỏ, các mục xếp thành một cột.

**Bootstrap đề xuất:** `row row-cols-1 row-cols-md-2 row-cols-xl-3 g-3`; mỗi mục `col` chứa `card h-100` hoặc `list-group-item`. Tách ngày/tháng thành một vùng riêng trong `row`; dùng `text-uppercase`, `fw-bold` cho ngày và tiêu đề.

### 2.8. Ảnh và video

Khối media có ảnh thumbnail dẫn tới album/bài viết hoặc video. Cần dùng ảnh có tỷ lệ đồng nhất, hỗ trợ mở trang chi tiết hoặc trình phát; tránh để thumbnail méo kích thước.

**Bootstrap đề xuất:** `row row-cols-2 row-cols-md-3 row-cols-lg-4 g-2`; từng ảnh dùng `ratio ratio-4x3` và `img.object-fit-cover`. Video nhúng dùng `ratio ratio-16x9`. Nếu muốn mở video ngay trên trang, `modal` của Bootstrap là component phù hợp.

### 2.9. Các chương trình đào tạo

Đây là khối nội dung lớn, liệt kê nhiều chương trình bậc cử nhân/kỹ sư, thạc sĩ và tiến sĩ. Trên trang có các nhóm chương trình với hình/biểu trưng, tên ngành và liên kết tới trang chi tiết. Nội dung dài nên có thể chia theo bậc học để dễ quét.

**Bootstrap đề xuất:** tiêu đề khối trong `row`; dùng `nav nav-pills` hoặc `nav-tabs` để chọn bậc học; danh sách card dùng `row row-cols-1 row-cols-md-2 row-cols-xl-3 g-3`. Mỗi item là `col > card h-100`, trong card có `card-img-top` hoặc biểu tượng, `card-body`, `card-title`, link. Nếu muốn danh sách dài thay vì card, dùng `accordion` cho nhóm bậc học, nhưng chỉ khi hành vi thu gọn thực sự hữu ích.

### 2.10. Cụm số liệu / điểm nhấn quy mô

Các số liệu được nêu gồm khoảng hơn 7.000 sinh viên, học viên; hơn 400 giảng viên/chuyên gia/nhà khoa học; 40 đối tác trong và ngoài nước; 30 quốc tịch; tỷ lệ việc làm 93% trong 12 tháng sau tốt nghiệp. Đây là các số liệu tại thời điểm truy cập, cần kiểm tra lại trước khi tái sử dụng.

**Bootstrap đề xuất:** `container-fluid` với màu nền riêng, bên trong `container > row row-cols-2 row-cols-lg-5 g-3`; mỗi số liệu là `col text-center`, số lớn dùng `display-6 fw-bold`, mô tả dùng `small`. Dùng nền section tùy chỉnh, không bắt buộc bọc từng số trong card.

### 2.11. Đối tác quốc tế

Dải logo/đường dẫn tới các trường đối tác trong và ngoài nước. Logo khác tỷ lệ nên cần vùng hiển thị có chiều cao thống nhất và `object-fit: contain`. Có thể trình bày dạng lưới hoặc carousel logo.

**Bootstrap đề xuất:** `row row-cols-2 row-cols-md-4 row-cols-lg-6 g-3`; mỗi logo ở `col` với `d-flex align-items-center justify-content-center`. Nếu chạy ngang, dùng `carousel` nhưng vẫn cần CSS riêng cho kích thước logo và khoảng cách.

### 2.12. Footer nhiều cột

Footer có thông tin trường và địa chỉ các cơ sở Xuân Thủy, Phan Tây Nhạc, Hòa Lạc; email `is@vnu.edu.vn`; bản đồ chỉ dẫn; nhóm liên kết thông tin (ĐHQGHN, phòng chức năng, khoa, trung tâm/viện); sơ đồ website, liên hệ, mạng xã hội và bản quyền. Đây là vùng thông tin dày, nên chia nhóm có tiêu đề rõ ràng.

**Bootstrap đề xuất:** `footer.bg-dark.text-white`; `container > row g-4`; địa chỉ `col-12 col-lg-4`; bản đồ `col-12 col-lg-4`; liên kết/thông tin `col-12 col-md-6 col-lg-4`. Mạng xã hội dùng `d-flex gap-3`; dòng bản quyền nằm cuối với `border-top pt-3 mt-4`. Bản đồ nhúng có thể giữ tỷ lệ bằng `ratio ratio-4x3`.

### 2.13. Popup, form tư vấn và lớp phủ

Trang có thể chèn các popup tuyển sinh/tư vấn tùy chiến dịch. Nội dung biểu mẫu được quan sát có trường họ tên, điện thoại, email, ngành học/chương trình quan tâm, trình độ tiếng Anh; một số form tuyển sinh có thêm trường THPT, phương thức xét tuyển và điểm. Đây là lớp tương tác nổi trên trang, không phải section nằm giữa luồng nội dung. Không nên bật nhiều popup đồng thời.

**Bootstrap đề xuất:** `modal fade`, `modal-dialog modal-dialog-centered modal-lg`, `modal-content`, `modal-header`, `modal-body`, `modal-footer`. Form dùng `row g-3`; mỗi trường đặt trong `col-12 col-md-6`, label `.form-label`, input `.form-control`, select `.form-select`, nút `.btn btn-primary w-100`. Dùng `required`, `type="email"`, `type="tel"` và thông báo validation. Nên chỉ kích hoạt một modal theo thời điểm hoặc theo thao tác người dùng.

## 3. Cây DOM đề xuất: cha xuống con

```text
body
├── header.site-header
│   ├── .utility-bar
│   │   └── .container
│   │       └── nav.utility-links
│   │           ├── a: VNU / E-GOV / E-Office / LMS
│   │           ├── a: Thư viện / Việc làm / Sinh viên / Tra cứu
│   │           ├── a: Ngôn ngữ
│   │           └── a.btn: Đăng ký tư vấn tuyển sinh
│   └── .main-header
│       └── .container
│           └── nav.navbar.navbar-expand-xl
│               ├── a.navbar-brand: Logo + tên trường
│               ├── button.navbar-toggler
│               └── #mainNav.collapse.navbar-collapse
│                   ├── ul.navbar-nav
│                   │   ├── li.nav-item / a.nav-link
│                   │   ├── li.nav-item.dropdown
│                   │   │   ├── a.nav-link.dropdown-toggle
│                   │   │   └── ul.dropdown-menu > li > a.dropdown-item
│                   │   └── ... các nhóm menu khác
│                   └── .header-actions: tìm kiếm / CTA
├── main
│   ├── section#hero
│   │   └── .carousel (hoặc banner tĩnh)
│   │       └── .carousel-inner > .carousel-item
│   │           ├── img
│   │           └── .hero-caption: tiêu đề / mô tả / CTA
│   ├── section#news
│   │   └── .container > .row
│   │       ├── .col-lg-8: bài nổi bật
│   │       └── .col-lg-4: danh sách tin phụ
│   ├── section#notices
│   │   └── .container > .row
│   │       ├── .section-heading
│   │       └── .col / danh sách thông báo
│   ├── section#humans-of-vnuis
│   │   └── .container > .row
│   │       ├── .col-md-5 > img
│   │       └── .col-md-7 > tiêu đề / nội dung / link
│   ├── section#events
│   │   └── .container > .row.row-cols-*
│   │       └── .col > article.event-item/card
│   ├── section#gallery
│   │   └── .container > .row.row-cols-*
│   │       └── .col > a > .ratio > img
│   ├── section#programs
│   │   └── .container
│   │       ├── .section-heading
│   │       ├── ul.nav.nav-tabs hoặc nav.nav-pills
│   │       └── .tab-content > .tab-pane > .row
│   │           └── .col > article.card.program-card
│   ├── section#statistics
│   │   └── .container > .row
│   │       └── .col > .statistic: số + nhãn
│   └── section#partners
│       └── .container > .row.row-cols-*
│           └── .col > a.partner-logo > img
├── footer.site-footer
│   └── .container
│       ├── .row
│       │   ├── .col: địa chỉ / email
│       │   ├── .col: bản đồ
│       │   └── .col: liên kết thông tin / sơ đồ website
│       ├── .social-links
│       └── .copyright
└── .modal#consultationModal (đặt cuối body)
    └── .modal-dialog
        └── .modal-content
            ├── .modal-header: tiêu đề + nút đóng
            └── form.modal-body
                ├── .row.g-3 > .col > label + input/select
                └── .modal-footer > button[type=submit]
```

## 4. Sơ đồ ASCII Bootstrap 5

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ HEADER                                                                       │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ .utility-bar | VNU  E-GOV  E-OFFICE  LMS  THƯ VIỆN  EN  TƯ VẤN           │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ .navbar: [LOGO + TÊN] [Giới thiệu] [Đào tạo v] [Nghiên cứu v] [Tin tức]  │ │
│ │                    [Hợp tác v] [Sinh viên v] [☰ khi màn hình nhỏ]        │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────┤
│ HERO / .carousel                                                             │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │                 ẢNH BANNER TUYỂN SINH TỶ LỆ RỘNG                         │ │
│ │                 Tiêu đề chiến dịch + [ĐĂNG KÝ TƯ VẤN]                     │ │
│ │                         ● ○ ○                                            │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────┤
│ MAIN: .container                                                             │
│ ┌────────────────────────────────────────┬─────────────────────────────────┐ │
│ │ TIN TỨC NỔI BẬT .col-lg-8             │ THÔNG BÁO .col-lg-4             │ │
│ │ [Ảnh lớn] Tiêu đề / tóm tắt / đọc tiếp │ • Học bổng                      │ │
│ │ Tin phụ: ảnh nhỏ + tiêu đề + ngày       │ • Trao đổi sinh viên            │ │
│ │ [Xem tất cả]                            │ • Tuyển sinh                    │ │
│ └────────────────────────────────────────┴─────────────────────────────────┘ │
│ ┌────────────────────────────┬─────────────────────────────────────────────┐ │
│ │ HUMANS OF VNU-IS           │ SỰ KIỆN                                     │ │
│ │ [Ảnh nhân vật]             │ [05/10] Tên sự kiện        [28/09] Tên ... │ │
│ │ Câu chuyện + [XEM THÊM]    │ Các sự kiện xếp theo .row-cols-*           │ │
│ └────────────────────────────┴─────────────────────────────────────────────┘ │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ ẢNH & VIDEO: [Ảnh] [Ảnh] [Ảnh] [Video]   .row-cols-2 .row-cols-lg-4      │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ CHƯƠNG TRÌNH ĐÀO TẠO [Cử nhân] [Thạc sĩ] [Tiến sĩ]                      │ │
│ │ [Ngành 1]       [Ngành 2]       [Ngành 3]       .row-cols-xl-3            │ │
│ │ [Ngành 4]       [Ngành 5]       [Ngành 6]       card h-100                │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────┤
│ STATISTICS: [7.000+ SV] [400+ GV] [40 ĐỐI TÁC] [30 QUỐC TỊCH] [93% VIỆC LÀM]│
├──────────────────────────────────────────────────────────────────────────────┤
│ ĐỐI TÁC: [logo] [logo] [logo] [logo] [logo] [logo]                          │
├──────────────────────────────────────────────────────────────────────────────┤
│ FOOTER                                                                        │
│ .col-lg-4 Địa chỉ + email | .col-lg-4 Bản đồ | .col-lg-4 Liên kết            │
│ Mạng xã hội + sơ đồ website + bản quyền                                      │
└──────────────────────────────────────────────────────────────────────────────┘

Màn hình nhỏ (xs/sm):
[Logo + nút ☰]
[Banner: ảnh theo chiều rộng; CTA dễ chạm]
[Tin nổi bật: 1 cột]
[Thông báo: danh sách 1 cột]
[Nhân vật / Sự kiện / Ảnh: lần lượt xếp dọc]
[Chương trình: 1 cột; tab có thể cuộn ngang]
[Thống kê: 2 cột]
[Đối tác: 2 cột]
[Footer: các nhóm xếp dọc]
```

## 5. Bảng ánh xạ Bootstrap 5 nhanh

| Khu vực | Thành phần/lớp Bootstrap gợi ý | CSS hoặc xử lý riêng |
|---|---|---|
| Khung nội dung | `.container`, `.container-fluid`, `.row`, `.col-*` | Chiều rộng tối đa thương hiệu nếu khác mặc định |
| Khoảng cách | `g-*`, `gx-*`, `gy-*`, `py-*`, `mb-*` | Khoảng cách section theo thiết kế gốc |
| Header | `.navbar`, `.navbar-expand-xl`, `.navbar-toggler`, `.collapse` | Logo, mega-menu, sticky behavior |
| Dropdown menu | `.dropdown`, `.dropdown-menu`, `.dropdown-item` | Mega-menu nhiều cột nếu cần |
| Banner | `.carousel`, `.carousel-inner`, `.carousel-item` | Tỷ lệ, crop ảnh, lớp chữ trên banner |
| Card tin/ngành | `.card`, `.card-body`, `.card-title`, `.card-img-top` | Kiểu ảnh, hover, viền/màu thương hiệu |
| Tabs chương trình | `.nav-tabs`/`.nav-pills`, `.tab-content`, `.tab-pane` | Nội dung từng bậc và trạng thái active |
| Gallery/video | `.ratio`, `.ratio-4x3`, `.ratio-16x9` | Crop ảnh với `object-fit: cover` |
| Thống kê | `.row`, `.col`, `.text-center`, `.fw-bold` | Màu nền và kiểu số lớn |
| Form tư vấn | `.form-label`, `.form-control`, `.form-select`, `.row.g-3` | Validation và kết nối hệ thống nhận lead |
| Popup | `.modal`, `.modal-dialog`, `.modal-content` | Quy tắc thời điểm hiển thị, chỉ mở một modal |
| Footer | `.row`, `.col-*`, `.border-top`, `.text-*` | Màu nền, bản đồ và icon mạng xã hội |

## 6. Lưu ý triển khai

1. Nạp Bootstrap 5 CSS và `bootstrap.bundle.min.js`; bundle gồm Popper cho dropdown/modal. Không dựng lại component Bootstrap bằng cách chỉ gắn class mà thiếu JavaScript cần thiết.
2. Dùng `container` cho các section nội dung đọc được; dùng `container-fluid` cho banner hoặc dải nền toàn chiều rộng. Mẫu breakpoint tham khảo của BS5: `sm` 576px, `md` 768px, `lg` 992px, `xl` 1200px, `xxl` 1400px.
3. Dựng HTML theo thứ tự ngữ nghĩa: `header`, `nav`, `main`, từng `section`, `footer`. `row` chỉ đặt trực tiếp bên trong container hoặc một cột; các phần tử nội dung đặt bên trong `.col-*`.
4. Giữ danh sách tin, sự kiện và chương trình theo cùng cấu trúc component để dễ lặp dữ liệu. Không dùng nhiều card bao lồng nhau; chọn card cho từng bài/item, còn section để dạng dải nội dung.
5. Ảnh banner dùng ảnh gốc có chất lượng phù hợp; ảnh card và gallery dùng khung tỷ lệ nhất quán. Thêm `alt` mô tả và `loading="lazy"` cho ảnh dưới màn hình đầu tiên.
6. Trên mobile, kiểm tra menu thu gọn, các cột chuyển thành một cột, form không bị tràn và CTA đủ rộng để chạm. Không để nhiều form popup cùng mở che nội dung.
7. Nội dung live có thể đổi liên tục; số liệu, tiêu đề và thứ tự chiến dịch trong bản phân tích là dữ liệu quan sát tại thời điểm truy cập, không phải nội dung cố định của hệ thống.

## 7. Kết luận

Có thể dựng nhanh khung trang bằng các lớp nền tảng `container > row > col`, sau đó ghép các component Bootstrap 5: `navbar`, `dropdown`, `carousel`, `card`, `nav-tabs`, `ratio`, `modal` và form controls. Phần cần tùy chỉnh CSS nhiều nhất là mega-menu, tỷ lệ/crop banner, cách trình bày bài nổi bật, logo đối tác và các dải màu thống kê/footer. Sơ đồ ASCII và cây DOM phía trên là thứ tự khuyến nghị để triển khai từ cha xuống con.
