# Kế Hoạch Triển Khai Chi Tiết Frontend — BookStore TYM

> **Phạm vi tài liệu:** Hoàn thiện 100% giao diện (UI), hệ thống menu, responsive (Mobile-First), routing và các thành phần dùng chung (Shared Components) cho dự án website bán sách online **BookStore TYM**, sẵn sàng dữ liệu giả lập (Mock Data) để tích hợp mượt mà với **Headless CMS Strapi** và **Java Spring Boot + PostgreSQL** ở các giai đoạn sau.

---

## 1. Tổng Quan Dự Án & Quy Chuẩn Kỹ Thuật

### 1.1. Kiến trúc công nghệ
| Thành phần | Công nghệ sử dụng | Vai trò & ghi chú |
| :--- | :--- | :--- |
| **Frontend (Ưu tiên hiện tại)** | Angular 22, TypeScript, SCSS, Angular SSR | Giao diện người dùng (`bookstoretym/`), dùng Standalone Components & Angular Signals. Đã cấu hình sẵn `skipTests: true` trong `angular.json`. |
| **Headless CMS (Giai đoạn sau)** | Strapi CMS | Lưu trữ & quản lý nội dung tĩnh/động: thông tin sách, mô tả, hình ảnh bìa, banner, logo, menu, bài viết tin tức/review, trang chính sách. |
| **Backend API (Giai đoạn sau)** | Java Spring Boot | Xử lý nghiệp vụ: xác thực (Auth), giỏ hàng, đặt hàng, thanh toán, quản lý tồn kho, lịch sử đơn hàng, đánh giá. |
| **Database & Hạ tầng (Giai đoạn sau)** | PostgreSQL, Docker, Ubuntu | Lưu trữ dữ liệu giao dịch & triển khai container hóa. |

### 1.2. Quy định bắt buộc về Code & SCSS
1. **Đặt tên class rõ ràng, dễ hiểu (theo chuẩn BEM):**
   - Block (khối độc lập): `.book-card`, `.site-header`, `.filter-sidebar`
   - Element (thành phần con): `.book-card__title`, `.book-card__price`, `.site-header__search`
   - Modifier (biến thể/trạng thái): `.book-card--horizontal`, `.site-header__nav-link--active`, `.btn--primary`
   - Tránh đặt tên viết tắt khó hiểu (không dùng `.bc-t`, `.hdr-btn1`, `.box2`).
2. **Quy tắc ghi đè SCSS — TUYỆT ĐỐI KHÔNG dùng `!important`:**
   - Cấm sử dụng `!important` trong toàn bộ mã nguồn SCSS.
   - Khi cần ghi đè style của một component dùng chung hoặc style mặc định trong một ngữ cảnh cụ thể, **tăng độ ưu tiên (CSS Specificity)** bằng cách khai báo selector chi tiết theo cấu trúc cha → con hoặc kết hợp modifier class.
   - *Ví dụ đúng:*
     ```scss
     // Mặc định trong shared component (specificity: 0,1,0)
     .book-card__title {
       font-size: 0.875rem;
       color: var(--color-text-primary);
     }

     // Ghi đè trong section Flash Sale bằng cách tăng chi tiết selector (specificity: 0,2,0)
     .flash-sale-section .book-card__title {
       font-size: 0.9375rem;
       font-weight: 600;
     }

     // Hoặc dùng modifier class kết hợp (specificity: 0,2,0)
     .book-card.book-card--compact .book-card__title {
       font-size: 0.8125rem;
     }
     ```
   - Không lồng selector quá 3–4 cấp để tránh khó bảo trì; ưu tiên đặt 1 class container rõ ràng cho từng trang (VD: `.home-page`, `.book-detail-page`, `.cart-page`) làm gốc tăng priority khi cần.
3. **Responsive theo hướng Mobile-First (`min-width`):**
   - Mọi quy tắc CSS mặc định (không nằm trong `@media`) được viết cho **Mobile (từ 320px – 575px)**.
   - Dùng `@media (min-width: ...)` để mở rộng dần layout cho Tablet, Laptop và Desktop.
   - Hạn chế tối đa `max-width` media queries (chỉ dùng cho các trường hợp đặc biệt như ẩn phần tử chỉ hiện trên mobile nếu không thể đảo ngược).

### 1.3. Hệ thống Breakpoints chuẩn (Mobile → PC)
| Tên Mixin | Breakpoint (`min-width`) | Thiết bị mục tiêu | Container Max-Width | Số cột lưới sản phẩm mặc định |
| :--- | :--- | :--- | :--- | :--- |
| *(Base)* | `0px` (320px–575px) | Điện thoại nhỏ & phổ thông | `100%` (padding `12px`) | 2 cột |
| `@include sm` | `576px` | Điện thoại màn hình lớn | `540px` | 2 cột |
| `@include md` | `768px` | Máy tính bảng dọc (Tablet) | `720px` | 3 cột |
| `@include lg` | `1024px` | Tablet ngang / Laptop nhỏ | `960px` | 4 cột |
| `@include xl` | `1280px` | Laptop / Màn hình PC phổ thông | `1200px` | 5 cột (Trang chủ) / 4 cột (Có Sidebar) |
| `@include xxl` | `1440px` | Màn hình PC rộng | `1280px` | 5 cột (Trang chủ) / 4 cột (Có Sidebar) |

### 1.4. Quy chuẩn Image Placeholder (Khung màu xám ghi kích thước)
Do hiện tại chưa có hình ảnh thật, mọi khu vực hiển thị ảnh sẽ dùng component dùng chung **`app-image-placeholder`**:
- **Giao diện hiển thị:** Hình chữ nhật/vuông có nền xám nhạt (`#E5E7EB`), viền mảnh nét liền hoặc nét đứt (`1px solid #CBD5E1`), bo góc khớp với ngữ cảnh. Ở chính giữa hiển thị rõ kích thước theo định dạng `WIDTH x HEIGHT` (VD: `400 x 560`) kèm nhãn phụ tùy chọn (VD: `Bìa sách`).
- **Tỷ lệ khung hình (`aspect-ratio`):** Giữ đúng tỷ lệ thực tế trên mọi màn hình mobile/PC để không vỡ layout (CLS = 0).
- **Sẵn sàng cho Strapi CMS:** Component nhận sẵn `@Input() imageUrl?: string | null`. Khi chưa có ảnh (`null`/`undefined`), tự động render khung xám; khi đã kết nối Strapi và có URL ảnh thật, tự động render thẻ `<img>` với `object-fit: cover` hoặc `contain` mà không cần sửa code ở các page.

#### Bảng kích thước ảnh tiêu chuẩn (tham khảo Fahasa, Thái Hà Books, Nhã Nam, Tiki)
| Vị trí hiển thị | Kích thước chuẩn (px) | Tỷ lệ (`aspect-ratio`) | Ghi chú responsive |
| :--- | :--- | :--- | :--- |
| **Logo Website (Header / Footer)** | `180 x 50` (Mobile: `130 x 36`) | `18 / 5` | Hiển thị ở Header, Auth Page, Footer |
| **Top Promo Banner (Đầu trang)** | `1200 x 50` (Mobile: `375 x 44`) | `24 / 1` (PC) | Có thể đóng hoặc ẩn trên màn hình quá nhỏ |
| **Hero Banner chính (Trang chủ)** | `840 x 320` (Mobile: `375 x 180`) | `21 / 8` (PC) / `2 / 1` (MB) | Nằm bên trái lưới banner chính trên PC (tỷ lệ 2/3) |
| **Sub-Banner cạnh Hero (2 ảnh)** | `390 x 156` | `5 / 2` | Xếp dọc 2 ảnh bên phải Hero trên PC; xếp ngang 2 cột trên Mobile |
| **Banner quảng cáo ngang giữa trang** | `1200 x 200` (Mobile: `375 x 120`) | `6 / 1` (PC) / `3 / 1` (MB) | Phân tách các section sách nổi bật |
| **Banner trang Danh mục** | `1200 x 240` (Mobile: `375 x 140`) | `5 / 1` (PC) | Đầu trang danh mục sản phẩm |
| **Icon Danh mục nhanh (Quick Category)** | `64 x 64` (Mobile: `48 x 48`) | `1 / 1` | Bo tròn hoặc bo góc `12px` |
| **Ảnh bìa sách trên Card (`BookCard`)** | `400 x 560` | `5 / 7` | Chuẩn khổ sách Việt Nam (13x20.5cm, 14.5x20.5cm, 16x24cm) |
| **Ảnh bìa chính trang Chi tiết sách** | `600 x 800` | `3 / 4` | Kèm khung đọc thử / phóng to |
| **Ảnh thumbnail thư viện chi tiết sách** | `100 x 133` | `3 / 4` | Thanh cuộn ngang dưới ảnh chính |
| **Ảnh bìa nhỏ (Giỏ hàng / Thanh toán / Gợi ý tìm kiếm)** | `80 x 112` | `5 / 7` | Giữ đồng bộ tỷ lệ bìa sách |
| **Logo Nhà xuất bản / Đối tác** | `160 x 80` | `2 / 1` | Slider đối tác (NXB Trẻ, Kim Đồng, Thái Hà, Nhã Nam...) |
| **Ảnh bìa Tin tức / Góc đọc sách** | `600 x 375` | `16 / 10` | Dùng ở section Blog trang chủ & trang Tin tức |
| **Avatar người dùng / Tác giả** | `120 x 120` | `1 / 1` | Bo tròn `50%` |
| **Badge Thanh toán / Vận chuyển / Bộ Công Thương** | `120 x 40` | `3 / 1` | Khu vực Footer |
| **Hình minh họa Trạng thái trống / 404** | `240 x 180` | `4 / 3` | Giỏ hàng trống, không tìm thấy sách, trang 404 |

---

## 2. Kiến Trúc Thư Mục Frontend (`bookstoretym/src/app`)

Tổ chức theo mô hình **Core – Shared – Layouts – Features** giúp tách biệt rõ thành phần dùng chung và nghiệp vụ từng trang:

```text
bookstoretym/src/
├── styles.scss                          # File entry import toàn bộ kiến trúc SCSS
├── styles/
│   ├── _tokens.scss                     # CSS Custom Properties (màu sắc, font, spacing, shadow, z-index)
│   ├── _breakpoints.scss                # Mixin Mobile-First (@include sm, md, lg, xl, xxl)
│   ├── _reset.scss                      # Chuẩn hóa CSS cơ bản, box-sizing, typography mặc định
│   ├── _layout.scss                     # .page-container, .section-block, grid helpers
│   └── _buttons-forms.scss              # Hệ thống button (.btn, .btn--primary...) & form control chuẩn
└── app/
    ├── app.ts / app.html / app.scss
    ├── app.config.ts
    ├── app.routes.ts                    # Routing chính toàn bộ ứng dụng (Lazy Loading)
    ├── app.routes.server.ts             # Cấu hình RenderMode cho Angular SSR
    ├── core/
    │   ├── models/                      # TypeScript Interfaces (khớp cấu trúc Strapi + Spring Boot)
    │   │   ├── book.model.ts            # Book, BookDetail, BookFormat, Author, Publisher
    │   │   ├── category.model.ts        # Category, MenuItem (đa cấp)
    │   │   ├── cms.model.ts             # Banner, SiteConfig, BlogPost, StaticPage
    │   │   ├── cart.model.ts            # CartItem, CartSummary, Voucher
    │   │   ├── order.model.ts           # Order, ShippingAddress, PaymentMethod, OrderStatus
    │   │   └── review.model.ts          # BookReview, RatingSummary
    │   ├── mock-data/                   # Dữ liệu mẫu phong phú tiếng Việt cho giai đoạn FE
    │   │   ├── categories.mock.ts
    │   │   ├── books.mock.ts
    │   │   ├── cms-banners.mock.ts
    │   │   ├── blogs.mock.ts
    │   │   └── orders.mock.ts
    │   └── services/                    # Service dùng Signals + Mock Data (sau này đổi sang HttpClient)
    │       ├── catalog.service.ts       # Lấy danh sách sách, lọc, tìm kiếm, chi tiết sách
    │       ├── cms-content.service.ts   # Lấy banner, menu, logo, bài viết, trang tĩnh (từ Strapi sau này)
    │       ├── cart.service.ts          # Quản lý giỏ hàng (Angular Signals + LocalStorage)
    │       ├── wishlist.service.ts      # Quản lý sách yêu thích (Signals + LocalStorage)
    │       ├── auth.service.ts          # Mô phỏng đăng nhập/đăng ký để test UI tài khoản
    │       └── toast.service.ts         # Quản lý thông báo Toast toàn cục
    ├── layouts/
    │   ├── main-layout/                 # Header + Main Content (router-outlet) + Footer + MobileBottomNav
    │   └── auth-layout/                 # Header tối giản (Logo + link quay lại) + Form + Footer gọn
    ├── shared/
    │   └── components/                  # Toàn bộ UI tái sử dụng giữa nhiều page (chi tiết ở Mục 3)
    │       ├── image-placeholder/
    │       ├── site-header/
    │       ├── site-footer/
    │       ├── mobile-menu-drawer/
    │       ├── mobile-bottom-nav/
    │       ├── search-bar/
    │       ├── breadcrumb/
    │       ├── book-card/
    │       ├── section-header/
    │       ├── carousel-slider/
    │       ├── filter-sidebar/
    │       ├── pagination/
    │       ├── price-display/
    │       ├── star-rating/
    │       ├── quantity-stepper/
    │       ├── badge-tag/
    │       ├── empty-state/
    │       ├── toast-notification/
    │       └── confirm-modal/
    └── features/                        # Các trang nghiệp vụ (Pages)
        ├── home/                        # Trang chủ
        ├── catalog/                     # Danh mục sách & Kết quả tìm kiếm
        ├── book-detail/                 # Chi tiết sách
        ├── cart/                        # Giỏ hàng
        ├── checkout/                    # Thanh toán & Đặt hàng thành công
        ├── auth/                        # Đăng nhập, Đăng ký, Quên mật khẩu
        ├── account/                     # Hồ sơ, Sổ địa chỉ, Đơn hàng, Yêu thích
        ├── blog/                        # Danh sách & Chi tiết Tin tức / Góc đọc sách
        ├── static-pages/                # Giới thiệu, Liên hệ, Chính sách (dữ liệu từ Strapi)
        └── not-found/                   # Trang 404
```

---

## 3. Danh Mục Shared Components (Tái Sử Dụng Đa Trang)

Mọi khối giao diện xuất hiện từ 2 nơi trở lên hoặc có khả năng tái sử dụng đều được đóng gói thành Standalone Component trong `src/app/shared/components/`:

| STT | Component | Selector | Chức năng & Props chính (`input` / `output`) | Các trang tái sử dụng |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **ImagePlaceholder** | `app-image-placeholder` | Hiển thị ô xám + text kích thước ở giữa (`width`, `height`, `aspectRatio`, `label`, `rounded`, `imageUrl?`, `alt`). Tự động chuyển sang `<img>` khi có `imageUrl`. | **Tất cả các trang** |
| 2 | **SiteHeader** | `app-site-header` | Top promo bar, Logo, nút mở Mega Menu / Mobile Drawer, `SearchBar`, nút Yêu thích, Giỏ hàng (kèm badge số lượng realtime từ `CartService`), Tài khoản. Sticky khi cuộn. | Toàn bộ trang thuộc `MainLayout` |
| 3 | **MobileMenuDrawer** | `app-mobile-menu-drawer` | Off-canvas drawer trượt từ trái cho Mobile/Tablet, chứa đăng nhập/tài khoản, danh mục sách đa cấp dạng accordion, đường dây nóng, tin tức. | `MainLayout` (Mobile & Tablet) |
| 4 | **MobileBottomNav** | `app-mobile-bottom-nav` | Thanh tab cố định dưới cùng màn hình Mobile (giống app Fahasa/Tiki): *Trang chủ, Danh mục, Giỏ hàng (badge), Yêu thích, Tài khoản*. Ẩn từ breakpoint `lg` trở lên. | `MainLayout` (Mobile & Tablet) |
| 5 | **SiteFooter** | `app-site-footer` | Đăng ký nhận bản tin khuyến mãi, Logo + địa chỉ nhà sách, 3–4 cột liên kết (Dịch vụ, Hỗ trợ, Tài khoản), placeholder logo thanh toán/vận chuyển/Bộ Công Thương. | Toàn bộ trang thuộc `MainLayout` |
| 6 | **SearchBar** | `app-search-bar` | Ô tìm kiếm có debounce, dropdown gợi ý từ khóa hot + danh sách sách gợi ý nhanh (kèm ảnh placeholder `80 x 112` và giá), nhấn Enter điều hướng tới `/tim-kiem?q=...`. | `SiteHeader`, Mobile Search Overlay |
| 7 | **BookCard** | `app-book-card` | Thẻ sách chuẩn: `ImagePlaceholder (400 x 560)`, badge giảm giá / nhãn nổi bật, nút tim yêu thích, tiêu đề sách (tối đa 2 dòng), tác giả, `PriceDisplay`, `StarRating`, thanh tiến độ "Đã bán X" (tùy chọn cho Flash Sale), nút "Thêm vào giỏ". Hỗ trợ biến thể `vertical` & `horizontal`. | Trang chủ, Danh mục, Tìm kiếm, Chi tiết sách (Sách liên quan), Tài khoản (Yêu thích), Giỏ hàng (Gợi ý) |
| 8 | **SectionHeader** | `app-section-header` | Tiêu đề khối nội dung, icon tùy chọn, đồng hồ đếm ngược (cho Flash Sale), thanh tab chuyển nhanh thể loại, nút "Xem tất cả →". | Trang chủ, Chi tiết sách, Giỏ hàng, Tin tức |
| 9 | **CarouselSlider** | `app-carousel-slider` | Khung trượt ngang mượt mà bằng CSS Scroll Snap (hỗ trợ vuốt tay tự nhiên trên Mobile + nút mũi tên Trái/Phải và dots chỉ báo trên PC). | Trang chủ (Hero Banner, Flash Sale, Bestseller, NXB), Chi tiết sách (Sách liên quan) |
| 10 | **PriceDisplay** | `app-price-display` | Format tiền tệ VNĐ nhất quán (`125.000 đ`), giá niêm yết gạch ngang, badge `-20%`. Hỗ trợ size `sm`, `md`, `lg`. | `BookCard`, Chi tiết sách, Giỏ hàng, Thanh toán, Gợi ý tìm kiếm |
| 11 | **StarRating** | `app-star-rating` | Hiển thị số sao trung bình (VD: 4.5/5 + `(128 đánh giá)`) ở chế độ `readonly`, hoặc cho phép người dùng click chọn 1–5 sao ở chế độ `interactive`. | `BookCard`, Chi tiết sách, Form viết đánh giá |
| 12 | **QuantityStepper** | `app-quantity-stepper` | Bộ tăng giảm số lượng `- [ 1 ] +`, chặn giá trị `< 1` và `> maxStock`, emit sự kiện thay đổi. | Chi tiết sách, Giỏ hàng |
| 13 | **Breadcrumb** | `app-breadcrumb` | Đường dẫn phân cấp (`Trang chủ > Sách Tiếng Việt > Văn Học > Tên sách`), tự động thu gọn thông minh trên Mobile. | Danh mục, Tìm kiếm, Chi tiết sách, Giỏ hàng, Thanh toán, Tin tức, Tài khoản, Trang tĩnh |
| 14 | **FilterSidebar** | `app-filter-sidebar` | Bộ lọc đa tiêu chí: Danh mục con, Khoảng giá (checkbox + input từ-đến), Nhà xuất bản, Hình thức bìa (Bìa mềm/Bìa cứng), Đánh giá sao. Hiển thị cột trái cố định trên PC và Bottom Drawer trượt ra trên Mobile. | Trang Danh mục, Trang Tìm kiếm |
| 15 | **Pagination** | `app-pagination` | Điều hướng trang (`Trước`, `1`, `2`, `...`, `10`, `Sau`), đồng bộ query param `?page=` trên URL. | Danh mục, Tìm kiếm, Đánh giá sách, Tin tức, Đơn hàng |
| 16 | **BadgeTag** | `app-badge-tag` | Nhãn trạng thái màu sắc chuẩn hóa: Giảm giá, Mới, Bán chạy, Hết hàng, Trạng thái đơn hàng (*Chờ xác nhận, Đang giao, Hoàn thành, Đã hủy*). | `BookCard`, Chi tiết sách, Danh sách đơn hàng, Chi tiết đơn hàng |
| 17 | **EmptyState** | `app-empty-state` | Hiển thị `ImagePlaceholder (240 x 180)`, tiêu đề, mô tả ngắn, và nút hành động chính (CTA). | Tìm kiếm không thấy, Giỏ hàng trống, Yêu thích trống, Chưa có đơn hàng, Trang 404 |
| 18 | **ToastNotification** | `app-toast-notification` | Thông báo góc trên phải (PC) hoặc phía trên bottom bar (Mobile) khi thêm vào giỏ, lưu yêu thích, sao chép mã giảm giá, báo lỗi form. | Toàn cục (đặt tại `app.html`) |
| 19 | **ConfirmModal** | `app-confirm-modal` | Hộp thoại xác nhận hành động (xóa sản phẩm khỏi giỏ, xóa địa chỉ, hủy đơn hàng) có backdrop, hỗ trợ đóng bằng phím `Esc`. | Giỏ hàng, Sổ địa chỉ, Quản lý đơn hàng |

---

## 4. Hệ Thống Menu & Routing Toàn Ứng Dụng

### 4.1. Cấu trúc Menu điều hướng (Responsive)
1. **Trên Desktop (`>= 1024px`):**
   - **Tầng 1 (Top Utility Bar):** Banner/dòng thông báo khuyến mãi + link nhanh *Hệ thống nhà sách | Tra cứu đơn hàng | Hotline hỗ trợ*.
   - **Tầng 2 (Main Header):**
     - Trái: **Logo BookStore TYM** (`180 x 50`) + Nút **Danh mục sản phẩm** (Hover/Click mở **Mega Menu** 2 tầng hiển thị đầy đủ nhóm sách & thể loại con).
     - Giữa: **Thanh tìm kiếm (`SearchBar`)** chiếm không gian chính.
     - Phải: **Yêu thích** (badge) | **Giỏ hàng** (badge + preview nhanh) | **Tài khoản / Đăng nhập**.
   - **Tầng 3 (Horizontal Navigation Bar):** Các mục truy cập nhanh phổ biến: *Trang chủ*, *Flash Sale*, *Sách Bán Chạy*, *Sách Mới Phát Hành*, *Sách Trong Nước*, *Sách Ngoại Văn*, *Văn Phòng Phẩm*, *Góc Đọc Sách*.
2. **Trên Mobile & Tablet (`< 1024px`):**
   - **Header gọn 2 dòng:**
     - Dòng 1: Nút Hamburger (mở `MobileMenuDrawer`) | Logo (`130 x 36`) | Icon Giỏ hàng (có badge).
     - Dòng 2: Thanh tìm kiếm full-width chạm mở gợi ý tìm kiếm.
   - **Mobile Menu Drawer:** Danh mục sách mở rộng dạng Accordion (nhấn mũi tên để xổ cấp 2), khu vực tài khoản, liên kết Tin tức & Chính sách.
   - **Mobile Bottom Navigation (Cố định dưới màn hình):** 5 nút bấm thuận tay cái (*Trang chủ | Danh mục | Giỏ hàng | Yêu thích | Tài khoản*).

### 4.2. Bảng Cấu Hình Routing (`app.routes.ts`)
Tất cả các trang sử dụng **Lazy Loading (`loadComponent`)** để tối ưu tốc độ tải ban đầu:

| Route Path | Layout | Component | Mô tả & Query/Route Params |
| :--- | :--- | :--- | :--- |
| `/` | `MainLayout` | `HomePage` | Trang chủ |
| `/danh-muc` | `MainLayout` | `CatalogPage` | Tất cả sách (`?sort=&page=&price=&publisher=`) |
| `/danh-muc/:slug` | `MainLayout` | `CatalogPage` | Sách theo danh mục (VD: `/danh-muc/van-hoc`) |
| `/tim-kiem` | `MainLayout` | `CatalogPage` | Kết quả tìm kiếm (`?q=dac-nhan-tam&page=1`) |
| `/flash-sale` | `MainLayout` | `CatalogPage` | Trang tổng hợp sách Flash Sale (tái dùng `CatalogPage` với `data: { mode: 'flash-sale' }`) |
| `/sach/:slug` | `MainLayout` | `BookDetailPage` | Trang chi tiết sản phẩm sách |
| `/gio-hang` | `MainLayout` | `CartPage` | Giỏ hàng |
| `/thanh-toan` | `MainLayout` | `CheckoutPage` | Thông tin giao hàng & đặt hàng |
| `/dat-hang-thanh-cong` | `MainLayout` | `OrderSuccessPage` | Xác nhận đặt hàng thành công (`?orderCode=...`) |
| `/tin-tuc` | `MainLayout` | `BlogListPage` | Góc đọc sách / Review sách / Tin khuyến mãi |
| `/tin-tuc/:slug` | `MainLayout` | `BlogDetailPage` | Chi tiết bài viết |
| `/gioi-thieu` | `MainLayout` | `StaticContentPage` | Về BookStore TYM (dữ liệu từ Strapi sau này) |
| `/lien-he` | `MainLayout` | `ContactPage` | Thông tin liên hệ & form gửi phản hồi |
| `/chinh-sach/:slug` | `MainLayout` | `StaticContentPage` | Đổi trả, Vận chuyển, Bảo mật, Điều khoản |
| `/tai-khoan` | `MainLayout` | `AccountLayoutComponent` | Redirect mặc định → `/tai-khoan/ho-so` |
| `/tai-khoan/ho-so` | `MainLayout` | `ProfilePage` | Thông tin cá nhân & đổi mật khẩu |
| `/tai-khoan/dia-chi` | `MainLayout` | `AddressBookPage` | Danh sách địa chỉ giao hàng |
| `/tai-khoan/don-hang` | `MainLayout` | `OrderHistoryPage` | Lịch sử đơn hàng (lọc theo trạng thái) |
| `/tai-khoan/don-hang/:id` | `MainLayout` | `OrderDetailPage` | Chi tiết 1 đơn hàng & tiến trình giao hàng |
| `/tai-khoan/yeu-thich` | `MainLayout` | `WishlistPage` | Danh sách sách đã lưu yêu thích |
| `/dang-nhap` | `AuthLayout` | `LoginPage` | Đăng nhập |
| `/dang-ky` | `AuthLayout` | `RegisterPage` | Đăng ký tài khoản |
| `/quen-mat-khau` | `AuthLayout` | `ForgotPasswordPage` | Khôi phục mật khẩu |
| `**` | `MainLayout` | `NotFoundPage` | Trang báo lỗi 404 |

> **Lưu ý kỹ thuật Angular 22 SSR (`app.routes.server.ts`):**
> Hiện tại file `app.routes.server.ts` đang đặt mặc định `path: '**'` với `RenderMode.Prerender`. Khi thêm các route có tham số động (`danh-muc/:slug`, `sach/:slug`, `tin-tuc/:slug`, `chinh-sach/:slug`, `tai-khoan/don-hang/:id`), cần cấu hình các route động này sang `RenderMode.Server` (hoặc `RenderMode.Client` cho cụm `/tai-khoan/**`, `/gio-hang`, `/thanh-toan`) để lệnh `ng build` chạy thành công không bị lỗi prerender!

---

## 5. Đặc Tả Giao Diện Từng Trang & Responsive (Mobile → PC)

### 5.1. Trang Chủ (`/`)
1. **Khối Hero Banner:**
   - *Mobile:* Hero Slider full-width (`375 x 180`), bên dưới là 2 Sub-banner chia 2 cột ngang.
   - *PC (`>= 1024px`):* Lưới 12 cột — 8 cột trái là Hero Slider (`840 x 320`), 4 cột phải xếp dọc 2 Sub-banner (`390 x 156`).
2. **Danh mục nhanh (Quick Categories):**
   - 8–10 mục nổi bật (Flash Sale, Mã giảm giá, Sách Mới, Văn Học, Kinh Tế, Thiếu Nhi, Tâm Lý, Ngoại Văn...) với icon placeholder `64 x 64`.
   - *Mobile:* Lưới 4 cột hoặc cuộn ngang 2 hàng. *PC:* 1 hàng 8–10 cột đều nhau.
3. **Khối Flash Sale:**
   - Dùng `SectionHeader` có đồng hồ đếm ngược (`02 : 15 : 40`) + `CarouselSlider` chứa danh sách `BookCard` (có thanh tiến độ đã bán).
   - *Mobile:* Hiển thị 2.2 thẻ (lộ mép thẻ thứ 3 gợi ý vuốt ngang). *Tablet:* 3 thẻ. *PC:* 5 thẻ.
4. **Bảng Xếp Hạng / Sách Bán Chạy theo thể loại:**
   - `SectionHeader` kèm thanh Tab lọc thể loại (*Tất cả, Văn học, Kinh tế, Kỹ năng sống, Thiếu nhi*) cuộn ngang trên Mobile.
   - Lưới `BookCard`: 2 cột (Mobile) → 3 cột (Tablet) → 4 cột (Laptop) → 5 cột (PC).
5. **Banner Quảng Cáo Ngang:** `ImagePlaceholder (1200 x 200)` nổi bật chiến dịch theo mùa.
6. **Gợi ý theo Danh mục Nổi bật (2–3 khối):** VD *Tủ sách Văn học*, *Tủ sách Kinh tế - Quản trị*, *Góc Thiếu nhi*. Mỗi khối có link "Xem tất cả" dẫn tới `/danh-muc/:slug`.
7. **Thương hiệu & Nhà Xuất Bản Đối tác:** `CarouselSlider` hiển thị logo `160 x 80` (NXB Trẻ, Kim Đồng, Nhã Nam, Thái Hà, First News...).
8. **Góc Đọc Sách (Tin tức & Review):**
   - 3–4 bài viết nổi bật với ảnh placeholder `600 x 375`, tiêu đề, tóm tắt 2 dòng, ngày đăng.
   - *Mobile:* 1 cột xếp dọc (hoặc vuốt ngang). *Tablet:* 2 cột. *PC:* 4 cột.

### 5.2. Trang Danh Mục & Tìm Kiếm (`/danh-muc/:slug`, `/tim-kiem`)
- **Đầu trang:** `Breadcrumb` + Banner danh mục (`1200 x 240`, ẩn khi ở chế độ tìm kiếm) + tiêu đề & tổng số sản phẩm tìm thấy.
- **Bố cục:**
  - *Mobile & Tablet (`< 1024px`):* Thanh công cụ cố định gồm nút **"Bộ lọc"** (hiển thị badge số bộ lọc đang chọn, bấm mở `FilterSidebar` dạng drawer trượt) và Dropdown **"Sắp xếp"**. Bên dưới là lưới 2 cột (Mobile) / 3 cột (Tablet) của `BookCard`.
  - *PC (`>= 1024px`):* Layout 2 cột — Sidebar `FilterSidebar` rộng `260px` bên trái, khu vực phải gồm thanh tag bộ lọc đang áp dụng (cho phép bấm `x` để xóa từng lọc), thanh sắp xếp (*Phổ biến, Bán chạy, Mới nhất, Giá thấp → cao, Giá cao → thấp*) và lưới 4 cột `BookCard`.
- **Cuối trang:** `Pagination`. Nếu không có kết quả → hiển thị `EmptyState`.

### 5.3. Trang Chi Tiết Sách (`/sach/:slug`)
- **Khối 1 — Thông tin chính & Mua hàng:**
  - *Mobile:* Xếp 1 cột dọc (Gallery ảnh → Tiêu đề & Giá → Chọn số lượng → Chính sách). Có thêm **Sticky Bottom Action Bar** cố định cuối màn hình gồm nút *Thêm vào giỏ* và *Mua ngay*.
  - *PC (`>= 1024px`):* 2 cột (Trái `42%` sticky khi cuộn: ảnh bìa chính `600 x 800` + hàng thumbnail `100 x 133` + nút "Đọc thử" mở modal xem ảnh trang mẫu; Phải `58%`: Tên sách, Tác giả, NXB, Hình thức bìa, `StarRating`, `PriceDisplay`, danh sách Mã giảm giá có thể bấm copy, `QuantityStepper`, cụm nút *Thêm vào giỏ* / *Mua ngay* / *Yêu thích*, Cam kết dịch vụ).
- **Khối 2 — Thông tin chi tiết & Mô tả sản phẩm:**
  - Bảng thông số kỹ thuật 2 cột (Mã ISBN, Tác giả, Dịch giả, NXB, Năm XB, Ngôn ngữ, Trọng lượng, Kích thước, Số trang, Hình thức bìa).
  - Nội dung giới thiệu sách (render HTML từ Strapi sau này), mặc định giới hạn chiều cao có nút **"Xem thêm / Thu gọn"**.
- **Khối 3 — Đánh giá sản phẩm:**
  - Tóm tắt điểm trung bình (VD: `4.8 / 5`) + biểu đồ thanh tỷ lệ 5 sao → 1 sao + nút mở form viết đánh giá.
  - Danh sách nhận xét có phân trang.
- **Khối 4 — Sách liên quan / Cùng thể loại:** Dùng `SectionHeader` + `CarouselSlider` chứa `BookCard`.

### 5.4. Trang Giỏ Hàng (`/gio-hang`)
- *Mobile:* Từng sản phẩm hiển thị dạng thẻ ngang gọn (Checkbox + Ảnh `80 x 112` + Tên/Giá + `QuantityStepper` + nút xóa). Thanh tổng tiền & nút **"Thanh toán"** cố định dưới màn hình.
- *PC (`>= 1024px`):* Layout 2 cột — Cột trái (`68%`) là bảng danh sách sản phẩm có checkbox chọn tất cả; Cột phải (`32%`, sticky) là hộp áp dụng Mã giảm giá + Tóm tắt thanh toán (Tạm tính, Giảm giá, Tổng cộng, nút Tiến hành thanh toán).
- Trạng thái giỏ rỗng: Dùng `EmptyState` + danh sách sách gợi ý bên dưới.

### 5.5. Trang Thanh Toán (`/thanh-toan`) & Thành Công (`/dat-hang-thanh-cong`)
- **Thanh toán:**
  - *Mobile:* Xếp dọc 1 cột (Thông tin người nhận → Phương thức vận chuyển → Phương thức thanh toán → Tóm tắt đơn hàng → Nút Đặt hàng).
  - *PC (`>= 1024px`):* 2 cột — Trái (`62%`) gồm 3 card form có validation rõ ràng (Reactive Forms); Phải (`38%`, sticky) hiển thị danh sách sách đặt mua (ảnh nhỏ `80 x 112`, số lượng), ô mã giảm giá, phí ship, tổng tiền và nút **"Xác nhận đặt hàng"**.
- **Đặt hàng thành công:** Icon/Placeholder xác nhận, mã đơn hàng, tóm tắt thông tin giao hàng, nút *"Xem chi tiết đơn hàng"* và *"Tiếp tục mua sắm"*.

### 5.6. Nhóm Trang Xác Thực & Tài Khoản
- **Đăng nhập / Đăng ký / Quên mật khẩu (`AuthLayout`):** Card căn giữa (`max-width: 440px` trên PC, full-width padding `16px` trên Mobile), validation realtime (email, số điện thoại VN, mật khẩu tối thiểu 8 ký tự, ẩn/hiện mật khẩu).
- **Tài khoản (`/tai-khoan/*`):**
  - *Mobile:* Thanh menu ngang có thể vuốt chọn tab (*Hồ sơ, Địa chỉ, Đơn hàng, Yêu thích*).
  - *PC:* Sidebar trái (`250px`) có avatar placeholder `120 x 120` + tên người dùng + menu dọc; bên phải hiển thị nội dung tương ứng:
    - *Đơn hàng:* Tabs lọc theo trạng thái + thẻ đơn hàng + trang chi tiết đơn có thanh timeline tiến độ (Đặt hàng → Xác nhận → Đóng gói → Đang giao → Hoàn thành).
    - *Yêu thích:* Lưới `BookCard` có nút bỏ yêu thích.

### 5.7. Nhóm Trang Nội Dung CMS & 404
- **Tin tức (`/tin-tuc` & `/tin-tuc/:slug`):** Lưới bài viết 1 cột (Mobile) → 2 cột (Tablet) → 3 cột (PC). Trang chi tiết bài viết có bố cục đọc tối ưu (`max-width: 780px` cho nội dung chính) + sidebar bài viết mới nhất trên PC.
- **Giới thiệu / Chính sách (`/gioi-thieu`, `/chinh-sach/:slug`):** Bố cục bài viết chuẩn typography dễ đọc + menu chuyển nhanh giữa các chính sách.
- **Liên hệ (`/lien-he`):** 2 cột trên PC (Thông tin nhà sách + khung placeholder bản đồ `600 x 360` bên trái; Form liên hệ bên phải), 1 cột trên Mobile.
- **404 (`/**`):** Dùng `EmptyState` với thông báo thân thiện và nút quay về Trang chủ.

---

## 6. Lộ Trình Thực Hiện Chi Tiết (7 Giai Đoạn)

### Phase 1: Nền Tảng Design System, SCSS Architecture & Mock Data
**Mục tiêu:** Thiết lập nền móng style Mobile-First không `!important`, cấu trúc thư mục và dữ liệu mẫu sát thực tế.
- [ ] Tạo hệ thống file SCSS trong `bookstoretym/src/styles/`:
  - `_tokens.scss`: định nghĩa bảng màu thương hiệu (Primary đỏ/cam sách kiểu nhà sách hiện đại, Secondary xanh đậm, nền trang `#F5F6F8`, bề mặt trắng `#FFFFFF`, màu text, màu cảnh báo/thành công), font-family tiếng Việt (Be Vietnam Pro / Inter qua Google Fonts trong `index.html`), spacing scale, border-radius, box-shadow, z-index layers.
  - `_breakpoints.scss`: mixin `sm`, `md`, `lg`, `xl`, `xxl` theo `min-width`.
  - `_reset.scss`, `_layout.scss` (`.page-container`, grid helpers), `_buttons-forms.scss`.
- [ ] Import đúng thứ tự vào `src/styles.scss` và cập nhật `src/index.html` (`lang="vi"`, title tiếng Việt, font tiếng Việt).
- [ ] Tạo toàn bộ interfaces trong `src/app/core/models/` (`book`, `category`, `cms`, `cart`, `order`, `review`).
- [ ] Tạo dữ liệu mẫu phong phú trong `src/app/core/mock-data/` (tối thiểu 20 đầu sách đa dạng thể loại, 8 danh mục cha kèm danh mục con, banners, 6 bài tin tức, 3 đơn hàng mẫu).
- [ ] Tạo các core services (`CatalogService`, `CmsContentService`, `CartService`, `WishlistService`, `AuthService`, `ToastService`) sử dụng Angular Signals.

> **Tiêu chí hoàn thành Phase 1:** App chạy không lỗi, các token SCSS và mixin breakpoint sẵn sàng, `CartService` lưu/đọc được trạng thái trên trình duyệt (an toàn với SSR nhờ kiểm tra `isPlatformBrowser`).

---

### Phase 2: Xây Dựng Nhóm Core Shared Components
**Mục tiêu:** Xây dựng các component nguyên tử (atomic) sẽ được dùng lặp lại ở hầu hết các trang.
- [ ] `ImagePlaceholderComponent`: hỗ trợ `width`, `height`, `aspectRatio`, `label`, `imageUrl`, `rounded`; căn giữa kích thước rõ ràng, đảm bảo hiển thị sắc nét từ Mobile đến PC.
- [ ] `PriceDisplayComponent`: pipe/format VNĐ, giá cũ gạch ngang, badge `%` giảm giá.
- [ ] `StarRatingComponent`: 2 chế độ hiển thị và chọn sao.
- [ ] `BadgeTagComponent`: các biến thể màu sắc cho trạng thái sách & đơn hàng.
- [ ] `QuantityStepperComponent`: tăng giảm số lượng có validate min/max.
- [ ] `BreadcrumbComponent`: đường dẫn điều hướng responsive.
- [ ] `PaginationComponent`: phân trang đồng bộ URL.
- [ ] `EmptyStateComponent`: trạng thái trống dùng chung.
- [ ] `ToastNotificationComponent` & `ConfirmModalComponent`: gắn Toast vào `app.html`.

> **Tiêu chí hoàn thành Phase 2:** Tất cả component đặt tên class BEM sạch sẽ, 0 dùng `!important`, tự co giãn tốt trên màn hình 360px trở lên.

---

### Phase 3: Hệ Thống Layout, Menu Điều Hướng & Routing Hoàn Chỉnh
**Mục tiêu:** Hoàn thiện khung sườn ứng dụng, toàn bộ menu Desktop/Mobile và điều hướng giữa tất cả các route.
- [ ] Xây dựng `SearchBarComponent` (ô tìm kiếm + dropdown gợi ý sách/từ khóa).
- [ ] Xây dựng `SiteHeaderComponent` (Top bar, Logo placeholder `180 x 50`, nút Mega Menu danh mục 2 cấp trên PC, SearchBar, badge Giỏ hàng/Yêu thích, Tài khoản).
- [ ] Xây dựng `MobileMenuDrawerComponent` (menu trượt đa cấp dạng accordion cho Mobile/Tablet, khóa cuộn body khi mở).
- [ ] Xây dựng `MobileBottomNavComponent` (5 tab cố định đáy màn hình Mobile, tự động highlight active route).
- [ ] Xây dựng `SiteFooterComponent` (Form đăng ký bản tin, 4 cột link trên PC xếp gọn accordion/2 cột trên Mobile, các badge placeholder).
- [ ] Xây dựng `MainLayoutComponent` và `AuthLayoutComponent`.
- [ ] Cấu hình đầy đủ các route lazy-loaded trong `src/app/app.routes.ts` và thiết lập `RenderMode` phù hợp trong `src/app/app.routes.server.ts` (đảm bảo SSR không lỗi với dynamic routes).

> **Tiêu chí hoàn thành Phase 3:** Người dùng bấm qua lại mượt mà giữa mọi mục menu trên cả Mobile (Drawer + Bottom Bar) và Desktop (Mega Menu + Top Nav), URL thay đổi chính xác, cuộn lên đầu trang khi chuyển route (`withInMemoryScrolling({ scrollPositionRestoration: 'top' })`).

---

### Phase 4: Commerce Shared Components & Trang Chủ (`/`)
**Mục tiêu:** Hoàn thiện các component thương mại điện tử lõi và trang chủ ấn tượng, đầy đủ section.
- [ ] Xây dựng `BookCardComponent` (biến thể `vertical` & `horizontal`, hỗ trợ progress bar Flash Sale, tích hợp nút thêm giỏ nhanh & yêu thích gọi thẳng `CartService` / `WishlistService` + hiện Toast).
- [ ] Xây dựng `SectionHeaderComponent` (hỗ trợ countdown timer + tab lọc thể loại).
- [ ] Xây dựng `CarouselSliderComponent` (cuộn ngang mượt bằng CSS Scroll Snap trên Mobile + nút điều hướng prev/next trên PC).
- [ ] Xây dựng `HomePage` với đầy đủ 8 khối nội dung theo đặc tả Mục 5.1 (Hero + Sub-banner, Quick Categories, Flash Sale, Sách bán chạy theo tab, Banner giữa trang, Các tủ sách theo thể loại, Logo NXB đối tác, Góc đọc sách).

> **Tiêu chí hoàn thành Phase 4:** Trang chủ hiển thị sắc nét, đúng tỷ lệ mọi ảnh placeholder, không bị tràn ngang (horizontal overflow) trên màn hình `360px` và `375px`, lưới chuyển đổi mượt từ 2 cột → 3 cột → 4/5 cột.

---

### Phase 5: Luồng Khám Phá Sản Phẩm (Danh Mục, Tìm Kiếm & Chi Tiết Sách)
**Mục tiêu:** Hoàn thiện trải nghiệm duyệt sách, lọc, tìm kiếm và xem chi tiết sản phẩm.
- [ ] Xây dựng `FilterSidebarComponent` (Sidebar trái trên PC, Bottom Sheet/Drawer có nút "Áp dụng" & "Xóa lọc" trên Mobile).
- [ ] Xây dựng `CatalogPage` dùng chung cho `/danh-muc`, `/danh-muc/:slug`, `/tim-kiem` và `/flash-sale`:
  - Lọc theo danh mục, khoảng giá, NXB, hình thức bìa, đánh giá sao.
  - Sắp xếp theo Phổ biến, Bán chạy, Mới nhất, Giá tăng/giảm.
  - Hiển thị chip các bộ lọc đang chọn + nút xóa nhanh.
  - Phân trang & trạng thái `EmptyState`.
- [ ] Xây dựng `BookDetailPage` (`/sach/:slug`):
  - Gallery ảnh chính (`600 x 800`) + thumbnails (`100 x 133`) cho phép bấm đổi ảnh đang xem.
  - Thông tin giá, tác giả, NXB, mã giảm giá (bấm sao chép có Toast), `QuantityStepper`, nút Thêm vào giỏ / Mua ngay (đi thẳng sang `/gio-hang` hoặc `/thanh-toan`), Sticky Action Bar trên Mobile.
  - Bảng thông số sách + Mô tả có nút Xem thêm/Thu gọn.
  - Khu vực Đánh giá (thống kê sao + danh sách review + form gửi đánh giá mới thêm vào danh sách tạm).
  - Khối Sách liên quan dùng `CarouselSlider` + `BookCard`.

> **Tiêu chí hoàn thành Phase 5:** Lọc, sắp xếp, tìm kiếm từ header và xem chi tiết bất kỳ cuốn sách nào hoạt động trơn tru trên cả Mobile và Desktop.

---

### Phase 6: Luồng Mua Sắm (Giỏ Hàng & Thanh Toán)
**Mục tiêu:** Hoàn thiện toàn bộ hành trình mua hàng từ chọn sách đến xác nhận đơn hàng.
- [ ] Xây dựng `CartPage` (`/gio-hang`):
  - Chọn/bỏ chọn từng sản phẩm hoặc chọn tất cả, tự động tính lại tổng tiền theo sản phẩm được chọn.
  - Cập nhật số lượng bằng `QuantityStepper`, xóa sản phẩm có `ConfirmModal`.
  - Nhập mã giảm giá mẫu (VD: `TYM10`, `FREESHIP`) tính giảm trực tiếp.
  - Thanh thanh toán dính đáy màn hình trên Mobile; cột tóm tắt sticky trên PC.
  - Hiển thị `EmptyState` + gợi ý sách khi giỏ trống.
- [ ] Xây dựng `CheckoutPage` (`/thanh-toan`):
  - Reactive Form nhập thông tin giao hàng (Họ tên, SĐT, Tỉnh/Thành, Quận/Huyện, Phường/Xã, Địa chỉ cụ thể, Ghi chú) kèm thông báo lỗi tiếng Việt rõ ràng.
  - Chọn phương thức vận chuyển (Tiêu chuẩn / Hỏa tốc) tự cập nhật phí ship.
  - Chọn phương thức thanh toán (COD, Chuyển khoản ngân hàng, Ví MoMo/VNPay — giao diện mô phỏng).
  - Xác nhận đặt hàng → tạo đơn mẫu vào `OrderService` (mock), xóa các item đã mua khỏi giỏ và chuyển sang `/dat-hang-thanh-cong`.
- [ ] Xây dựng `OrderSuccessPage` (`/dat-hang-thanh-cong`).

> **Tiêu chí hoàn thành Phase 6:** Có thể thực hiện trọn vẹn luồng: Tìm sách → Xem chi tiết → Thêm giỏ hàng → Áp mã giảm giá → Thanh toán → Xem xác nhận đơn hàng.

---

### Phase 7: Xác Thực, Tài Khoản, Trang CMS, 404 & Kiểm Thử Toàn Diện
**Mục tiêu:** Hoàn thiện các trang còn lại và rà soát chất lượng toàn bộ Frontend.
- [ ] Xây dựng nhóm Auth (`/dang-nhap`, `/dang-ky`, `/quen-mat-khau`) sử dụng `AuthLayout` và Reactive Forms.
- [ ] Xây dựng nhóm Account (`/tai-khoan/*`):
  - `AccountLayoutComponent` (Sidebar PC / Tab cuộn ngang Mobile).
  - `ProfilePage`, `AddressBookPage` (thêm/sửa/xóa/đặt mặc định địa chỉ), `OrderHistoryPage`, `OrderDetailPage` (timeline trạng thái), `WishlistPage` (dùng `BookCard`).
- [ ] Xây dựng nhóm trang nội dung CMS:
  - `BlogListPage` (`/tin-tuc`) & `BlogDetailPage` (`/tin-tuc/:slug`).
  - `StaticContentPage` (`/gioi-thieu`, `/chinh-sach/:slug`) & `ContactPage` (`/lien-he`).
- [ ] Xây dựng `NotFoundPage` (`/**`).
- [ ] **Kiểm thử & Rà soát chất lượng (QA Checklist):**
  - [ ] Quét toàn bộ thư mục `src/` xác nhận **0 lần xuất hiện `!important`**.
  - [ ] Kiểm tra tên class SCSS nhất quán, dễ hiểu, không xung đột style giữa các trang.
  - [ ] Test giao diện & cuộn ngang ở 5 kích thước màn hình: `360px`, `375px`, `768px`, `1024px`, `1440px`.
  - [ ] Kiểm tra mọi vị trí ảnh đều dùng `app-image-placeholder` đúng kích thước tiêu chuẩn và căn giữa rõ ràng.
  - [ ] Chạy `npm run build` trong `bookstoretym/` thành công (bao gồm cả SSR build) không lỗi TypeScript hay CSS budget.

---

## 7. Chuẩn Bị Sẵn Sàng Cho Giai Đoạn Tích Hợp Strapi & Spring Boot

Để sau khi hoàn thành Frontend không phải viết lại giao diện, các Service trong `src/app/core/services/` được tách rõ theo đúng nguồn dữ liệu tương lai:

| Service Frontend | Hiện tại (Giai đoạn FE) | Tương lai (Giai đoạn tích hợp) | Dữ liệu quản lý |
| :--- | :--- | :--- | :--- |
| `CmsContentService` | Đọc từ `cms-banners.mock.ts`, `blogs.mock.ts` | Gọi REST/GraphQL API của **Strapi CMS** | Logo, Top Promo Bar, Hero/Sub Banners, Menu, Bài viết Tin tức, Trang Giới thiệu & Chính sách |
| `CatalogService` | Đọc từ `books.mock.ts`, `categories.mock.ts` | Kết hợp **Strapi CMS** (media/nội dung sách) & **Spring Boot API** (giá, tồn kho, tìm kiếm, bộ lọc) | Danh mục, Sách, Chi tiết sách, Đánh giá, Tồn kho |
| `AuthService` | Mock user + LocalStorage | Gọi **Spring Boot Security (JWT)** | Đăng nhập, Đăng ký, Quên mật khẩu, Hồ sơ cá nhân |
| `CartService` & `OrderService` | Signals + LocalStorage + `orders.mock.ts` | Gọi **Spring Boot API + PostgreSQL** | Giỏ hàng đồng bộ tài khoản, Voucher, Tạo đơn hàng, Lịch sử đơn hàng |

> **Lợi ích thiết kế:** Toàn bộ UI Components chỉ làm việc qua Interface TypeScript và Signals/Observables từ Service. Khi bắt đầu nối Strapi và Spring Boot qua Docker/Ubuntu, chỉ cần thay phần thân hàm trong thư mục `core/services/` sang gọi `HttpClient` và điền `imageUrl` vào `app-image-placeholder`.
