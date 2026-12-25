<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CÔNG TY TNHH DỊCH VỤ IN QUẢNG CÁO THẮNG TRÍ | quangcaothangtri.com</title>
  <meta name="description" content="CÔNG TY TNHH DỊCH VỤ IN QUẢNG CÁO THẮNG TRÍ - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, Alu, hộp đèn LED, mặt dựng Alu, vách CNC uy tín tại Đà Nẵng. Hotline: 0905.653.343." />

  <!-- Meta Thumbnail Logo khi chia sẻ link website trên Zalo, Facebook -->
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e&sz=w256" />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://quangcaothangtri.com/" />
  <meta property="og:title" content="CÔNG TY TNHH DỊCH VỤ IN QUẢNG CÁO THẮNG TRÍ - Thi Công Bảng Hiệu Đà Nẵng" />
  <meta property="og:description" content="Chuyên thiết kế & thi công bảng hiệu quảng cáo, chữ nổi Mica/Inox/Alu, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu tại 249 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng. Hotline: 0905.653.343." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e&sz=w1000" />
  <meta property="og:image:alt" content="Logo Công ty TNHH Dịch Vụ In Quảng Cáo Thắng Trí" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e&sz=w1000" />

  <!-- Font Inter chuẩn hiện đại & dễ đọc chuẩn Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0E2E5C',     /* Xanh Navy đậm chủ đạo đồng bộ nhận diện bảng hiệu */
              primaryDark: '#091E3D',
              accent: '#C91C22',      /* Đỏ thương hiệu nổi bật chuẩn ngành in quảng cáo */
              accentHover: '#A8151B',
              gold: '#E6A817',        /* Vàng ánh kim sang trọng của chữ nổi Inox/Mica */
              soft: '#F5F7FA',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Đảm bảo không tràn viền, không lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #222222;
      background-color: #ffffff;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Chuẩn kích thước Banner: Điện thoại 300x250 (tỷ lệ 6:5), Máy tính 1920x1000 */
    .hero-banner-box {
      width: 100%;
      aspect-ratio: 300 / 250;
      position: relative;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .hero-banner-box {
        aspect-ratio: 1920 / 1000;
        max-height: 78vh;
      }
    }

    /* Tiêu đề Section kiểu Flatsome chuẩn UXBuilder */
    .section-title-flatsome {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #ececec;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 8px;
    }
    .section-title-flatsome h2 {
      position: relative;
      display: inline-block;
      margin: 0;
    }
    .section-title-flatsome h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #C91C22;
    }

    /* Menu Dropdown chuẩn Flatsome */
    .nav-dropdown-parent {
      position: relative;
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      pointer-events: none;
    }
    .nav-dropdown-parent:hover > .nav-dropdown-menu,
    .nav-dropdown-parent:focus-within > .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      pointer-events: auto;
    }

    /* Badge giảm giá % chuẩn Flatsome ở góc trái bên trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #C91C22;
      color: #ffffff;
      font-weight: 700;
      font-size: 11px;
      line-height: 1;
      padding: 5px 7px;
      border-radius: 9999px;
      box-shadow: 0 2px 6px rgba(201, 28, 34, 0.35);
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(201, 28, 34, 0.65); }
      70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(201, 28, 34, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(201, 28, 34, 0); }
    }
    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn vuốt mượt nếu cần */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-gray-800 antialiased selection:bg-brand-accent selection:text-white">

  <!-- ==================== HEADER 2 HÀNG CHUẨN FLATSOME ==================== -->
  <!-- Hàng trên: Logo (nhỏ gọn), Thanh tìm kiếm, Giỏ hàng (KHÔNG có nút gọi ngay tránh tràn viền) -->
  <!-- Hàng dưới: Thanh danh mục nằm gọn trên 1 hàng trên máy tính -->
  <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- HÀNG TRÊN (MAIN HEADER) -->
    <div class="flatsome-container py-2 md:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4 w-full">
        <!-- Nút mở menu trên điện thoại -->
        <button id="mobileMenuOpenBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden inline-flex items-center justify-center p-2 rounded-lg text-brand-primary hover:bg-gray-100 transition shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e&sz=w400"
            data-drive-id="1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e"
            data-label="THẮNG TRÍ"
            onerror="handleDriveImgError(this)"
            alt="Logo Công ty TNHH Dịch Vụ In Quảng Cáo Thắng Trí"
            class="h-9 sm:h-11 md:h-12 w-auto max-w-[130px] sm:max-w-[170px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[12px] md:text-[13px] font-extrabold text-brand-primary tracking-tight uppercase">QUẢNG CÁO THẮNG TRÍ</span>
            <span class="text-[10px] text-gray-500 font-medium">quangcaothangtri.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm (ẩn bớt chiều rộng trên mobile cho gọn, đầy đủ nút tìm kiếm) -->
        <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-4">
          <div class="relative flex items-center w-full">
            <input
              id="searchInput"
              type="text"
              placeholder="Tìm bảng hiệu Mica, Inox, hộp đèn, LED..."
              class="w-full pl-3 pr-10 py-1.5 sm:py-2 text-xs sm:text-sm bg-gray-100 border border-gray-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-primary transition"
            />
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 flex items-center justify-center rounded-full bg-brand-primary text-white hover:bg-brand-accent transition">
              <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 105.25 5.25a7.5 7.5 0 0011.4 11.4z" />
              </svg>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng chuẩn Flatsome -->
        <button id="cartOpenBtn" type="button"
          class="relative inline-flex items-center gap-1.5 px-2.5 sm:px-3.5 py-1.5 sm:py-2 rounded-full border border-gray-200 hover:border-brand-primary hover:bg-brand-soft transition shrink-0">
          <span class="hidden md:inline text-xs font-semibold text-gray-700">Giỏ hàng</span>
          <span class="relative inline-flex items-center justify-center text-brand-primary">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span id="cartCountBadge"
              class="absolute -top-2 -right-2 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center">
              0
            </span>
          </span>
        </button>
      </div>
    </div>

    <!-- HÀNG DƯỚI: THANH DANH MỤC (MÁY TÍNH VIẾT LIỀN TRÊN 1 HÀNG CHỮ NHỎ GỌN, KHÔNG XUỐNG DÒNG) -->
    <nav class="hidden lg:block bg-brand-primary text-white border-t border-white/10 w-full">
      <div class="flatsome-container">
        <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              TRANG CHỦ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="nav-dropdown-parent shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <svg class="w-3 h-3 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <!-- Mega Dropdown đẹp, gọn, không tràn màn hình -->
            <div class="nav-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full w-[760px] max-w-[92vw] bg-white text-gray-800 shadow-2xl rounded-b-xl border border-gray-100 p-5 z-50">
              <div class="grid grid-cols-3 gap-5 text-xs">
                <div>
                  <a href="#sec-chu-noi" class="block font-bold text-brand-primary hover:text-brand-accent uppercase pb-1.5 mb-2 border-b border-gray-200 whitespace-nowrap">
                    Bảng hiệu chữ nổi
                  </a>
                  <ul class="space-y-1.5 text-gray-600">
                    <li><a href="#sec-chu-noi" class="hover:text-brand-accent transition block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#sec-chu-noi" class="hover:text-brand-accent transition block">Chữ nổi Inox (vàng gương, trắng xước, đồng)</a></li>
                    <li><a href="#sec-chu-noi" class="hover:text-brand-accent transition block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#sec-chu-noi" class="hover:text-brand-accent transition block">Chữ nổi Alu</a></li>
                  </ul>
                  <a href="#sec-hop-den" class="block font-bold text-brand-primary hover:text-brand-accent uppercase pb-1.5 mt-4 mb-2 border-b border-gray-200 whitespace-nowrap">
                    Bảng hiệu hộp đèn
                  </a>
                  <ul class="space-y-1.5 text-gray-600">
                    <li><a href="#sec-hop-den" class="hover:text-brand-accent transition block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#sec-hop-den" class="hover:text-brand-accent transition block">Hộp đèn Mica hút nổi</a></li>
                    <li><a href="#sec-hop-den" class="hover:text-brand-accent transition block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#sec-hop-den" class="hover:text-brand-accent transition block">Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#sec-led" class="block font-bold text-brand-primary hover:text-brand-accent uppercase pb-1.5 mb-2 border-b border-gray-200 whitespace-nowrap">
                    Bảng hiệu đèn LED &amp; Điện tử
                  </a>
                  <ul class="space-y-1.5 text-gray-600">
                    <li><a href="#sec-led" class="hover:text-brand-accent transition block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#sec-led" class="hover:text-brand-accent transition block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                    <li><a href="#sec-led" class="hover:text-brand-accent transition block">Màn hình LED quảng cáo</a></li>
                  </ul>
                  <a href="#sec-mat-dung" class="block font-bold text-brand-primary hover:text-brand-accent uppercase pb-1.5 mt-4 mb-2 border-b border-gray-200 whitespace-nowrap">
                    Mặt dựng &amp; Nội ngoại thất
                  </a>
                  <ul class="space-y-1.5 text-gray-600">
                    <li><a href="#sec-mat-dung" class="hover:text-brand-accent transition block">Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#sec-mat-dung" class="hover:text-brand-accent transition block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#sec-mat-dung" class="hover:text-brand-accent transition block">Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#sec-nganh-nghe" class="block font-bold text-brand-primary hover:text-brand-accent uppercase pb-1.5 mb-2 border-b border-gray-200 whitespace-nowrap">
                    Dịch vụ theo ngành nghề
                  </a>
                  <ul class="space-y-1.5 text-gray-600">
                    <li><a href="#sec-nganh-nghe" class="hover:text-brand-accent transition block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#sec-nganh-nghe" class="hover:text-brand-accent transition block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#sec-nganh-nghe" class="hover:text-brand-accent transition block">Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#sec-nganh-nghe" class="hover:text-brand-accent transition block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                  <div class="mt-4 p-3 rounded-lg bg-brand-soft border border-gray-200">
                    <p class="font-semibold text-brand-primary text-[11.5px]">Tư vấn &amp; khảo sát tận nơi tại Đà Nẵng</p>
                    <a href="#bao-gia-form" class="mt-2 inline-block text-[11px] font-bold text-white bg-brand-accent hover:bg-brand-accentHover px-3 py-1.5 rounded-md transition">
                      Nhận báo giá nhanh →
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
          <li class="nav-dropdown-parent shrink-0">
            <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <svg class="w-3 h-3 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-700 shadow-xl rounded-b-xl border border-gray-100 py-2 text-xs z-50">
              <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand-accent transition">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
              <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand-accent transition">Hộp đèn / LED vẫy</a></li>
              <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand-accent transition">Backdrop lễ tân / Văn phòng</a></li>
              <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand-accent transition">Chữ nổi nghệ thuật / Neon Sign</a></li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              BẢNG GIÁ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              TIN TỨC
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC GỌN TRÊN ĐIỆN THOẠI (NẰM HÀNG DƯỚI HEADER, VUỐT NGANG MƯỢT) -->
    <div class="lg:hidden bg-brand-primary text-white border-t border-white/10 w-full">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1.5">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10 hover:bg-brand-accent transition shrink-0">Trang chủ</a>
        <a href="#gioi-thieu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-accent transition shrink-0">Giới thiệu</a>
        <a href="#dich-vu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-accent transition shrink-0">Dịch vụ / Bảng hiệu</a>
        <a href="#du-an" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-accent transition shrink-0">Dự án đã làm</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-accent transition shrink-0">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-accent transition shrink-0">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-brand-accent transition shrink-0">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== DRAWER MENU ĐIỆN THOẠI ==================== -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200">
    <div id="mobileMenuDrawer" class="w-[84%] max-w-xs h-full bg-white shadow-2xl overflow-y-auto transform -translate-x-full transition-transform duration-200 flex flex-col">
      <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
        <span class="text-xs font-bold uppercase tracking-wide">Danh mục Thắng Trí</span>
        <button id="mobileMenuCloseBtn" type="button" aria-label="Đóng menu" class="p-1 rounded hover:bg-white/15">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="p-3 space-y-1 text-sm font-medium text-gray-800 flex-1">
        <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft font-semibold text-brand-primary">TRANG CHỦ</a>
        <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft font-semibold">GIỚI THIỆU</a>

        <!-- Accordion Dịch vụ -->
        <div class="border-t border-b border-gray-100 py-1">
          <button type="button" onclick="toggleMobileSub('subDichVu')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-brand-soft font-semibold text-left">
            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
            <svg class="w-4 h-4 text-gray-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </button>
          <div id="subDichVu" class="pl-4 pr-2 pb-2 space-y-1 text-xs text-gray-600">
            <a href="#sec-chu-noi" class="mobile-nav-link block py-1.5 hover:text-brand-accent">• Bảng hiệu chữ nổi</a>
            <a href="#sec-hop-den" class="mobile-nav-link block py-1.5 hover:text-brand-accent">• Bảng hiệu hộp đèn</a>
            <a href="#sec-led" class="mobile-nav-link block py-1.5 hover:text-brand-accent">• Bảng hiệu đèn LED &amp; Điện tử</a>
            <a href="#sec-mat-dung" class="mobile-nav-link block py-1.5 hover:text-brand-accent">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
            <a href="#sec-nganh-nghe" class="mobile-nav-link block py-1.5 hover:text-brand-accent">• Dịch vụ theo ngành nghề</a>
          </div>
        </div>

        <a href="#du-an" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft font-semibold">DỰ ÁN ĐÃ LÀM</a>
        <a href="#bang-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft font-semibold">BẢNG GIÁ</a>
        <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft font-semibold">TIN TỨC</a>
        <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft font-semibold">LIÊN HỆ</a>
      </div>
      <div class="p-4 bg-brand-soft border-t border-gray-200 text-xs text-gray-600 space-y-1">
        <p class="font-bold text-brand-primary">CÔNG TY TNHH DV IN QUẢNG CÁO THẮNG TRÍ</p>
        <p>249 Nguyễn Tri Phương, P. Thanh Khê, TP Đà Nẵng</p>
        <p class="font-semibold text-brand-accent">Hotline: 0905.653.343</p>
      </div>
    </div>
  </div>

  <!-- ==================== 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY) ==================== -->
  <!-- Desktop tỷ lệ 1920x1000 px | Điện thoại tỷ lệ 300x250 px | Chữ nổi bật & cách xa viền -->
  <section id="trang-chu" class="w-full bg-brand-primaryDark">
    <div class="flatsome-container py-2 sm:py-3">
      <div id="heroSlider" class="hero-banner-box rounded-xl shadow-lg bg-brand-primaryDark select-none">
        <!-- Track Slides -->
        <div id="heroSliderTrack" class="flex w-full h-full transition-transform duration-700 ease-in-out">

          <!-- BANNER 1 -->
          <div class="w-full h-full shrink-0 relative flex items-center justify-center overflow-hidden bg-gradient-to-br from-[#091E3D] via-[#0E2E5C] to-[#7A1116]">
            <!-- Ảnh nền công trình thực tế với lớp phủ tối giúp chữ cực kỳ nổi bật -->
            <img
              src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1600"
              data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
              data-label="QUẢNG CÁO THẮNG TRÍ"
              onerror="handleDriveImgError(this)"
              alt="Thi công bảng hiệu chữ nổi chuyên nghiệp Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover opacity-35"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#091E3D]/95 via-[#0E2E5C]/85 to-[#091E3D]/65"></div>

            <!-- Vùng nội dung cách xa viền banner ở cả 4 phía (không bao giờ thiếu chữ trên điện thoại/máy tính) -->
            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 md:px-20 lg:px-28">
              <div class="grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center w-full">
                <div class="md:col-span-7 text-white text-left space-y-2 sm:space-y-3 md:space-y-4">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold drop-shadow">
                    QUẢNG CÁO THẮNG TRÍ • ĐÀ NẴNG
                  </p>
                  <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                    THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU CHUYÊN NGHIỆP
                  </h1>
                  <p class="text-[11px] sm:text-sm md:text-base text-gray-100 leading-relaxed max-w-xl drop-shadow">
                    Chữ nổi Mica, Inox vàng gương, ốp mặt dựng Alu, hộp đèn hút nổi &amp; màn hình LED sắc nét. Sản xuất trực tiếp tại xưởng — bảo hành dài hạn.
                  </p>
                  <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#bao-gia-form"
                      class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-sm font-bold shadow-md transition">
                      Nhận báo giá ngay
                    </a>
                    <a href="#dich-vu"
                      class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-sm font-semibold transition">
                      Xem danh mục
                    </a>
                  </div>
                </div>
                <!-- Khung ảnh minh họa nằm gọn bên trong banner trên máy tính -->
                <div class="hidden md:flex md:col-span-5 justify-end">
                  <div class="w-full max-w-md aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-black/20">
                    <img
                      src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w1000"
                      data-drive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                      data-label="Chữ nổi Inox 304"
                      onerror="handleDriveImgError(this)"
                      alt="Chữ nổi Inox vàng đồng 304 Thắng Trí"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="w-full h-full shrink-0 relative flex items-center justify-center overflow-hidden bg-gradient-to-br from-[#6B0F14] via-[#0E2E5C] to-[#081A36]">
            <img
              src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w1600"
              data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
              data-label="Mặt dựng Alu & Hộp đèn LED"
              onerror="handleDriveImgError(this)"
              alt="Ốp mặt dựng Alu và bảng hiệu LED Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover opacity-35"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#0B2246]/95 via-[#0E2E5C]/85 to-[#6B0F14]/70"></div>

            <!-- Vùng nội dung cách xa viền banner ở cả 4 phía -->
            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 md:px-20 lg:px-28">
              <div class="grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center w-full">
                <div class="md:col-span-7 text-white text-left space-y-2 sm:space-y-3 md:space-y-4">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold drop-shadow">
                    ƯU ĐÃI THI CÔNG TRỌN GÓI TẠI ĐÀ NẴNG
                  </p>
                  <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                    MẶT DỰNG ALU • HỘP ĐÈN LED • NEON SIGN
                  </h2>
                  <p class="text-[11px] sm:text-sm md:text-base text-gray-100 leading-relaxed max-w-xl drop-shadow">
                    Khảo sát đo đạc miễn phí tận nơi — Thiết kế 3D ấn tượng cho Spa, Quán Cafe, Showroom, Văn phòng. Hotline: 0905.653.343.
                  </p>
                  <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#du-an"
                      class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-gold hover:bg-yellow-500 text-brand-primaryDark text-[11px] sm:text-sm font-extrabold shadow-md transition">
                      Xem dự án thực tế
                    </a>
                    <a href="#bang-gia"
                      class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-sm font-semibold transition">
                      Bảng giá tham khảo
                    </a>
                  </div>
                </div>
                <div class="hidden md:flex md:col-span-5 justify-end">
                  <div class="w-full max-w-md aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-black/20">
                    <img
                      src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w1000"
                      data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                      data-label="Thi công đèn Neon Sign LED"
                      onerror="handleDriveImgError(this)"
                      alt="Thi công đèn Neon Sign LED nghệ thuật"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút chuyển trái / phải gọn gàng sát mép ngoài vùng chữ -->
        <button id="prevSlideBtn" type="button" aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- Chấm chỉ báo Slide -->
        <div class="absolute bottom-2 sm:bottom-3 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" id="dot0" aria-label="Slide 1"
            class="w-5 h-2 rounded-full bg-brand-gold transition-all"></button>
          <button type="button" onclick="goToSlide(1)" id="dot1" aria-label="Slide 2"
            class="w-2 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== THANH DANH MỤC TRANG CHỦ NHỎ GỌN ==================== -->
  <!-- Chữ danh mục nhỏ gọn, mỗi tên danh mục viết liền không bị xuống dòng giữa chừng -->
  <section class="bg-brand-soft border-b border-gray-200 py-3">
    <div class="flatsome-container">
      <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2" id="quickCategoryBar">
        <button type="button" data-cat="all"
          class="cat-tab-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-brand-primary text-white transition">
          Tất cả dịch vụ
        </button>
        <button type="button" data-cat="chu-noi"
          class="cat-tab-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
          Bảng hiệu chữ nổi
        </button>
        <button type="button" data-cat="hop-den"
          class="cat-tab-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
          Bảng hiệu hộp đèn
        </button>
        <button type="button" data-cat="led"
          class="cat-tab-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
          Đèn LED &amp; Điện tử
        </button>
        <button type="button" data-cat="mat-dung"
          class="cat-tab-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
          Mặt dựng &amp; Nội ngoại thất
        </button>
        <button type="button" data-cat="nganh-nghe"
          class="cat-tab-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
          Dịch vụ theo ngành nghề
        </button>
      </div>
    </div>
  </section>

  <!-- ==================== KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) ==================== -->
  <section id="searchResultsSection" class="hidden py-6 bg-white border-b border-gray-200">
    <div class="flatsome-container">
      <div class="flex items-center justify-between mb-4">
        <h2 class="text-sm sm:text-base font-bold text-brand-primary uppercase">
          Kết quả tìm kiếm cho: <span id="searchKeywordDisplay" class="text-brand-accent"></span>
        </h2>
        <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-gray-500 hover:text-brand-accent underline">
          Xóa tìm kiếm
        </button>
      </div>
      <div id="searchResultsGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </div>
  </section>

  <!-- ==================== DỊCH VỤ / LOẠI BẢNG HIỆU (CẤU TRÚC UXBUILDER FLATSOME) ==================== -->
  <!-- Chia thành 2 cột trên điện thoại, 4 cột trên máy tính; tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn hay thiếu chữ -->
  <main id="dich-vu" class="py-6 sm:py-8 space-y-8 sm:space-y-10 bg-white">
    <!-- Các nhóm danh mục sản phẩm sẽ được render tự động từ dữ liệu chuẩn bên dưới -->
    <div id="serviceSectionsContainer" class="flatsome-container space-y-8 sm:space-y-10"></div>
  </main>

  <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
  <section id="du-an" class="py-8 sm:py-10 bg-brand-soft border-t border-b border-gray-200">
    <div class="flatsome-container">
      <div class="section-title-flatsome">
        <h2 class="text-sm sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
          DỰ ÁN ĐÃ LÀM TIÊU BIỂU
        </h2>
        <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
          Đặt thi công →
        </a>
      </div>

      <!-- Grid 2 cột trên điện thoại, 4 cột trên máy tính -->
      <div id="projectsGrid" class="grid grid-cols-2 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </div>
  </section>

  <!-- ==================== GIỚI THIỆU CÔNG TY ==================== -->
  <section id="gioi-thieu" class="py-8 sm:py-10 bg-white">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-brand-soft rounded-xl p-4 sm:p-6 md:p-8 border border-gray-200">
        <div class="lg:col-span-5">
          <div class="aspect-[16/10] rounded-xl overflow-hidden shadow-md bg-white border border-gray-200">
            <img
              src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w1000"
              data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
              data-label="Quảng Cáo Thắng Trí Đà Nẵng"
              onerror="handleDriveImgError(this)"
              alt="Công trình thực tế Công ty TNHH Dịch Vụ In Quảng Cáo Thắng Trí"
              class="w-full h-full object-cover"
            />
          </div>
        </div>
        <div class="lg:col-span-7 space-y-3">
          <p class="text-xs font-bold text-brand-accent uppercase tracking-wider">GIỚI THIỆU VỀ CHÚNG TÔI</p>
          <h2 class="text-lg sm:text-2xl font-extrabold text-brand-primary leading-snug">
            CÔNG TY TNHH DỊCH VỤ IN QUẢNG CÁO THẮNG TRÍ
          </h2>
          <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
            Tọa lạc tại <strong>249 Nguyễn Tri Phương, Phường Thanh Khê, TP Đà Nẵng</strong>, Công ty TNHH Dịch Vụ In Quảng Cáo Thắng Trí là đơn vị giàu kinh nghiệm trong lĩnh vực thiết kế, gia công và thi công trọn gói bảng hiệu quảng cáo, chữ nổi Mica – Inox – Alu, hộp đèn siêu mỏng, LED ma trận, Neon Sign và ốp mặt dựng Aluminium.
          </p>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-1">
            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-accent">10+ Năm</div>
              <div class="text-[11px] text-gray-600 mt-0.5">Kinh nghiệm thi công</div>
            </div>
            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">500+</div>
              <div class="text-[11px] text-gray-600 mt-0.5">Công trình Đà Nẵng</div>
            </div>
            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-accent">100%</div>
              <div class="text-[11px] text-gray-600 mt-0.5">Gia công tại xưởng</div>
            </div>
            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">12-24 Tháng</div>
              <div class="text-[11px] text-gray-600 mt-0.5">Bảo hành chu đáo</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME ==================== -->
  <section id="bang-gia" class="py-8 sm:py-10 bg-brand-soft border-t border-gray-200">
    <div class="flatsome-container">
      <div class="section-title-flatsome">
        <h2 class="text-sm sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
          BẢNG GIÁ THI CÔNG THAM KHẢO
        </h2>
        <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
          Báo giá theo kích thước →
        </a>
      </div>

      <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse min-w-[540px]">
            <thead>
              <tr class="bg-brand-primary text-white text-xs uppercase">
                <th class="py-3 px-4 font-bold">Hạng mục thi công</th>
                <th class="py-3 px-4 font-bold">Quy cách tiêu chuẩn</th>
                <th class="py-3 px-4 font-bold text-right">Đơn giá tham khảo</th>
                <th class="py-3 px-4 font-bold text-center">Tư vấn</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200 text-xs sm:text-sm">
              <tr class="hover:bg-brand-soft transition">
                <td class="py-3 px-4 font-semibold text-brand-primary">Ốp mặt dựng Alu (Aluminium)</td>
                <td class="py-3 px-4 text-gray-600">Khung sắt mạ kẽm, tấm Alu Alcorest / Triều Chen 3mm</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">580.000₫ – 850.000₫/m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Ốp mặt dựng Alu (Aluminium)')" class="px-3 py-1 rounded bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-soft transition">
                <td class="py-3 px-4 font-semibold text-brand-primary">Chữ nổi Mica (có đèn / không đèn)</td>
                <td class="py-3 px-4 text-gray-600">Mica Đài Loan 2-3mm, uốn nổi chân, LED Hàn Quốc</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">950.000₫ – 1.450.000₫/m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Chữ nổi Mica')" class="px-3 py-1 rounded bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-soft transition">
                <td class="py-3 px-4 font-semibold text-brand-primary">Chữ nổi Inox 304 (vàng gương, trắng xước)</td>
                <td class="py-3 px-4 text-gray-600">Inox 304 không gỉ, uốn hông nổi 3D, tùy chọn hắt sáng chân</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">2.800.000₫ – 3.900.000₫/m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Chữ nổi Inox 304')" class="px-3 py-1 rounded bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-soft transition">
                <td class="py-3 px-4 font-semibold text-brand-primary">Hộp đèn Mica hút nổi &amp; Hộp đèn Hiflex</td>
                <td class="py-3 px-4 text-gray-600">Khung nhôm định hình, in UV/bạt 3M sắc nét, LED siêu sáng</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">650.000₫ – 1.250.000₫/bộ</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Hộp đèn quảng cáo')" class="px-3 py-1 rounded bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition">Báo giá</button>
                </td>
              </tr>
              <tr class="hover:bg-brand-soft transition">
                <td class="py-3 px-4 font-semibold text-brand-primary">Bảng hiệu LED ma trận / Neon Sign / Màn hình LED</td>
                <td class="py-3 px-4 text-gray-600">Module LED chính hãng, nguồn chống nước ngoài trời</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.100.000₫ – 12.500.000₫/m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Bảng hiệu đèn LED & Điện tử')" class="px-3 py-1 rounded bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition">Báo giá</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="px-4 py-2.5 bg-gray-50 text-[11px] sm:text-xs text-gray-500 border-t border-gray-200">
          * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, độ cao lắp đặt và chất liệu cụ thể. Liên hệ Hotline <strong>0905.653.343</strong> để khảo sát và nhận báo giá chính xác nhất.
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
  <section id="tin-tuc" class="py-8 sm:py-10 bg-white border-t border-gray-200">
    <div class="flatsome-container">
      <div class="section-title-flatsome">
        <h2 class="text-sm sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
          TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU
        </h2>
        <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Cập nhật kiến thức ngành in ấn – quảng cáo</span>
      </div>

      <!-- Grid 2 cột trên điện thoại, 4 cột trên máy tính -->
      <div id="articlesGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </div>
  </section>

  <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
  <section id="bao-gia-form" class="py-8 sm:py-10 bg-brand-primary text-white">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
        <div class="lg:col-span-5 space-y-3">
          <p class="text-xs font-bold uppercase tracking-widest text-brand-gold">HỖ TRỢ NHANH TRONG 15 PHÚT</p>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold leading-tight">
            GỬI YÊU CẦU &amp; NHẬN BÁO GIÁ MIỄN PHÍ
          </h2>
          <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
            Để lại thông tin hạng mục bảng hiệu bạn cần thi công. Kỹ thuật viên của <strong>Quảng Cáo Thắng Trí</strong> sẽ liên hệ tư vấn chất liệu tối ưu chi phí và hẹn lịch đo đạc tận nơi tại Đà Nẵng.
          </p>
          <ul class="space-y-2 text-xs sm:text-sm text-blue-100 pt-1">
            <li class="flex items-center gap-2">
              <span class="w-5 h-5 rounded-full bg-brand-gold text-brand-primaryDark flex items-center justify-center text-xs font-bold shrink-0">✓</span>
              <span>Khảo sát &amp; tư vấn thiết kế hoàn toàn miễn phí</span>
            </li>
            <li class="flex items-center gap-2">
              <span class="w-5 h-5 rounded-full bg-brand-gold text-brand-primaryDark flex items-center justify-center text-xs font-bold shrink-0">✓</span>
              <span>Báo giá trực tiếp tại xưởng — không qua trung gian</span>
            </li>
            <li class="flex items-center gap-2">
              <span class="w-5 h-5 rounded-full bg-brand-gold text-brand-primaryDark flex items-center justify-center text-xs font-bold shrink-0">✓</span>
              <span>Thi công đúng tiến độ, bảo hành điện &amp; kết cấu rõ ràng</span>
            </li>
          </ul>
        </div>

        <div class="lg:col-span-7">
          <form id="quoteRequestForm" class="bg-white text-gray-800 rounded-xl p-4 sm:p-6 shadow-xl space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                  class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                <input id="qPhone" type="tel" required placeholder="VD: 0905.xxx.xxx"
                  class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                <select id="qService"
                  class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                  <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                  <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / LED vẫy)</option>
                  <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                  <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường">Ốp mặt dựng Alu / Vách CNC / Tranh 3D</option>
                  <option value="Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)">Bảng hiệu Spa / Cafe / Shop / Công ty</option>
                </select>
              </div>
              <div>
                <label for="qSize" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến (nếu có)</label>
                <input id="qSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m"
                  class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
            </div>
            <div>
              <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Yêu cầu chi tiết &amp; địa điểm lắp đặt</label>
              <textarea id="qNote" rows="3" placeholder="Mô tả nội dung bảng hiệu, địa chỉ thi công tại Đà Nẵng..."
                class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
            </div>
            <button type="submit"
              class="w-full py-2.5 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm uppercase tracking-wide shadow-md transition">
              Gửi yêu cầu báo giá ngay
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ ==================== -->
  <section id="lien-he" class="py-8 sm:py-10 bg-brand-soft border-t border-gray-200">
    <div class="flatsome-container">
      <div class="section-title-flatsome">
        <h2 class="text-sm sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
          BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE FACEBOOK
        </h2>
        <span class="text-[11px] sm:text-xs font-semibold text-brand-accent hidden sm:inline">249 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng</span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- BẢN ĐỒ GOOGLE MAP TRỰC QUAN -->
        <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 py-3 border-b border-gray-100 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Vị trí trên Google Maps</h3>
              <p class="text-[11px] sm:text-xs text-gray-600">249 Nguyễn Tri Phương, Phường Thanh Khê, TP Đà Nẵng</p>
            </div>
            <a href="https://www.google.com/maps/search/?api=1&query=249+Nguy%E1%BB%85n+Tri+Ph%C6%B0%C6%A1ng,+Ph%C6%B0%E1%BB%9Dng+Thanh+Kh%C3%AA,+TP+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank" rel="noopener noreferrer"
              class="px-3 py-1.5 rounded-lg bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition whitespace-nowrap">
              Mở Google Maps →
            </a>
          </div>
          <div class="w-full h-[280px] sm:h-[340px] bg-gray-100 relative">
            <iframe
              title="Bản đồ Công ty TNHH Dịch Vụ In Quảng Cáo Thắng Trí - 249 Nguyễn Tri Phương, Đà Nẵng"
              src="https://maps.google.com/maps?q=249%20Nguy%E1%BB%85n%20Tri%20Ph%C6%B0%C6%A1ng,%20Thanh%20Kh%C3%AA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
        </div>

        <!-- FANPAGE FACEBOOK NGOÀI TRANG CHỦ -->
        <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
            <div class="flex items-center gap-2">
              <span class="w-6 h-6 rounded-full bg-[#1877F2] text-white flex items-center justify-center font-bold text-xs">f</span>
              <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Fanpage Facebook Chính Thức</h3>
            </div>
            <span class="text-[11px] text-green-600 font-semibold">● Đang hoạt động</span>
          </div>

          <!-- Thẻ Fanpage trực quan kiểu Facebook Page Plugin (luôn hiển thị sắc nét) -->
          <div class="p-4 flex-1 flex flex-col justify-between gap-4">
            <div class="rounded-xl overflow-hidden border border-gray-200 bg-white">
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-32 sm:h-36 bg-brand-primary overflow-hidden">
                <img
                  src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w800"
                  data-drive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                  data-label="Quảng Cáo Thắng Trí"
                  onerror="handleDriveImgError(this)"
                  alt="Ảnh bìa Fanpage Quảng Cáo Thắng Trí"
                  class="w-full h-full object-cover opacity-80"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                <div class="absolute bottom-3 left-3 right-3 flex items-end gap-3">
                  <div class="w-14 h-14 rounded-lg bg-white p-1 shadow-md border border-gray-200 shrink-0 flex items-center justify-center">
                    <img
                      src="https://drive.google.com/thumbnail?id=1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e&sz=w256"
                      data-drive-id="1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e"
                      data-label="TT"
                      onerror="handleDriveImgError(this)"
                      alt="Avatar Fanpage Quảng Cáo Thắng Trí"
                      class="w-full h-full object-contain"
                    />
                  </div>
                  <div class="text-white min-w-0">
                    <div class="font-bold text-sm leading-tight truncate">Quảng Cáo Thắng Trí - Đà Nẵng</div>
                    <div class="text-[11px] text-gray-200">In ấn &amp; Thi công Bảng hiệu quảng cáo</div>
                  </div>
                </div>
              </div>

              <!-- Tương tác Fanpage -->
              <div class="p-3 bg-gray-50 flex items-center justify-between gap-2 border-t border-gray-200">
                <button type="button" id="likeFanpageBtn" onclick="toggleFanpageLike()"
                  class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition">
                  <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M14 9V5a3 3 0 00-3-3l-4 9v11h11.28a2 2 0 002-1.7l1.38-9a2 2 0 00-2-2.3H14zM7 22H4a2 2 0 01-2-2v-7a2 2 0 012-2h3" />
                  </svg>
                  <span id="likeFanpageText">Thích Trang</span>
                </button>
                <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Th%E1%BA%AFng%20Tr%C3%AD%20%C4%90%C3%A0%20N%E1%BA%B5ng"
                  target="_blank" rel="noopener noreferrer"
                  class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-white hover:bg-gray-100 text-gray-700 border border-gray-300 text-xs font-semibold transition">
                  Xem trên Facebook →
                </a>
              </div>
            </div>

            <!-- Thông tin liên hệ nhanh ngay dưới Fanpage -->
            <div class="space-y-1.5 text-xs text-gray-600 bg-brand-soft p-3.5 rounded-xl border border-gray-200">
              <p class="font-bold text-brand-primary text-xs sm:text-sm">CÔNG TY TNHH DỊCH VỤ IN QUẢNG CÁO THẮNG TRÍ</p>
              <p><strong>MST:</strong> 0401349292</p>
              <p><strong>Địa chỉ:</strong> 249 Nguyễn Tri Phương, Phường Thanh Khê, TP Đà Nẵng</p>
              <p><strong>Hotline / Zalo:</strong> <a href="tel:0905653343" class="font-bold text-brand-accent hover:underline">0905.653.343</a></p>
              <p><strong>Website:</strong> <a href="https://quangcaothangtri.com" class="font-semibold text-brand-primary hover:underline">quangcaothangtri.com</a></p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-primaryDark text-gray-300 pt-10 pb-6 border-t-4 border-brand-accent">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="inline-flex items-center gap-2 bg-white px-2.5 py-1.5 rounded-lg">
            <img
              src="https://drive.google.com/thumbnail?id=1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e&sz=w300"
              data-drive-id="1BTpZBgxCkVHE8HZ6Z2_KI-Oz558BeF4e"
              data-label="THẮNG TRÍ"
              onerror="handleDriveImgError(this)"
              alt="Logo Quảng Cáo Thắng Trí"
              class="h-8 w-auto object-contain"
            />
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-white uppercase leading-snug">
            CÔNG TY TNHH DỊCH VỤ IN QUẢNG CÁO THẮNG TRÍ
          </h3>
          <p class="text-xs leading-relaxed text-gray-300">
            Chuyên thiết kế, gia công và thi công bảng hiệu quảng cáo, chữ nổi Mica – Inox – Alu, hộp đèn, đèn LED và mặt dựng Aluminium uy tín hàng đầu tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-1.5 border-b border-white/15">
            Dịch vụ bảng hiệu
          </h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#sec-chu-noi" class="hover:text-brand-gold transition">Bảng hiệu chữ nổi Mica / Inox / Alu</a></li>
            <li><a href="#sec-hop-den" class="hover:text-brand-gold transition">Bảng hiệu hộp đèn Hiflex / Hút nổi</a></li>
            <li><a href="#sec-led" class="hover:text-brand-gold transition">Bảng hiệu LED ma trận &amp; Neon Sign</a></li>
            <li><a href="#sec-mat-dung" class="hover:text-brand-gold transition">Ốp mặt dựng Alu &amp; Vách ngăn CNC</a></li>
            <li><a href="#sec-nganh-nghe" class="hover:text-brand-gold transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-1.5 border-b border-white/15">
            Thông tin nhanh
          </h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-brand-gold transition">Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-brand-gold transition">Dự án đã thi công</a></li>
            <li><a href="#bang-gia" class="hover:text-brand-gold transition">Bảng giá tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-brand-gold transition">Tin tức &amp; Tư vấn bảng hiệu</a></li>
            <li><a href="#bao-gia-form" class="hover:text-brand-gold transition">Gửi yêu cầu báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-1.5 border-b border-white/15">
            Liên hệ trực tiếp
          </h4>
          <ul class="space-y-2 text-xs">
            <li><strong>Địa chỉ:</strong> 249 Nguyễn Tri Phương, Phường Thanh Khê, TP Đà Nẵng</li>
            <li><strong>Hotline / Zalo:</strong> <a href="tel:0905653343" class="text-brand-gold font-bold hover:underline">0905.653.343</a></li>
            <li><strong>Website:</strong> quangcaothangtri.com</li>
            <li><strong>Giờ làm việc:</strong> Thứ 2 – Thứ 7 (07:30 – 17:30)</li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400 text-center sm:text-left">
        <p>© 2026 CÔNG TY TNHH DỊCH VỤ IN QUẢNG CÁO THẮNG TRÍ (quangcaothangtri.com). All rights reserved.</p>
        <p>Địa chỉ: 249 Nguyễn Tri Phương, P. Thanh Khê, TP Đà Nẵng</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Tương thích gọn gàng trên cả máy tính và điện thoại, không che nội dung hay tràn viền -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Zalo -->
    <a href="https://zalo.me/0905653343" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0905.653.343"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2 shadow-lg transition">
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold pr-1 whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Facebook -->
    <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Th%E1%BA%AFng%20Tr%C3%AD%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Quảng Cáo Thắng Trí"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2 shadow-lg transition">
      <svg class="w-6 h-6 shrink-0" fill="currentColor" viewBox="0 0 24 24">
        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" />
      </svg>
      <span class="hidden sm:inline text-xs font-bold pr-1 whitespace-nowrap">Facebook</span>
    </a>

    <!-- Hotline -->
    <a href="tel:0905653343" aria-label="Gọi Hotline 0905.653.343"
      class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition">
      <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="hidden sm:inline text-xs font-extrabold whitespace-nowrap">0905.653.343</span>
    </a>
  </div>

  <!-- ==================== MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT ==================== -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-4">
    <div class="bg-white rounded-xl shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto relative">
      <button type="button" onclick="closeDetailModal()" aria-label="Đóng"
        class="sticky top-2 float-right mr-2 mt-2 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-accent hover:text-white flex items-center justify-center transition">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
      <div id="detailModalContent" class="p-4 sm:p-6 clear-both"></div>
    </div>
  </div>

  <!-- ==================== DRAWER GIỎ HÀNG CHUẨN FLATSOME ==================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden">
    <div id="cartDrawer" class="ml-auto w-[90%] max-w-sm h-full bg-white shadow-2xl flex flex-col">
      <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
        <h3 class="text-sm font-bold uppercase">Giỏ hàng &amp; Dự toán</h3>
        <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1 rounded hover:bg-white/15">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
      <div class="p-4 border-t border-gray-200 bg-brand-soft space-y-3">
        <div class="flex items-center justify-between text-sm font-bold">
          <span>Tạm tính:</span>
          <span id="cartTotalDisplay" class="text-brand-accent text-base">0₫</span>
        </div>
        <button type="button" onclick="checkoutToQuote()"
          class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs uppercase transition">
          Gửi danh sách nhận báo giá
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toastBox" class="fixed top-16 right-3 z-50 max-w-xs bg-brand-primary text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-xl border-l-4 border-brand-gold hidden transition-all"></div>

  <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
  <script>
    /**
     * Hàm xử lý fallback thông minh cho hình ảnh Google Drive
     * Thử tải qua thumbnail -> lh3.googleusercontent -> placeholder nếu ảnh bị chặn quyền truy cập
     */
    function handleDriveImgError(img) {
      const attempt = parseInt(img.dataset.attempt || '0', 10);
      const driveId = img.dataset.driveId || '';
      const label = img.dataset.label || 'Quảng Cáo Thắng Trí';

      if (attempt === 0 && driveId) {
        img.dataset.attempt = '1';
        img.src = 'https://lh3.googleusercontent.com/d/' + driveId + '=w1000';
      } else if (attempt === 1) {
        img.dataset.attempt = '2';
        img.src = 'https://placehold.co/600x450/0E2E5C/FFFFFF?text=' + encodeURIComponent(label);
      }
    }

    /**
     * Tạo URL ảnh Google Drive chuẩn
     */
    function getDriveImgUrl(id, size = 'w800') {
      return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
    }

    /**
     * Định dạng tiền tệ VNĐ chuẩn Flatsome
     */
    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + '₫';
    }

    /* ==================== DỮ LIỆU DANH MỤC & SẢN PHẨM THỰC TẾ ==================== */
    const SERVICE_GROUPS = [
      {
        id: 'chu-noi',
        sectionId: 'sec-chu-noi',
        title: 'BẢNG HIỆU CHỮ NỔI',
        items: [
          {
            id: 'cn-1',
            subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            originalPrice: 1450000,
            salePrice: 1190000,
            unit: '/m²',
            discount: 18,
            desc: 'Mặt chữ Mica Đài Loan màu vàng xuyên sáng sắc nét, uốn viền Inox 304 vàng gương sang trọng, tích hợp LED module siêu sáng, bền đẹp ngoài trời.'
          },
          {
            id: 'cn-2',
            subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
            name: 'Chữ nổi inox vàng đồng 304',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            originalPrice: 3400000,
            salePrice: 2890000,
            unit: '/m²',
            discount: 15,
            desc: 'Gia công từ Inox 304 cao cấp chống oxy hóa, bề mặt vàng đồng bóng gương tinh xảo, thích hợp cho mặt tiền công ty, showroom, khách sạn.'
          },
          {
            id: 'cn-3',
            subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            originalPrice: 1650000,
            salePrice: 1380000,
            unit: '/m²',
            discount: 16,
            desc: 'Chữ nổi tôn mạ kẽm sơn tĩnh điện chịu lực cao, không cong vênh trước nắng gió miền Trung, lý tưởng cho bảng hiệu khổ lớn nhà xưởng, tòa nhà.'
          },
          {
            id: 'cn-4',
            subCategory: 'Chữ nổi Alu',
            name: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            originalPrice: 1150000,
            salePrice: 950000,
            unit: '/m²',
            discount: 17,
            desc: 'Cắt CNC tấm Aluminium độ bền cao, trọng lượng nhẹ, màu sắc đa dạng, tối ưu chi phí thi công bảng hiệu cửa hàng và văn phòng.'
          }
        ]
      },
      {
        id: 'hop-den',
        sectionId: 'sec-hop-den',
        title: 'BẢNG HIỆU HỘP ĐÈN',
        items: [
          {
            id: 'hd-1',
            subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
            name: 'Hộp đèn in bạt Hiflex',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            originalPrice: 780000,
            salePrice: 650000,
            unit: '/m²',
            discount: 17,
            desc: 'Khung sắt vuông mạ kẽm chắc chắn, căng bạt Hiflex xuyên sáng in mực dầu sắc nét, viền nhôm định hình thẩm mỹ, giá thành tiết kiệm.'
          },
          {
            id: 'hd-2',
            subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            originalPrice: 1200000,
            salePrice: 980000,
            unit: '/bộ',
            discount: 18,
            desc: 'Hộp đèn 2 mặt hút nổi Mica Đài Loan 40x60cm, khung nhôm sơn tĩnh điện kèm chân sắt treo tường, in UV trực tiếp sắc nét, nổi bật ban đêm.'
          },
          {
            id: 'hd-3',
            subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
            name: 'Hộp đèn siêu mỏng',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            originalPrice: 1550000,
            salePrice: 1290000,
            unit: '/bộ',
            discount: 17,
            desc: 'Thiết kế mỏng tinh tế nắp bật hoặc nam châm dễ thay tranh backlit film, ánh sáng LED dẫn sáng đồng đều, dùng cho menu quán trà sữa, spa, thang máy.'
          },
          {
            id: 'hd-4',
            subCategory: 'Hộp đèn LED vẫy',
            name: 'Hộp Đèn LED Vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            originalPrice: 1800000,
            salePrice: 1490000,
            unit: '/bộ',
            discount: 17,
            desc: 'Hộp đèn LED vẫy 2 mặt hiệu ứng nhấp nháy thu hút khách hàng từ xa, sử dụng bóng LED đúc chống nước tuổi thọ cao, tiết kiệm điện năng.'
          }
        ]
      },
      {
        id: 'led',
        sectionId: 'sec-led',
        title: 'BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ',
        items: [
          {
            id: 'led-1',
            subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
            name: 'Biển LED ma trận',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            originalPrice: 2800000,
            salePrice: 2350000,
            unit: '/m²',
            discount: 16,
            desc: 'Biển LED ma trận P10 chạy chữ 1 màu, 3 màu hoặc full color, dễ dàng thay đổi nội dung quảng cáo bằng điện thoại qua WiFi.'
          },
          {
            id: 'led-2',
            subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
            name: 'Thi công đèn Neon Sign LED',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            originalPrice: 1350000,
            salePrice: 1090000,
            unit: '/bộ',
            discount: 19,
            desc: 'Uốn chữ nghệ thuật bằng dây LED Neon Silicon dẻo 12V an toàn, không sinh nhiệt, gắn trên nền Mica trong suốt cực kỳ bắt mắt cho quán cafe, bar, studio.'
          },
          {
            id: 'led-3',
            subCategory: 'Màn hình LED quảng cáo',
            name: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            originalPrice: 13500000,
            salePrice: 11800000,
            unit: '/m²',
            discount: 13,
            desc: 'Thi công màn hình LED P3, P4, P5 trong nhà và ngoài trời độ sáng cao, trình chiếu video quảng cáo sống động cho trung tâm thương mại, hội trường.'
          }
        ]
      },
      {
        id: 'mat-dung',
        sectionId: 'sec-mat-dung',
        title: 'MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT',
        items: [
          {
            id: 'md-1',
            subCategory: 'Ốp mặt dựng Alu (Aluminium)',
            name: 'Thi công tấm Alu',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            originalPrice: 750000,
            salePrice: 620000,
            unit: '/m²',
            discount: 17,
            desc: 'Thi công ốp mặt dựng tấm Alu ngoài trời, khung sắt hàn kết cấu vững chắc, xử lý ron silicon chống thấm gọn đẹp, nâng tầm diện mạo mặt tiền.'
          },
          {
            id: 'md-2',
            subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
            name: 'Vách ngăn CNC',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            originalPrice: 1450000,
            salePrice: 1180000,
            unit: '/m²',
            discount: 19,
            desc: 'Cắt hoa văn CNC sắc nét trên gỗ MDF, tấm PVC Foam, Formex hoặc Alu, trang trí phòng khách, spa, văn phòng hiện đại và tinh tế.'
          },
          {
            id: 'md-3',
            subCategory: 'Tranh dán tường, decal kính văn phòng',
            name: 'Tranh Dán Tường 3D',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            originalPrice: 320000,
            salePrice: 250000,
            unit: '/m²',
            discount: 22,
            desc: 'In UV tranh dán tường 3D vải lụa cao cấp không phai màu và dán decal mờ cắt logo kính văn phòng chuyên nghiệp.'
          }
        ]
      },
      {
        id: 'nganh-nghe',
        sectionId: 'sec-nganh-nghe',
        title: 'DỊCH VỤ THEO NGÀNH NGHỀ',
        items: [
          {
            id: 'nn-1',
            subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
            name: 'Bảng Quảng Cáo Spa',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            originalPrice: 6800000,
            salePrice: 5600000,
            unit: '/trọn gói',
            discount: 18,
            desc: 'Thiết kế bảng hiệu Spa & Thẩm mỹ viện sang trọng với chữ nổi Inox vàng gương hắt sáng chân trên nền Alu hoặc lam sóng đẳng cấp.'
          },
          {
            id: 'nn-2',
            subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
            name: 'Bảng hiệu Quán Cafe',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            originalPrice: 4900000,
            salePrice: 3990000,
            unit: '/trọn gói',
            discount: 19,
            desc: 'Bảng hiệu Quán Cafe, Trà sữa, Nhà hàng phong cách trẻ trung, kết hợp chữ nổi đèn LED ấm, hộp đèn hút nổi và bảng vẫy thu hút khách.'
          },
          {
            id: 'nn-3',
            subCategory: 'Bảng hiệu Shop thời trang / Showroom',
            name: 'Bảng hiệu Shop thời trang',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            originalPrice: 5500000,
            salePrice: 4590000,
            unit: '/trọn gói',
            discount: 17,
            desc: 'Thi công bảng hiệu Shop thời trang, Showroom hiện đại, màu sắc chuẩn nhận diện thương hiệu giúp nổi bật giữa phố mua sắm.'
          },
          {
            id: 'nn-4',
            subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
            name: 'Bảng hiệu Công ty',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            originalPrice: 3800000,
            salePrice: 3150000,
            unit: '/trọn gói',
            discount: 17,
            desc: 'Bảng hiệu Công ty, bảng tên Inox ăn mòn, backdrop quầy lễ tân văn phòng và bảng khổ lớn cho nhà xưởng đạt chuẩn thẩm mỹ & độ bền.'
          }
        ]
      }
    ];

    /* ==================== DỮ LIỆU DỰ ÁN ĐÃ LÀM ==================== */
    const PROJECTS_DATA = [
      {
        id: 'prj-1',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        location: 'TP. Đà Nẵng',
        desc: 'Thi công trọn gói mặt dựng Alu kết hợp chữ nổi Mica gắn LED siêu sáng cho thương hiệu Quán sữa chua cô Tây, nổi bật cả ngày lẫn đêm.'
      },
      {
        id: 'prj-2',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        location: 'TP. Đà Nẵng',
        desc: 'Gia công & lắp đặt hệ thống bảng hiệu hộp đèn, biển vẫy chỉn chu theo đúng bộ nhận diện thương hiệu tiêu chuẩn Hàn Quốc.'
      },
      {
        id: 'prj-3',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        location: 'TP. Đà Nẵng',
        desc: 'Thiết kế và thi công vách Backdrop quầy lễ tân kết hợp logo chữ nổi sang trọng, tạo ấn tượng chuyên nghiệp ngay từ cái nhìn đầu tiên.'
      },
      {
        id: 'prj-4',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        location: 'TP. Đà Nẵng',
        desc: 'Chế tác chữ nổi nghệ thuật uốn tinh xảo kết hợp ánh sáng Neon Sign nổi bật, tạo điểm nhấn trang trí ấn tượng cho không gian kinh doanh.'
      }
    ];

    /* ==================== DỮ LIỆU BÀI VIẾT TRANG CHỦ ==================== */
    const ARTICLES_DATA = [
      {
        id: 'art-1',
        title: 'Kinh nghiệm chọn chữ nổi Mica hay Inox 304 cho mặt tiền tại Đà Nẵng',
        date: '18/12/2026',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh độ bền chịu gió biển, khả năng xuyên sáng và chi phí giữa chữ nổi Mica viền Inox và Inox 304 nguyên khối.',
        content: 'Với khí hậu ven biển như Đà Nẵng, việc lựa chọn vật liệu làm chữ nổi rất quan trọng. Chữ nổi Inox 304 có khả năng chống gỉ sét vượt trội và mang lại vẻ sang trọng cho showroom, spa, văn phòng. Trong khi đó, chữ nổi Mica Đài Loan kết hợp viền Inox vàng gương lại tối ưu ánh sáng LED ban đêm, màu sắc đa dạng và chi phí hợp lý hơn.'
      },
      {
        id: 'art-2',
        title: 'Báo giá ốp mặt dựng Alu mới nhất & quy trình thi công chuẩn kỹ thuật',
        date: '12/12/2026',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Tìm hiểu độ dày tấm Alu ngoài trời PVDF, kết cấu khung sắt mạ kẽm và cách tính diện tích m² chuẩn xác.',
        content: 'Ốp mặt dựng Alu là giải pháp cải tạo mặt tiền nhanh chóng, hiện đại và bền đẹp từ 7–10 năm. Khi thi công ngoài trời tại Đà Nẵng, Quảng Cáo Thắng Trí khuyến nghị sử dụng tấm Alu độ dày 3mm – lớp nhôm 0.21mm trở lên kết hợp khung sắt hộp mạ kẽm chống gỉ, đảm bảo an toàn trong mùa mưa bão.'
      },
      {
        id: 'art-3',
        title: 'Xu hướng hộp đèn Mica hút nổi & LED vẫy thu hút khách hàng ban đêm',
        date: '05/12/2026',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        excerpt: 'Vì sao các quán cafe, trà sữa và tiệm spa tại tuyến phố đông đúc không thể thiếu hộp đèn hút nổi 2 mặt?',
        content: 'Hộp đèn Mica hút nổi 40x60cm hoặc dạng tròn giúp người đi đường dễ dàng nhìn thấy thương hiệu từ hai hướng di chuyển. Với chi phí chỉ từ chưa đến 1 triệu đồng, đây là hạng mục quảng cáo mang lại hiệu quả thu hút khách vãng lai cực cao.'
      },
      {
        id: 'art-4',
        title: '5 lưu ý quan trọng khi thiết kế bảng hiệu Quán Cafe & Shop thời trang',
        date: '28/11/2026',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        excerpt: 'Từ phối màu nhận diện, kích thước font chữ đến bố trí ánh sáng LED hắt chân để bảng hiệu đẹp và dễ đọc từ xa.',
        content: 'Một bảng hiệu đẹp không cần quá nhiều chữ. Hãy tập trung vào tên thương hiệu nổi bật, màu sắc tương phản tốt với nền tường và sử dụng ánh sáng đèn LED phù hợp phong cách quán (ánh sáng vàng ấm cho quán cafe, ánh sáng trắng sang trọng cho shop thời trang hoặc spa).'
      }
    ];

    /* ==================== TRẠNG THÁI ỨNG DỤNG ==================== */
    let activeCategory = 'all';
    let cartItems = [];
    let currentSlide = 0;
    let sliderTimer = null;

    /* ==================== RENDER CARD SẢN PHẨM CHUẨN FLATSOME ==================== */
    function createProductCardHTML(item) {
      return `
        <article class="group bg-white rounded-lg border border-gray-200 hover:border-brand-primary/50 hover:shadow-md transition overflow-hidden flex flex-col">
          <div class="relative aspect-[4/3] bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductModal('${item.id}')">
            <!-- Badge % giảm giá chuẩn Flatsome ở góc trái bên trên -->
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img
              src="${getDriveImgUrl(item.driveId, 'w600')}"
              data-drive-id="${item.driveId}"
              data-label="${item.name}"
              onerror="handleDriveImgError(this)"
              alt="${item.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>

          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-1.5">
            <div>
              <p class="text-[10px] sm:text-[11px] text-gray-500 leading-tight mb-1 break-words">
                ${item.subCategory}
              </p>
              <!-- Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không bị cắt/thiếu chữ -->
              <h3 onclick="openProductModal('${item.id}')"
                class="text-[12px] sm:text-[13px] font-semibold text-gray-800 hover:text-brand-accent leading-snug cursor-pointer break-words">
                ${item.name}
              </h3>
            </div>

            <div class="pt-1 space-y-2">
              <!-- Giá gốc & giá giảm chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <span class="text-[10.5px] sm:text-xs text-gray-400 line-through">
                  ${formatVND(item.originalPrice)}
                </span>
                <span class="text-[12.5px] sm:text-sm font-bold text-brand-accent">
                  ${formatVND(item.salePrice)}<span class="text-[10px] font-medium text-gray-500">${item.unit}</span>
                </span>
              </div>

              <div class="flex items-center gap-1.5">
                <button type="button" onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded-md bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition text-center">
                  Thêm giỏ hàng
                </button>
                <button type="button" onclick="openProductModal('${item.id}')"
                  class="py-1.5 px-2 rounded-md bg-gray-100 hover:bg-gray-200 text-gray-700 text-[11px] font-semibold transition">
                  Xem
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /* ==================== RENDER CÁC NHÓM DỊCH VỤ / BẢNG HIỆU ==================== */
    function renderServiceSections() {
      const container = document.getElementById('serviceSectionsContainer');
      const groupsToRender = activeCategory === 'all'
        ? SERVICE_GROUPS
        : SERVICE_GROUPS.filter(g => g.id === activeCategory);

      container.innerHTML = groupsToRender.map(group => `
        <section id="${group.sectionId}" class="scroll-mt-28">
          <div class="section-title-flatsome">
            <h2 class="text-sm sm:text-base md:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
              ${group.title}
            </h2>
            <a href="#bao-gia-form" onclick="prefillQuote('${group.title}')"
              class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap shrink-0">
              Nhận báo giá →
            </a>
          </div>
          <!-- 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
          <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
            ${group.items.map(createProductCardHTML).join('')}
          </div>
        </section>
      `).join('');
    }

    /* ==================== RENDER DỰ ÁN ĐÃ LÀM ==================== */
    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      grid.innerHTML = PROJECTS_DATA.map(prj => `
        <article onclick="openProjectModal('${prj.id}')"
          class="group bg-white rounded-lg border border-gray-200 hover:border-brand-primary/50 hover:shadow-md transition overflow-hidden cursor-pointer flex flex-col">
          <div class="aspect-[4/3] bg-gray-100 overflow-hidden">
            <img
              src="${getDriveImgUrl(prj.driveId, 'w600')}"
              data-drive-id="${prj.driveId}"
              data-label="${prj.name}"
              onerror="handleDriveImgError(this)"
              alt="${prj.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] text-brand-accent font-medium leading-tight mb-1 break-words">${prj.category}</p>
              <h3 class="text-[12px] sm:text-[13.5px] font-bold text-gray-800 group-hover:text-brand-primary leading-snug break-words">
                ${prj.name}
              </h3>
            </div>
            <p class="text-[10.5px] text-gray-500 mt-2">Thi công tại ${prj.location}</p>
          </div>
        </article>
      `).join('');
    }

    /* ==================== RENDER BÀI VIẾT TRANG CHỦ ==================== */
    function renderArticles() {
      const grid = document.getElementById('articlesGrid');
      grid.innerHTML = ARTICLES_DATA.map(art => `
        <article onclick="openArticleModal('${art.id}')"
          class="group bg-white rounded-lg border border-gray-200 hover:border-brand-primary/50 hover:shadow-md transition overflow-hidden cursor-pointer flex flex-col">
          <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
            <img
              src="${getDriveImgUrl(art.driveId, 'w600')}"
              data-drive-id="${art.driveId}"
              data-label="Tin tức Thắng Trí"
              onerror="handleDriveImgError(this)"
              alt="${art.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
            <div>
              <p class="text-[10px] text-gray-400 mb-1">${art.date}</p>
              <h3 class="text-[12px] sm:text-[13.5px] font-bold text-gray-800 group-hover:text-brand-accent leading-snug break-words">
                ${art.title}
              </h3>
              <p class="hidden sm:block text-xs text-gray-600 mt-1.5 leading-relaxed line-clamp-2">
                ${art.excerpt}
              </p>
            </div>
            <span class="text-[11px] font-semibold text-brand-primary group-hover:text-brand-accent">Đọc tiếp →</span>
          </div>
        </article>
      `).join('');
    }

    /* ==================== LỌC DANH MỤC NHANH ==================== */
    document.querySelectorAll('.cat-tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        activeCategory = btn.dataset.cat;
        document.querySelectorAll('.cat-tab-btn').forEach(b => {
          b.classList.remove('bg-brand-primary', 'text-white');
          b.classList.add('bg-white', 'text-gray-700', 'border', 'border-gray-200');
        });
        btn.classList.remove('bg-white', 'text-gray-700', 'border', 'border-gray-200');
        btn.classList.add('bg-brand-primary', 'text-white');
        renderServiceSections();
      });
    });

    /* ==================== TÌM KIẾM SẢN PHẨM ==================== */
    function getAllProducts() {
      return SERVICE_GROUPS.flatMap(g => g.items.map(item => ({ ...item, groupTitle: g.title })));
    }

    document.getElementById('headerSearchForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const keyword = document.getElementById('searchInput').value.trim();
      const resultSec = document.getElementById('searchResultsSection');
      const grid = document.getElementById('searchResultsGrid');
      const kwDisplay = document.getElementById('searchKeywordDisplay');

      if (!keyword) {
        resultSec.classList.add('hidden');
        return;
      }

      const lower = keyword.toLowerCase();
      const matches = getAllProducts().filter(item =>
        item.name.toLowerCase().includes(lower) ||
        item.subCategory.toLowerCase().includes(lower) ||
        item.groupTitle.toLowerCase().includes(lower)
      );

      kwDisplay.textContent = `"${keyword}" (${matches.length} sản phẩm)`;
      resultSec.classList.remove('hidden');

      if (matches.length === 0) {
        grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-gray-500 py-4">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác (ví dụ: Mica, Inox, Alu, LED, Hộp đèn, Spa, Cafe).</p>`;
      } else {
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }
      resultSec.scrollIntoView({ behavior: 'smooth', block: 'start' });
    });

    function clearSearch() {
      document.getElementById('searchInput').value = '';
      document.getElementById('searchResultsSection').classList.add('hidden');
    }

    /* ==================== MODAL CHI TIẾT ==================== */
    function openProductModal(id) {
      const item = getAllProducts().find(p => p.id === id);
      if (!item) return;

      const content = document.getElementById('detailModalContent');
      content.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative aspect-[4/3] rounded-lg overflow-hidden bg-gray-100 border border-gray-200">
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img src="${getDriveImgUrl(item.driveId, 'w1000')}" data-drive-id="${item.driveId}" data-label="${item.name}"
              onerror="handleDriveImgError(this)" alt="${item.name}" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-2.5">
            <p class="text-[11px] font-semibold text-brand-primary uppercase">${item.subCategory}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-gray-900 leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-xs text-gray-400 line-through">${formatVND(item.originalPrice)}</span>
              <span class="text-lg font-extrabold text-brand-accent">${formatVND(item.salePrice)}<span class="text-xs font-normal text-gray-500">${item.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${item.desc}</p>
            <div class="text-xs text-gray-600 bg-brand-soft p-2.5 rounded-lg border border-gray-200 space-y-1">
              <p><strong>Bảo hành:</strong> 12 – 24 tháng chính hãng tại xưởng</p>
              <p><strong>Khu vực:</strong> Khảo sát &amp; lắp đặt tận nơi tại Đà Nẵng</p>
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                class="flex-1 py-2 px-3 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white text-xs font-bold transition">
                Thêm vào giỏ hàng
              </button>
              <button type="button" onclick="closeDetailModal(); prefillQuote('${item.name}');"
                class="flex-1 py-2 px-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-bold transition">
                Nhận báo giá
              </button>
            </div>
          </div>
        </div>
      `;
      showDetailModal();
    }

    function openProjectModal(id) {
      const prj = PROJECTS_DATA.find(p => p.id === id);
      if (!prj) return;

      const content = document.getElementById('detailModalContent');
      content.innerHTML = `
        <div class="space-y-3">
          <div class="aspect-[16/10] rounded-lg overflow-hidden bg-gray-100 border border-gray-200">
            <img src="${getDriveImgUrl(prj.driveId, 'w1200')}" data-drive-id="${prj.driveId}" data-label="${prj.name}"
              onerror="handleDriveImgError(this)" alt="${prj.name}" class="w-full h-full object-cover" />
          </div>
          <p class="text-xs font-bold text-brand-accent uppercase">${prj.category}</p>
          <h3 class="text-lg font-extrabold text-brand-primary">${prj.name}</h3>
          <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${prj.desc}</p>
          <div class="pt-2 flex flex-wrap gap-2">
            <button type="button" onclick="closeDetailModal(); prefillQuote('Thi công mẫu tương tự: ${prj.name}');"
              class="px-4 py-2 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-bold transition">
              Đặt làm mẫu tương tự
            </button>
            <a href="tel:0905653343" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold transition">
              Gọi tư vấn: 0905.653.343
            </a>
          </div>
        </div>
      `;
      showDetailModal();
    }

    function openArticleModal(id) {
      const art = ARTICLES_DATA.find(a => a.id === id);
      if (!art) return;

      const content = document.getElementById('detailModalContent');
      content.innerHTML = `
        <div class="space-y-3">
          <p class="text-xs text-gray-400">Đăng ngày ${art.date} • Quảng Cáo Thắng Trí</p>
          <h3 class="text-base sm:text-xl font-extrabold text-brand-primary leading-snug">${art.title}</h3>
          <div class="aspect-[16/9] rounded-lg overflow-hidden bg-gray-100 border border-gray-200">
            <img src="${getDriveImgUrl(art.driveId, 'w1000')}" data-drive-id="${art.driveId}" data-label="Quảng Cáo Thắng Trí"
              onerror="handleDriveImgError(this)" alt="${art.title}" class="w-full h-full object-cover" />
          </div>
          <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${art.content}</p>
          <div class="p-3 rounded-lg bg-brand-soft border border-gray-200 text-xs text-gray-700">
            Cần tư vấn thiết kế &amp; báo giá chi tiết tại Đà Nẵng? Liên hệ <strong>Quảng Cáo Thắng Trí</strong> — Hotline/Zalo: <a href="tel:0905653343" class="font-bold text-brand-accent">0905.653.343</a>.
          </div>
        </div>
      `;
      showDetailModal();
    }

    function showDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.getElementById('detailModal').addEventListener('click', function(e) {
      if (e.target === this) closeDetailModal();
    });

    /* ==================== GIỎ HÀNG HOẠT ĐỘNG THẬT ==================== */
    function addToCart(productId) {
      const product = getAllProducts().find(p => p.id === productId);
      if (!product) return;

      const existing = cartItems.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cartItems.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${product.name}" vào giỏ hàng!`);
    }

    function changeCartQty(productId, delta) {
      const idx = cartItems.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cartItems[idx].qty += delta;
      if (cartItems[idx].qty <= 0) {
        cartItems.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cartItems.reduce((sum, item) => sum + item.qty, 0);
      const totalAmount = cartItems.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      document.getElementById('cartCountBadge').textContent = totalCount;
      document.getElementById('cartTotalDisplay').textContent = formatVND(totalAmount);

      const container = document.getElementById('cartItemsContainer');
      if (cartItems.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-xs text-gray-500 space-y-2">
            <p class="font-semibold text-gray-700">Giỏ hàng đang trống</p>
            <p>Chọn các loại bảng hiệu bạn quan tâm để lập bảng dự toán nhanh.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cartItems.map(item => `
        <div class="flex gap-2.5 p-2.5 rounded-lg border border-gray-200 bg-white">
          <img src="${getDriveImgUrl(item.driveId, 'w200')}" data-drive-id="${item.driveId}" data-label="${item.name}"
            onerror="handleDriveImgError(this)" alt="${item.name}" class="w-16 h-14 object-cover rounded shrink-0" />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand-accent mt-0.5">${formatVND(item.salePrice)}${item.unit}</p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-gray-100 hover:bg-gray-200 text-xs font-bold">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-gray-100 hover:bg-gray-200 text-xs font-bold">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function checkoutToQuote() {
      if (cartItems.length === 0) {
        showToast('Vui lòng thêm ít nhất 1 sản phẩm vào giỏ hàng.');
        return;
      }
      const summary = cartItems.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
      document.getElementById('cartOverlay').classList.add('hidden');
      prefillQuote(summary);
    }

    document.getElementById('cartOpenBtn').addEventListener('click', () => {
      document.getElementById('cartOverlay').classList.remove('hidden');
    });
    document.getElementById('cartCloseBtn').addEventListener('click', () => {
      document.getElementById('cartOverlay').classList.add('hidden');
    });
    document.getElementById('cartOverlay').addEventListener('click', function(e) {
      if (e.target === this) this.classList.add('hidden');
    });

    /* ==================== FORM BÁO GIÁ ==================== */
    function prefillQuote(text) {
      const noteEl = document.getElementById('qNote');
      noteEl.value = `Tôi muốn nhận báo giá cho: ${text}`;
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
      document.getElementById('qName').focus();
    }

    document.getElementById('quoteRequestForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
        return;
      }
      showToast(`Cảm ơn ${name}! Thắng Trí đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
      this.reset();
    });

    /* ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY + VUỐT CẢM ỨNG ==================== */
    function updateSlider() {
      const track = document.getElementById('heroSliderTrack');
      track.style.transform = `translateX(-${currentSlide * 100}%)`;

      for (let i = 0; i < 2; i++) {
        const dot = document.getElementById('dot' + i);
        if (i === currentSlide) {
          dot.className = 'w-5 h-2 rounded-full bg-brand-gold transition-all';
        } else {
          dot.className = 'w-2 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
        }
      }
    }

    function goToSlide(index) {
      currentSlide = (index + 2) % 2;
      updateSlider();
      resetSliderTimer();
    }

    function resetSliderTimer() {
      if (sliderTimer) clearInterval(sliderTimer);
      sliderTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % 2;
        updateSlider();
      }, 3000); /* Tự trượt mỗi 3 giây */
    }

    document.getElementById('prevSlideBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
    document.getElementById('nextSlideBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

    // Hỗ trợ vuốt ngang trên điện thoại cho Banner
    const sliderEl = document.getElementById('heroSlider');
    let touchStartX = 0;
    sliderEl.addEventListener('touchstart', (e) => {
      touchStartX = e.changedTouches[0].screenX;
    }, { passive: true });
    sliderEl.addEventListener('touchend', (e) => {
      const diff = e.changedTouches[0].screenX - touchStartX;
      if (Math.abs(diff) > 40) {
        goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
      }
    }, { passive: true });

    /* ==================== MENU ĐIỆN THOẠI & FANPAGE ==================== */
    const mobileOverlay = document.getElementById('mobileMenuOverlay');
    const mobileDrawer = document.getElementById('mobileMenuDrawer');

    function openMobileMenu() {
      mobileOverlay.classList.remove('hidden');
      requestAnimationFrame(() => {
        mobileOverlay.classList.remove('opacity-0');
        mobileDrawer.classList.remove('-translate-x-full');
      });
    }

    function closeMobileMenu() {
      mobileOverlay.classList.add('opacity-0');
      mobileDrawer.classList.add('-translate-x-full');
      setTimeout(() => mobileOverlay.classList.add('hidden'), 200);
    }

    document.getElementById('mobileMenuOpenBtn').addEventListener('click', openMobileMenu);
    document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
    mobileOverlay.addEventListener('click', function(e) {
      if (e.target === this) closeMobileMenu();
    });
    document.querySelectorAll('.mobile-nav-link').forEach(link => {
      link.addEventListener('click', closeMobileMenu);
    });

    function toggleMobileSub(id) {
      document.getElementById(id).classList.toggle('hidden');
    }

    let fanpageLiked = false;
    function toggleFanpageLike() {
      fanpageLiked = !fanpageLiked;
      const textEl = document.getElementById('likeFanpageText');
      textEl.textContent = fanpageLiked ? 'Đã Thích ✓' : 'Thích Trang';
      if (fanpageLiked) showToast('Cảm ơn bạn đã theo dõi Fanpage Quảng Cáo Thắng Trí!');
    }

    /* ==================== THÔNG BÁO TOAST ==================== */
    let toastTimeout = null;
    function showToast(message) {
      const box = document.getElementById('toastBox');
      box.textContent = message;
      box.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 3200);
    }

    /* ==================== KHỞI TẠO KHI TẢI TRANG ==================== */
    window.addEventListener('DOMContentLoaded', () => {
      renderServiceSections();
      renderProjects();
      renderArticles();
      updateCartUI();
      resetSliderTimer();
    });
  </script>
</body>
</html>
