<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Garage Ô Tô TÚ HUY | Sửa Chữa, Bảo Dưỡng & Cứu Hộ Ô Tô 24/7 Tại Tiên Phước, Đà Nẵng</title>
  <meta name="description" content="Garage ô tô TÚ HUY - QL40B, Tiên Phước, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh ô tô và cứu hộ 24/7. Hotline: 0905.909.976." />
  <meta name="keywords" content="Garage ô tô Tú Huy, garagetuhuy.com, sửa chữa ô tô Tiên Phước, bảo dưỡng ô tô Đà Nẵng, cứu hộ ô tô 24/7 QL40B" />

  <!-- Thumbnail chia sẻ link trang web (Open Graph & Twitter Card) sử dụng logo chính thức -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Garage Ô Tô TÚ HUY" />
  <meta property="og:title" content="Garage Ô Tô TÚ HUY - Sửa Chữa & Bảo Dưỡng Ô Tô Chuyên Nghiệp" />
  <meta property="og:description" content="Bảo dưỡng định kỳ, Động cơ - Hộp số, Gầm - Lái - Phanh, Điện - Điện lạnh & Cứu hộ 24/7 tại QL40B, Tiên Phước, Đà Nẵng. Hotline: 0905.909.976." />
  <meta property="og:url" content="https://garagetuhuy.com" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w1200" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w1200" />
  <meta property="og:image:alt" content="Logo Garage Ô Tô TÚ HUY" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Garage Ô Tô TÚ HUY | garagetuhuy.com" />
  <meta name="twitter:description" content="Sửa chữa, bảo dưỡng ô tô uy tín tại QL40B, Tiên Phước, Đà Nẵng - Hotline 0905.909.976." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w256" />

  <!-- Fonts & Icons -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              navy: '#0D1B2A',
              dark: '#16283E',
              red: '#C81E1E',
              redHover: '#A61717',
              gold: '#D97706',
              light: '#F4F6F9',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Thiết lập chống tràn viền, không lệch sang phải trên mọi thiết bị */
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
      color: #1e293b;
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện Flatsome: 98% trên máy tính, tối ưu gọn trên điện thoại */
    .flatsome-container {
      width: 96%;
      max-width: 96%;
      margin-left: auto;
      margin-right: auto;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
      }
    }

    /* Tỷ lệ 2 ảnh banner tự trượt: Điện thoại 300x250 | Máy tính 1920x1000 */
    .hero-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      border-radius: 12px;
      background-color: #0D1B2A;
    }

    @media (min-width: 768px) {
      .hero-banner-frame {
        aspect-ratio: 1920 / 1000;
        border-radius: 14px;
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
      z-index: 1;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 1.5rem;
    }

    .flatsome-section-title::before,
    .flatsome-section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background-color: #e2e8f0;
      max-width: 120px;
    }

    /* Dropdown menu mượt cho danh mục Dịch vụ sửa chữa trên máy tính */
    .nav-dropdown-parent:hover .nav-dropdown-menu,
    .nav-dropdown-parent:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
    }

    /* Thanh trượt logo tự động 3 giây */
    .brand-track {
      display: flex;
      transition: transform 0.6s ease-in-out;
    }

    /* Nút liên hệ nổi Zalo, Facebook, Hotline */
    .floating-contact-dock {
      position: fixed;
      right: 12px;
      bottom: 16px;
      z-index: 60;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .floating-contact-dock {
        right: 20px;
        bottom: 24px;
        gap: 12px;
      }
    }

    @keyframes pulseRing {
      0% {
        box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.55);
      }
      70% {
        box-shadow: 0 0 0 12px rgba(200, 30, 30, 0);
      }
      100% {
        box-shadow: 0 0 0 0 rgba(200, 30, 30, 0);
      }
    }

    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Đảm bảo tên sản phẩm & dịch vụ hiển thị đầy đủ, không cắt chữ, không tràn viền */
    .card-title-safe {
      overflow-wrap: break-word;
      word-break: normal;
      white-space: normal;
    }
  </style>
</head>

<body class="bg-white text-slate-800">

  <!-- ===================================================================== -->
  <!-- HEADER: HÀNG TRÊN GỒM LOGO GỌN NHỎ + THANH TÌM KIẾM (KHÔNG CÓ NÚT GỌI NGAY) -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-50 bg-white border-b border-slate-200 shadow-sm w-full">
    <!-- Hàng 1: Logo & Tìm kiếm -->
    <div class="flatsome-container py-2 md:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
      <!-- Logo gọn nhỏ -->
      <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
        <img
          src="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w400"
          alt="Logo Garage Ô Tô TÚ HUY"
          class="h-9 sm:h-10 md:h-11 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded-md"
          onerror="handleDriveImageError(this, '1kvGUz7nWSd0j870woMLYh8Umb3jwUumD', 'TU HUY LOGO')"
        />
        <div class="hidden sm:flex flex-col leading-tight">
          <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-navy whitespace-nowrap">GARAGE Ô TÔ TÚ HUY</span>
          <span class="text-[11px] font-medium text-slate-500 whitespace-nowrap">QL40B, Tiên Phước, Đà Nẵng</span>
        </div>
      </a>

      <!-- Ô tìm kiếm + Nút tìm kiếm -->
      <div class="relative flex-1 max-w-xs sm:max-w-sm md:max-w-md ml-auto">
        <form id="siteSearchForm" class="flex items-center w-full" onsubmit="handleSearchSubmit(event)">
          <input
            type="text"
            id="siteSearchInput"
            placeholder="Tìm dịch vụ, hạng mục, bài viết..."
            autocomplete="off"
            class="w-full h-9 md:h-10 pl-3 pr-2 text-xs sm:text-sm bg-slate-50 border border-slate-300 border-r-0 rounded-l-lg focus:outline-none focus:border-brand-red focus:bg-white transition"
          />
          <button
            type="submit"
            aria-label="Tìm kiếm"
            class="h-9 md:h-10 px-3 sm:px-4 bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm font-semibold rounded-r-lg transition flex items-center gap-1.5 shrink-0"
          >
            <i class="fa-solid fa-magnifying-glass"></i>
            <span class="hidden sm:inline">Tìm kiếm</span>
          </button>
        </form>

        <!-- Kết quả tìm kiếm nhanh -->
        <div id="searchResultsBox" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto p-2"></div>
      </div>

      <!-- Nút mở menu trên điện thoại -->
      <button
        type="button"
        id="mobileMenuBtn"
        aria-label="Mở danh mục"
        onclick="toggleMobileMenu()"
        class="lg:hidden h-9 w-9 flex items-center justify-center rounded-lg border border-slate-300 text-brand-navy hover:bg-slate-100 shrink-0"
      >
        <i id="mobileMenuIcon" class="fa-solid fa-bars text-base"></i>
      </button>
    </div>

    <!-- Hàng 2: Thanh Danh Mục Máy Tính (1 hàng duy nhất, chữ nhỏ gọn, không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-brand-navy border-t border-slate-800 w-full" aria-label="Danh mục chính">
      <div class="flatsome-container">
        <ul class="flex items-center justify-between xl:justify-center gap-1 xl:gap-5 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown Dịch vụ sửa chữa -->
          <li class="relative nav-dropdown-parent shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              <span>Dịch vụ sửa chữa</span>
              <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white border border-slate-200 rounded-b-xl shadow-xl py-1.5 z-50 list-none">
              <li>
                <a href="#dich-vu" onclick="filterServices('bao-duong')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red whitespace-nowrap">
                  Bảo dưỡng định kỳ
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('dong-co')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red whitespace-nowrap">
                  Sửa chữa Động cơ – Hộp số
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('gam-lai-phanh')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red whitespace-nowrap">
                  Sửa chữa Hệ thống Gầm – Lái – Phanh
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('dien-lanh')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red whitespace-nowrap">
                  Điện – Điện lạnh ô tô
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('cuu-ho')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-red whitespace-nowrap">
                  Cứu hộ ô tô 24/7
                </a>
              </li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              Bảng giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#hinh-anh" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              Hình ảnh gara
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#bao-gia" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              Yêu cầu báo giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold text-white hover:text-amber-400 uppercase tracking-wide whitespace-nowrap transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Menu Điện Thoại (Hiển thị gọn đẹp, dễ bấm) -->
    <div id="mobileMenuPanel" class="hidden lg:hidden bg-white border-t border-slate-200 shadow-lg w-full">
      <div class="flatsome-container py-3 flex flex-col divide-y divide-slate-100">
        <a href="#trang-chu" onclick="closeMobileMenu()" class="py-2.5 text-sm font-semibold text-brand-navy hover:text-brand-red">Trang chủ</a>
        <a href="#gioi-thieu" onclick="closeMobileMenu()" class="py-2.5 text-sm font-semibold text-brand-navy hover:text-brand-red">Giới thiệu</a>

        <div class="py-2">
          <button type="button" onclick="toggleMobileSubmenu()" class="w-full flex items-center justify-between py-1 text-sm font-semibold text-brand-navy">
            <span>Dịch vụ sửa chữa</span>
            <i id="mobileSubIcon" class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
          </button>
          <div id="mobileSubmenu" class="hidden pl-3 mt-1.5 flex flex-col gap-1.5 border-l-2 border-brand-red">
            <a href="#dich-vu" onclick="filterServices('bao-duong'); closeMobileMenu();" class="py-1 text-[13px] text-slate-600 hover:text-brand-red">Bảo dưỡng định kỳ</a>
            <a href="#dich-vu" onclick="filterServices('dong-co'); closeMobileMenu();" class="py-1 text-[13px] text-slate-600 hover:text-brand-red">Sửa chữa Động cơ – Hộp số</a>
            <a href="#dich-vu" onclick="filterServices('gam-lai-phanh'); closeMobileMenu();" class="py-1 text-[13px] text-slate-600 hover:text-brand-red">Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
            <a href="#dich-vu" onclick="filterServices('dien-lanh'); closeMobileMenu();" class="py-1 text-[13px] text-slate-600 hover:text-brand-red">Điện – Điện lạnh ô tô</a>
            <a href="#dich-vu" onclick="filterServices('cuu-ho'); closeMobileMenu();" class="py-1 text-[13px] text-slate-600 hover:text-brand-red">Cứu hộ ô tô 24/7</a>
          </div>
        </div>

        <a href="#bang-gia" onclick="closeMobileMenu()" class="py-2.5 text-sm font-semibold text-brand-navy hover:text-brand-red">Bảng giá</a>
        <a href="#hinh-anh" onclick="closeMobileMenu()" class="py-2.5 text-sm font-semibold text-brand-navy hover:text-brand-red">Hình ảnh thực tế</a>
        <a href="#tin-tuc" onclick="closeMobileMenu()" class="py-2.5 text-sm font-semibold text-brand-navy hover:text-brand-red">Tin tức</a>
        <a href="#bao-gia" onclick="closeMobileMenu()" class="py-2.5 text-sm font-semibold text-brand-navy hover:text-brand-red">Yêu cầu báo giá</a>
        <a href="#lien-he" onclick="closeMobileMenu()" class="py-2.5 text-sm font-semibold text-brand-navy hover:text-brand-red">Liên hệ</a>
      </div>
    </div>
  </header>

  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- ===================================================================== -->
    <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT 3 GIÂY (PC: 1920x1000 | MOBILE: 300x250) -->
    <!-- Hình ảnh và chữ nằm gọn trong banner, chữ cách xa viền, không thiếu chữ -->
    <!-- ===================================================================== -->
    <section class="pt-3 pb-4 md:pt-4 md:pb-6 bg-slate-50">
      <div class="flatsome-container">
        <div class="hero-banner-frame shadow-md" id="heroSlider">
          <!-- BANNER 1 -->
          <div class="hero-slide active">
            <img
              src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w1920"
              alt="Garage Ô Tô TÚ HUY Tiên Phước Đà Nẵng"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImageError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'GARAGE O TO TU HUY')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#0D1B2A]/92 via-[#0D1B2A]/78 to-[#0D1B2A]/55"></div>

            <!-- Vùng an toàn chữ cách xa viền banner trên cả điện thoại và máy tính -->
            <div class="absolute inset-0 flex items-center justify-center md:justify-start px-7 py-5 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-28">
              <div class="w-full max-w-2xl text-center md:text-left">
                <div class="flex items-center justify-center md:justify-start gap-2.5 mb-2 md:mb-4">
                  <img
                    src="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w300"
                    alt="Logo Tú Huy"
                    class="h-7 sm:h-9 md:h-12 w-auto object-contain bg-white/95 p-1 rounded-md"
                    onerror="handleDriveImageError(this, '1kvGUz7nWSd0j870woMLYh8Umb3jwUumD', 'LOGO')"
                  />
                  <span class="text-[11px] sm:text-xs md:text-sm font-bold tracking-wider uppercase text-amber-400">
                    garagetuhuy.com
                  </span>
                </div>

                <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 md:mb-4">
                  GARAGE Ô TÔ TÚ HUY
                </h1>

                <p class="text-[11px] sm:text-sm md:text-lg text-slate-200 leading-relaxed mb-3 md:mb-6 max-w-xl mx-auto md:mx-0">
                  Bảo dưỡng định kỳ – Sửa chữa Động cơ, Hộp số, Gầm, Phanh, Điện lạnh ô tô chuyên sâu tại QL40B, Tiên Phước, Đà Nẵng.
                </p>

                <div class="flex items-center justify-center md:justify-start gap-2 sm:gap-3">
                  <a href="#bao-gia" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-xs md:text-sm font-bold rounded-lg transition shadow">
                    Đặt lịch báo giá
                  </a>
                  <a href="#dich-vu" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold rounded-lg transition">
                    Xem dịch vụ
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="hero-slide">
            <img
              src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w1920"
              alt="Sửa chữa động cơ hộp số và cứu hộ ô tô 24/7 Tú Huy"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImageError(this, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX', 'SUA CHUA DONG CO TU HUY')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#0D1B2A]/92 via-[#0D1B2A]/78 to-[#0D1B2A]/55"></div>

            <!-- Vùng an toàn chữ cách xa viền banner trên cả điện thoại và máy tính -->
            <div class="absolute inset-0 flex items-center justify-center md:justify-start px-7 py-5 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-28">
              <div class="w-full max-w-2xl text-center md:text-left">
                <div class="flex items-center justify-center md:justify-start gap-2.5 mb-2 md:mb-4">
                  <img
                    src="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w300"
                    alt="Logo Tú Huy"
                    class="h-7 sm:h-9 md:h-12 w-auto object-contain bg-white/95 p-1 rounded-md"
                    onerror="handleDriveImageError(this, '1kvGUz7nWSd0j870woMLYh8Umb3jwUumD', 'LOGO')"
                  />
                  <span class="text-[11px] sm:text-xs md:text-sm font-bold tracking-wider uppercase text-amber-400">
                    Hotline 24/7: 0905.909.976
                  </span>
                </div>

                <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 md:mb-4">
                  CHẨN ĐOÁN CHUẨN – CỨU HỘ 24/7
                </h2>

                <p class="text-[11px] sm:text-sm md:text-lg text-slate-200 leading-relaxed mb-3 md:mb-6 max-w-xl mx-auto md:mx-0">
                  Máy đọc lỗi chuyên dụng, phụ tùng chính hãng, báo giá minh bạch. Hỗ trợ kích bình, thay lốp, cẩu kéo xe nhanh chóng mọi lúc.
                </p>

                <div class="flex items-center justify-center md:justify-start gap-2 sm:gap-3">
                  <a href="#bang-gia" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-xs md:text-sm font-bold rounded-lg transition shadow">
                    Xem bảng giá
                  </a>
                  <a href="#lien-he" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold rounded-lg transition">
                    Bản đồ gara
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển slide trái/phải gọn gàng -->
          <button
            type="button"
            onclick="prevBannerSlide()"
            aria-label="Banner trước"
            class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-10 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition text-xs md:text-base"
          >
            <i class="fa-solid fa-chevron-left"></i>
          </button>
          <button
            type="button"
            onclick="nextBannerSlide()"
            aria-label="Banner tiếp theo"
            class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-10 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition text-xs md:text-base"
          >
            <i class="fa-solid fa-chevron-right"></i>
          </button>

          <!-- Chấm chỉ báo 2 banner -->
          <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
            <button type="button" onclick="goToBannerSlide(0)" id="bannerDot0" aria-label="Banner 1" class="w-6 h-2 rounded-full bg-brand-red transition-all"></button>
            <button type="button" onclick="goToBannerSlide(1)" id="bannerDot1" aria-label="Banner 2" class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 2: DANH MỤC NHANH TRANG CHỦ (CHỮ NHỎ GỌN, KHÔNG XUỐNG DÒNG TÊN) -->
    <!-- + THANH LOGO HÃNG XE TỰ TRƯỢT 3 GIÂY -->
    <!-- ===================================================================== -->
    <section class="py-4 bg-white border-b border-slate-200">
      <div class="flatsome-container">
        <!-- Thanh danh mục trang chủ nhỏ gọn, viết liền không vỡ dòng tên danh mục -->
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-4">
          <a href="#dich-vu" onclick="filterServices('all')" class="px-2.5 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-brand-navy text-white hover:bg-brand-red whitespace-nowrap transition">
            Tất cả dịch vụ
          </a>
          <a href="#dich-vu" onclick="filterServices('bao-duong')" class="px-2.5 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-brand-red hover:text-white whitespace-nowrap transition">
            Bảo dưỡng định kỳ
          </a>
          <a href="#dich-vu" onclick="filterServices('dong-co')" class="px-2.5 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-brand-red hover:text-white whitespace-nowrap transition">
            Động cơ – Hộp số
          </a>
          <a href="#dich-vu" onclick="filterServices('gam-lai-phanh')" class="px-2.5 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-brand-red hover:text-white whitespace-nowrap transition">
            Gầm – Lái – Phanh
          </a>
          <a href="#dich-vu" onclick="filterServices('dien-lanh')" class="px-2.5 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-brand-red hover:text-white whitespace-nowrap transition">
            Điện – Điện lạnh ô tô
          </a>
          <a href="#dich-vu" onclick="filterServices('cuu-ho')" class="px-2.5 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-brand-red hover:text-white whitespace-nowrap transition">
            Cứu hộ ô tô 24/7
          </a>
        </div>

        <!-- Thanh logo hãng xe hỗ trợ sửa chữa tự trượt mỗi 3 giây -->
        <div class="overflow-hidden py-2 border-t border-slate-100">
          <div id="brandLogoTrack" class="brand-track items-center">
            <!-- Được render tự động bằng JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 3: 4 CAM KẾT CHẤT LƯỢNG (KIỂU OTOBAOKHOA / FLATSOME ICON BOX) -->
    <!-- ===================================================================== -->
    <section class="py-6 md:py-8 bg-brand-light">
      <div class="flatsome-container">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5">
          <div class="bg-white p-3.5 md:p-5 rounded-xl border border-slate-200 shadow-sm flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3">
            <div class="w-10 h-10 md:w-12 md:h-12 rounded-lg bg-red-50 text-brand-red flex items-center justify-center text-lg md:text-xl shrink-0">
              <i class="fa-solid fa-truck-pickup"></i>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu hộ ô tô 24/7</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ nhanh QL40B & toàn khu vực</p>
            </div>
          </div>

          <div class="bg-white p-3.5 md:p-5 rounded-xl border border-slate-200 shadow-sm flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3">
            <div class="w-10 h-10 md:w-12 md:h-12 rounded-lg bg-slate-100 text-brand-navy flex items-center justify-center text-lg md:text-xl shrink-0">
              <i class="fa-solid fa-wrench"></i>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ thuật viên lành nghề</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Kinh nghiệm xử lý đa dòng xe</p>
            </div>
          </div>

          <div class="bg-white p-3.5 md:p-5 rounded-xl border border-slate-200 shadow-sm flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3">
            <div class="w-10 h-10 md:w-12 md:h-12 rounded-lg bg-amber-50 text-brand-gold flex items-center justify-center text-lg md:text-xl shrink-0">
              <i class="fa-solid fa-file-invoice-dollar"></i>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Báo giá minh bạch</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Kiểm tra báo rõ trước khi làm</p>
            </div>
          </div>

          <div class="bg-white p-3.5 md:p-5 rounded-xl border border-slate-200 shadow-sm flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3">
            <div class="w-10 h-10 md:w-12 md:h-12 rounded-lg bg-emerald-50 text-emerald-700 flex items-center justify-center text-lg md:text-xl shrink-0">
              <i class="fa-solid fa-shield-halved"></i>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Phụ tùng & Bảo hành</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Linh kiện chuẩn hãng, bảo hành rõ</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 4: GIỚI THIỆU GARAGE Ô TÔ TÚ HUY (FLATSOME 2 CỘT)             -->
    <!-- ===================================================================== -->
    <section id="gioi-thieu" class="py-10 md:py-14 bg-white">
      <div class="flatsome-container">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-10 items-center">
          <!-- Ảnh xưởng thực tế (không dán nhãn dán đè lên ảnh) -->
          <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm">
            <img
              src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu=w1200"
              alt="Xưởng sửa chữa Garage Ô Tô TÚ HUY"
              class="w-full h-64 sm:h-80 md:h-96 object-cover"
              onerror="handleDriveImageError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'XUONG GARAGE TU HUY')"
            />
          </div>

          <!-- Nội dung giới thiệu -->
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">Về chúng tôi</p>
            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mb-3 leading-snug">
              Garage Ô Tô TÚ HUY – Địa Chỉ Sửa Chữa & Bảo Dưỡng Xe Tin Cậy Tại Tiên Phước
            </h2>
            <p class="text-sm md:text-base text-slate-600 leading-relaxed mb-4">
              Tọa lạc ngay mặt tiền trục đường <strong>QL40B, Tiên Phước, Đà Nẵng</strong>, <strong>Garage ô tô TÚ HUY</strong> là địa chỉ quen thuộc của đông đảo chủ xe trong khu vực. Xưởng được trang bị cầu nâng chuyên dụng, thiết bị chẩn đoán lỗi điện tử hiện đại và đội ngũ thợ kỹ thuật tận tâm.
            </p>
            <p class="text-sm md:text-base text-slate-600 leading-relaxed mb-5">
              Chúng tôi tiếp nhận bảo dưỡng định kỳ, sửa chữa máy – gầm – điện – điều hòa cho đa dạng các dòng xe du lịch, bán tải, xe gia đình với quy trình kiểm tra rõ ràng, đúng bệnh, không phát sinh chi phí bất hợp lý.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6">
              <div class="flex items-start gap-2.5 p-3 rounded-lg bg-slate-50 border border-slate-200">
                <i class="fa-solid fa-circle-check text-brand-red mt-0.5"></i>
                <div>
                  <p class="text-xs sm:text-sm font-bold text-brand-navy">Thiết bị đọc lỗi chuyên sâu</p>
                  <p class="text-xs text-slate-600">Chẩn đoán chính xác động cơ, hộp số, điện ECU</p>
                </div>
              </div>
              <div class="flex items-start gap-2.5 p-3 rounded-lg bg-slate-50 border border-slate-200">
                <i class="fa-solid fa-circle-check text-brand-red mt-0.5"></i>
                <div>
                  <p class="text-xs sm:text-sm font-bold text-brand-navy">Dầu nhớt & Phụ tùng chuẩn</p>
                  <p class="text-xs text-slate-600">Nguồn gốc rõ ràng, đảm bảo độ bền vận hành</p>
                </div>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-3">
              <a href="#bao-gia" class="px-5 py-2.5 bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold rounded-lg transition">
                Đặt lịch kiểm tra xe
              </a>
              <a href="#lien-he" class="px-5 py-2.5 bg-brand-navy hover:bg-brand-dark text-white text-sm font-semibold rounded-lg transition">
                Xem vị trí bản đồ
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 5: DỊCH VỤ SỬA CHỮA (5 HẠNG MỤC CHÍNH - 2 CỘT TRÊN ĐIỆN THOẠI) -->
    <!-- ===================================================================== -->
    <section id="dich-vu" class="py-10 md:py-14 bg-brand-light border-t border-slate-200">
      <div class="flatsome-container">
        <div class="text-center mb-6">
          <div class="flatsome-section-title">
            <h2 class="text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
              Dịch Vụ Sửa Chữa Ô Tô
            </h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
            Giải pháp bảo dưỡng, sửa chữa toàn diện và cứu hộ khẩn cấp 24/7 tại Garage ô tô TÚ HUY.
          </p>
        </div>

        <!-- Bộ lọc danh mục dịch vụ (viết liền 1 hàng, chữ nhỏ gọn) -->
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6" id="serviceFilterBar">
          <button type="button" onclick="filterServices('all')" data-filter="all" class="service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-brand-red text-white whitespace-nowrap transition">
            Tất cả
          </button>
          <button type="button" onclick="filterServices('bao-duong')" data-filter="bao-duong" class="service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Bảo dưỡng định kỳ
          </button>
          <button type="button" onclick="filterServices('dong-co')" data-filter="dong-co" class="service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Động cơ – Hộp số
          </button>
          <button type="button" onclick="filterServices('gam-lai-phanh')" data-filter="gam-lai-phanh" class="service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Gầm – Lái – Phanh
          </button>
          <button type="button" onclick="filterServices('dien-lanh')" data-filter="dien-lanh" class="service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Điện – Điện lạnh
          </button>
          <button type="button" onclick="filterServices('cuu-ho')" data-filter="cuu-ho" class="service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Cứu hộ 24/7
          </button>
        </div>

        <!-- Grid 5 dịch vụ chính: 2 cột trên điện thoại, 3 cột tablet, 5 cột desktop -->
        <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4">
          <!-- Render từ JS dữ liệu chuẩn theo yêu cầu -->
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 6: SẢN PHẨM & GÓI DỊCH VỤ PHỔ BIẾN (CHIA 2 CỘT TRÊN MOBILE)   -->
    <!-- Tên sản phẩm đầy đủ, rõ ràng, không tràn viền hay thiếu chữ            -->
    <!-- ===================================================================== -->
    <section id="san-pham" class="py-10 md:py-14 bg-white border-t border-slate-200">
      <div class="flatsome-container">
        <div class="text-center mb-6">
          <div class="flatsome-section-title">
            <h2 class="text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
              Gói Bảo Dưỡng & Phụ Tùng Thay Thế
            </h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
            Các hạng mục bảo dưỡng, phụ tùng và sửa chữa phổ biến được khách hàng lựa chọn nhiều nhất tại Garage ô tô TÚ HUY.
          </p>
        </div>

        <!-- Luôn chia 2 cột trên điện thoại, 4 cột trên máy tính -->
        <div id="productsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5">
          <!-- Render tự động từ dữ liệu chuẩn -->
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 7: BẢNG GIÁ DỊCH VỤ THAM KHẢO                                 -->
    <!-- ===================================================================== -->
    <section id="bang-gia" class="py-10 md:py-14 bg-brand-light border-t border-slate-200">
      <div class="flatsome-container">
        <div class="text-center mb-6">
          <div class="flatsome-section-title">
            <h2 class="text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
              Bảng Giá Dịch Vụ Tham Khảo
            </h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
            Mức giá tham khảo minh bạch theo từng hạng mục. Báo giá chính xác theo từng dòng xe sau khi kiểm tra thực tế miễn phí.
          </p>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto w-full">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                  <th class="py-3 px-3 sm:px-5 font-bold">Nhóm dịch vụ</th>
                  <th class="py-3 px-3 sm:px-5 font-bold">Hạng mục thực hiện</th>
                  <th class="py-3 px-3 sm:px-5 font-bold whitespace-nowrap">Giá tham khảo</th>
                  <th class="py-3 px-3 sm:px-5 font-bold text-center whitespace-nowrap">Đăng ký</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Bảo dưỡng định kỳ</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-700">Thay nhớt máy, lọc nhớt, lọc gió, kiểm tra tổng quát cấp 5.000km – 10.000km – 40.000km</td>
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 550.000đ</td>
                  <td class="py-3 px-3 sm:px-5 text-center">
                    <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="px-3 py-1.5 bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold rounded-md transition whitespace-nowrap">
                      Báo giá
                    </button>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Động cơ – Hộp số</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-700">Xử lý chảy nhớt, máy yếu, hao xăng, bảo dưỡng & đại tu động cơ, sửa hộp số tự động/số sàn</td>
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Kiểm tra & báo giá</td>
                  <td class="py-3 px-3 sm:px-5 text-center">
                    <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold rounded-md transition whitespace-nowrap">
                      Báo giá
                    </button>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Gầm – Lái – Phanh</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-700">Cân chỉnh thước lái, thay phuộc giảm xóc, thay rô-tuyn, bảo dưỡng và thay má phanh</td>
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 350.000đ</td>
                  <td class="py-3 px-3 sm:px-5 text-center">
                    <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold rounded-md transition whitespace-nowrap">
                      Báo giá
                    </button>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-700">Vệ sinh dàn lạnh, bơm gas điều hòa, đọc lỗi bằng máy chẩn đoán, sửa củ đề / máy phát</td>
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 300.000đ</td>
                  <td class="py-3 px-3 sm:px-5 text-center">
                    <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold rounded-md transition whitespace-nowrap">
                      Báo giá
                    </button>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Cứu hộ ô tô 24/7</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-700">Kích bình ắc quy, thay lốp dự phòng tận nơi, cẩu kéo xe gặp sự cố về gara</td>
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 250.000đ</td>
                  <td class="py-3 px-3 sm:px-5 text-center">
                    <button type="button" onclick="selectQuoteService('Cứu hộ ô tô 24/7')" class="px-3 py-1.5 bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold rounded-md transition whitespace-nowrap">
                      Báo giá
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 8: HÌNH ẢNH THỰC TẾ TẠI GARAGE TÚ HUY (9 ẢNH THỰC TẾ)         -->
    <!-- ===================================================================== -->
    <section id="hinh-anh" class="py-10 md:py-14 bg-white border-t border-slate-200">
      <div class="flatsome-container">
        <div class="text-center mb-6">
          <div class="flatsome-section-title">
            <h2 class="text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
              Hình Ảnh Thực Tế Tại Garage TÚ HUY
            </h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
            Không gian xưởng sửa chữa, trang thiết bị và quy trình chăm sóc xe thực tế hàng ngày tại QL40B, Tiên Phước.
          </p>
        </div>

        <div id="galleryGrid" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4">
          <!-- Render tự động 9 ảnh thực tế từ Google Drive -->
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 9: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ                  -->
    <!-- ===================================================================== -->
    <section id="tin-tuc" class="py-10 md:py-14 bg-brand-light border-t border-slate-200">
      <div class="flatsome-container">
        <div class="text-center mb-6">
          <div class="flatsome-section-title">
            <h2 class="text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
              Tin Tức & Cẩm Nang Chăm Sóc Xe
            </h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
            Chia sẻ kinh nghiệm bảo dưỡng định kỳ, nhận biết dấu hiệu hư hỏng và cập nhật hoạt động tại Garage ô tô TÚ HUY.
          </p>
        </div>

        <!-- Danh mục các bài viết trang chủ (chữ nhỏ gọn, không xuống dòng tên danh mục) -->
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6" id="newsCategoryBar">
          <button type="button" onclick="filterNews('all')" data-news-cat="all" class="news-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-brand-navy text-white whitespace-nowrap transition">
            Tất cả bài viết
          </button>
          <button type="button" onclick="filterNews('bao-duong')" data-news-cat="bao-duong" class="news-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Bảo dưỡng định kỳ
          </button>
          <button type="button" onclick="filterNews('ky-thuat')" data-news-cat="ky-thuat" class="news-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Kỹ thuật sửa chữa
          </button>
          <button type="button" onclick="filterNews('an-toan')" data-news-cat="an-toan" class="news-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition">
            Kinh nghiệm lái xe
          </button>
        </div>

        <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-5">
          <!-- Render từ dữ liệu bài viết sử dụng 3 ảnh tin tức Google Drive -->
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 10: FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ                   -->
    <!-- ===================================================================== -->
    <section id="bao-gia" class="py-10 md:py-14 bg-white border-t border-slate-200">
      <div class="flatsome-container">
        <div class="bg-brand-navy rounded-2xl p-5 sm:p-8 md:p-10 text-white shadow-lg">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-start">
            <!-- Thông tin liên hệ nhanh bên trái -->
            <div class="lg:col-span-5">
              <p class="text-xs font-bold uppercase tracking-wider text-amber-400 mb-2">Đặt lịch hẹn & nhận báo giá</p>
              <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold leading-snug mb-3">
                Gửi Yêu Cầu Tư Vấn & Báo Giá Nhanh
              </h2>
              <p class="text-xs sm:text-sm text-slate-300 leading-relaxed mb-6">
                Để lại thông tin dòng xe và tình trạng hiện tại, kỹ thuật viên <strong>Garage ô tô TÚ HUY</strong> sẽ liên hệ tư vấn phương án sửa chữa tối ưu và báo giá chi tiết trong thời gian sớm nhất.
              </p>

              <div class="space-y-3.5 text-xs sm:text-sm">
                <div class="flex items-start gap-3">
                  <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <i class="fa-solid fa-phone"></i>
                  </div>
                  <div>
                    <p class="text-slate-400 text-xs">Hotline & Zalo 24/7</p>
                    <a href="tel:0905909976" class="font-bold text-white hover:text-amber-400 text-base">0905.909.976</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <i class="fa-solid fa-location-dot"></i>
                  </div>
                  <div>
                    <p class="text-slate-400 text-xs">Địa chỉ xưởng</p>
                    <p class="font-semibold text-white">QL40B, Tiên Phước, Đà Nẵng</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <i class="fa-solid fa-clock"></i>
                  </div>
                  <div>
                    <p class="text-slate-400 text-xs">Giờ làm việc</p>
                    <p class="font-semibold text-white">07:30 – 17:30 (Cứu hộ hỗ trợ 24/7)</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form nhập yêu cầu bên phải -->
            <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-6 shadow">
              <form id="quoteRequestForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                    <input
                      type="text"
                      id="qName"
                      required
                      placeholder="Nhập họ tên của bạn"
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red"
                    />
                  </div>
                  <div>
                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại *</label>
                    <input
                      type="tel"
                      id="qPhone"
                      required
                      placeholder="VD: 0905 xxx xxx"
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red"
                    />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="qCar" class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                    <input
                      type="text"
                      id="qCar"
                      placeholder="VD: Toyota Vios 2020, Ford Ranger..."
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red"
                    />
                  </div>
                  <div>
                    <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Chọn dịch vụ cần báo giá *</label>
                    <select
                      id="qService"
                      required
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-red"
                    >
                      <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km - 40.000km)</option>
                      <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                      <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                      <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                      <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                      <option value="Tư vấn dịch vụ khác">Tư vấn hạng mục khác</option>
                    </select>
                  </div>
                </div>

                <div>
                  <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả tình trạng xe hoặc yêu cầu thêm</label>
                  <textarea
                    id="qNote"
                    rows="3"
                    placeholder="Ví dụ: Xe đến mốc bảo dưỡng 10.000km, điều hòa kém lạnh, phanh có tiếng kêu..."
                    class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red"
                  ></textarea>
                </div>

                <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 pt-1">
                  <button
                    type="submit"
                    class="flex-1 h-11 px-5 bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold rounded-lg transition flex items-center justify-center gap-2"
                  >
                    <i class="fa-solid fa-paper-plane"></i>
                    <span>Gửi yêu cầu báo giá ngay</span>
                  </button>
                  <a
                    href="https://zalo.me/0905909976"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="h-11 px-5 bg-[#0068FF] hover:bg-[#0054cc] text-white text-sm font-semibold rounded-lg transition flex items-center justify-center gap-2"
                  >
                    <i class="fa-solid fa-comment-dots"></i>
                    <span>Nhắn Zalo trực tiếp</span>
                  </a>
                </div>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECTION 11: GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ             -->
    <!-- ===================================================================== -->
    <section id="lien-he" class="py-10 md:py-14 bg-brand-light border-t border-slate-200">
      <div class="flatsome-container">
        <div class="text-center mb-6">
          <div class="flatsome-section-title">
            <h2 class="text-lg sm:text-2xl md:text-3xl font-extrabold text-brand-navy uppercase">
              Bản Đồ Chỉ Đường & Fanpage Chính Thức
            </h2>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
            Kết nối với Garage ô tô TÚ HUY qua Google Maps để dẫn đường nhanh nhất hoặc theo dõi cập nhật hằng ngày trên Fanpage Facebook.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5 md:gap-6">
          <!-- Cột 1: Bản đồ Google Map -->
          <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="p-4 border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-9 h-9 rounded-lg bg-red-50 text-brand-red flex items-center justify-center shrink-0">
                  <i class="fa-solid fa-map-location-dot"></i>
                </div>
                <div class="min-w-0">
                  <h3 class="text-sm sm:text-base font-bold text-brand-navy">Bản Đồ Garage Ô Tô TÚ HUY</h3>
                  <p class="text-xs text-slate-500">QL40B, Tiên Phước, Đà Nẵng</p>
                </div>
              </div>
              <a
                href="https://share.google/TVf9PW94QAd2kThlY"
                target="_blank"
                rel="noopener noreferrer"
                class="px-3 py-1.5 bg-brand-red hover:bg-brand-redHover text-white text-xs font-semibold rounded-lg whitespace-nowrap transition shrink-0"
              >
                Mở Google Map
              </a>
            </div>

            <div class="w-full h-[320px] sm:h-[360px] bg-slate-100 relative">
              <iframe
                title="Bản đồ Garage ô tô TÚ HUY - QL40B, Tiên Phước, Đà Nẵng"
                src="https://maps.google.com/maps?q=Garage%20%C3%B4%20t%C3%B4%20T%C3%9A%20HUY%20QL40B%20Ti%C3%AAn%20Ph%C6%B0%E1%BB%9Bc&t=&z=15&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>

            <div class="p-3.5 bg-slate-50 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
              <span><i class="fa-solid fa-route text-brand-red mr-1"></i>Mặt tiền QL40B dễ ra vào, bãi đậu xe rộng rãi</span>
              <a href="https://share.google/TVf9PW94QAd2kThlY" target="_blank" rel="noopener noreferrer" class="font-bold text-brand-navy hover:text-brand-red">
                Chỉ đường ngay <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
              </a>
            </div>
          </div>

          <!-- Cột 2: Fanpage Facebook Garage Ô Tô TÚ HUY -->
          <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="p-4 border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-9 h-9 rounded-lg bg-blue-50 text-[#1877F2] flex items-center justify-center shrink-0">
                  <i class="fa-brands fa-facebook-f text-lg"></i>
                </div>
                <div class="min-w-0">
                  <h3 class="text-sm sm:text-base font-bold text-brand-navy">Fanpage Garage Ô Tô TÚ HUY</h3>
                  <p class="text-xs text-slate-500">facebook.com/garagetuhuy</p>
                </div>
              </div>
              <a
                href="https://www.facebook.com/garagetuhuy/"
                target="_blank"
                rel="noopener noreferrer"
                class="px-3 py-1.5 bg-[#1877F2] hover:bg-[#1465cc] text-white text-xs font-semibold rounded-lg whitespace-nowrap transition shrink-0"
              >
                Theo dõi Page
              </a>
            </div>

            <!-- Nhúng Fanpage Facebook trực tiếp + Giao diện hiển thị gọn đẹp -->
            <div class="w-full h-[320px] sm:h-[360px] bg-slate-50 flex flex-col items-center justify-center overflow-hidden p-2">
              <iframe
                title="Fanpage Facebook Garage Ô Tô TÚ HUY"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fgaragetuhuy%2F&tabs=timeline&width=500&height=350&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full max-w-[500px] h-full border-0 rounded-lg bg-white"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>

            <div class="p-3.5 bg-slate-50 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
              <span><i class="fa-brands fa-facebook text-[#1877F2] mr-1"></i>Cập nhật hình ảnh sửa chữa & ưu đãi bảo dưỡng</span>
              <a href="https://www.facebook.com/garagetuhuy/" target="_blank" rel="noopener noreferrer" class="font-bold text-[#1877F2] hover:underline">
                Xem trang Facebook <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- FOOTER FLATSOME CHUẨN GỌN ĐẸP                                         -->
  <!-- ===================================================================== -->
  <footer class="bg-brand-navy text-slate-300 pt-10 pb-20 md:pb-8 border-t-4 border-brand-red w-full">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 md:gap-8 pb-8 border-b border-slate-700">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://lh3.googleusercontent.com/d/1kvGUz7nWSd0j870woMLYh8Umb3jwUumD=w300"
              alt="Logo Garage Ô Tô TÚ HUY"
              class="h-10 w-auto bg-white p-1 rounded-md object-contain"
              onerror="handleDriveImageError(this, '1kvGUz7nWSd0j870woMLYh8Umb3jwUumD', 'LOGO')"
            />
            <div>
              <p class="text-sm font-extrabold text-white">GARAGE Ô TÔ TÚ HUY</p>
              <p class="text-[11px] text-amber-400">garagetuhuy.com</p>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-slate-400">
            Trung tâm sửa chữa, bảo dưỡng ô tô định kỳ và cứu hộ 24/7 uy tín tại QL40B, Tiên Phước, Đà Nẵng. Cam kết kiểm tra kỹ lưỡng, phụ tùng chính hãng và bảo hành chu đáo.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h3 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Dịch vụ sửa chữa</h3>
          <ul class="space-y-2 text-xs list-none p-0 m-0">
            <li><a href="#dich-vu" onclick="filterServices('bao-duong')" class="hover:text-amber-400 transition">Bảo dưỡng định kỳ theo cấp</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dong-co')" class="hover:text-amber-400 transition">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="filterServices('gam-lai-phanh')" class="hover:text-amber-400 transition">Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dien-lanh')" class="hover:text-amber-400 transition">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="filterServices('cuu-ho')" class="hover:text-amber-400 transition">Cứu hộ ô tô 24/7</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục nhanh -->
        <div>
          <h3 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Danh mục trang web</h3>
          <ul class="space-y-2 text-xs list-none p-0 m-0">
            <li><a href="#trang-chu" class="hover:text-amber-400 transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức & Cẩm nang xe</a></li>
            <li><a href="#lien-he" class="hover:text-amber-400 transition">Liên hệ & Bản đồ</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div>
          <h3 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Thông tin liên hệ</h3>
          <ul class="space-y-2.5 text-xs list-none p-0 m-0">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-brand-red mt-0.5"></i>
              <span>QL40B, Tiên Phước, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-brand-red"></i>
              <a href="tel:0905909976" class="font-bold text-white hover:text-amber-400">0905.909.976</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-brand-red"></i>
              <span>garagetuhuy.com</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-brands fa-facebook text-blue-400"></i>
              <a href="https://www.facebook.com/garagetuhuy/" target="_blank" rel="noopener noreferrer" class="hover:text-amber-400">facebook.com/garagetuhuy</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <p>© 2026 Garage Ô Tô TÚ HUY – garagetuhuy.com. Mọi quyền được bảo lưu.</p>
        <p>Địa chỉ: QL40B, Tiên Phước, Đà Nẵng • Hotline: 0905.909.976</p>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (PC & MOBILE)       -->
  <!-- ===================================================================== -->
  <div class="floating-contact-dock" aria-label="Liên hệ nhanh">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/garagetuhuy/"
      target="_blank"
      rel="noopener noreferrer"
      title="Fanpage Facebook Garage Ô Tô TÚ HUY"
      class="group flex items-center justify-end gap-2"
    >
      <span class="hidden md:inline-block px-3 py-1.5 rounded-full bg-white text-[#1877F2] text-xs font-bold shadow-md border border-slate-200 opacity-95 group-hover:opacity-100">
        Facebook
      </span>
      <span class="w-11 h-11 md:w-12 md:h-12 rounded-full bg-[#1877F2] hover:bg-[#1465cc] text-white shadow-lg flex items-center justify-center text-lg md:text-xl transition transform hover:scale-105">
        <i class="fa-brands fa-facebook-f"></i>
      </span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905909976"
      target="_blank"
      rel="noopener noreferrer"
      title="Nhắn tin Zalo 0905.909.976"
      class="group flex items-center justify-end gap-2"
    >
      <span class="hidden md:inline-block px-3 py-1.5 rounded-full bg-white text-[#0068FF] text-xs font-bold shadow-md border border-slate-200 opacity-95 group-hover:opacity-100">
        Zalo 0905.909.976
      </span>
      <span class="w-11 h-11 md:w-12 md:h-12 rounded-full bg-[#0068FF] hover:bg-[#0054cc] text-white shadow-lg flex items-center justify-center font-extrabold text-xs md:text-sm tracking-tight transition transform hover:scale-105">
        Zalo
      </span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0905909976"
      title="Gọi Hotline 0905.909.976"
      class="group flex items-center justify-end gap-2"
    >
      <span class="hidden md:inline-block px-3 py-1.5 rounded-full bg-brand-red text-white text-xs font-bold shadow-md">
        0905.909.976
      </span>
      <span class="hotline-pulse w-11 h-11 md:w-12 md:h-12 rounded-full bg-brand-red hover:bg-brand-redHover text-white shadow-lg flex items-center justify-center text-base md:text-lg transition transform hover:scale-105">
        <i class="fa-solid fa-phone-volume"></i>
      </span>
    </a>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / ẢNH THỰC TẾ / THÔNG BÁO BÁO GIÁ  -->
  <!-- (KHÔNG SỬ DỤNG alert() HAY confirm())                                 -->
  <!-- ===================================================================== -->
  <div id="appModal" class="hidden fixed inset-0 z-[80] bg-black/70 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5" onclick="closeModalOnBackdrop(event)">
    <div class="bg-white rounded-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <div class="sticky top-0 bg-white border-b border-slate-200 px-4 sm:px-6 py-3.5 flex items-center justify-between gap-3 z-10">
        <h3 id="modalTitle" class="text-sm sm:text-base md:text-lg font-extrabold text-brand-navy pr-2"></h3>
        <button type="button" onclick="closeAppModal()" aria-label="Đóng cửa sổ" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-brand-red hover:text-white text-slate-600 flex items-center justify-center shrink-0 transition">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-6 text-sm text-slate-700 leading-relaxed"></div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT XỬ LÝ SLIDER 3 GIÂY, DỮ LIỆU, TÌM KIẾM, MODAL & FORM      -->
  <!-- ===================================================================== -->
  <script>
    /**
     * Hàm dự phòng tải ảnh từ Google Drive an toàn:
     * Ưu tiên lh3.googleusercontent.com -> thử tiếp drive.google.com/thumbnail -> cuối cùng dùng ảnh placeholder
     */
    function handleDriveImageError(imgElement, fileId, fallbackText) {
      try {
        const retryStep = parseInt(imgElement.getAttribute('data-retry') || '0', 10);
        if (retryStep === 0) {
          imgElement.setAttribute('data-retry', '1');
          imgElement.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1000';
        } else if (retryStep === 1) {
          imgElement.setAttribute('data-retry', '2');
          imgElement.src = 'https://placehold.co/800x600/0D1B2A/FFFFFF?text=' + encodeURIComponent(fallbackText || 'Garage Tu Huy');
        }
      } catch (err) {
        imgElement.onerror = null;
      }
    }

    /**
     * Dữ liệu 5 Dịch vụ sửa chữa chính (đúng ảnh & nội dung người dùng cung cấp)
     */
    const SERVICES_DATA = [
      {
        id: 'bao-duong',
        title: 'Bảo dưỡng định kỳ',
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
        shortDesc: 'Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).',
        details: [
          'Thay dầu nhớt động cơ, lọc nhớt, lọc gió động cơ và lọc gió điều hòa chính hãng.',
          'Bảo dưỡng chuẩn theo từng cấp mốc: 5.000km, 10.000km, 20.000km, 40.000km và 80.000km.',
          'Kiểm tra tổng quát nước làm mát, dầu phanh, ắc quy, lốp xe và các chi tiết an toàn.',
          'Xóa nhắc bảo dưỡng bằng máy chuyên dụng và ghi sổ theo dõi lịch trình cho chủ xe.'
        ]
      },
      {
        id: 'dong-co',
        title: 'Sửa chữa Động cơ – Hộp số',
        driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
        shortDesc: 'Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.',
        details: [
          'Đại tu động cơ, thay phớt làm kín, xử lý triệt để hiện tượng rò rỉ chảy nhớt máy.',
          'Sửa chữa, bảo dưỡng hộp số tự động (AT/CVT) và hộp số sàn (MT), thay dầu hộp số tuần hoàn.',
          'Khắc phục xe chạy yếu, giật cục, rung máy, báo đèn Check Engine và hao nhiên liệu.',
          'Vệ sinh kim phun, buồng đốt, họng ga giúp động cơ vận hành êm ái và bốc hơn.'
        ]
      },
      {
        id: 'gam-lai-phanh',
        title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
        driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
        shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.',
        details: [
          'Kiểm tra và cân chỉnh thước lái, khắc phục vô lăng bị lệch, nặng lái hoặc rơ lái.',
          'Thay thế phuộc giảm xóc, càng A, cao su chân máy, rô-tuyn lái và rô-tuyn cân bằng.',
          'Bảo dưỡng hệ thống phanh (thắng), láng đĩa phanh, thay má phanh, xả gió dầu phanh.',
          'Xử lý triệt để tiếng kêu lộc cộc dưới gầm khi xe đi qua đường gồ ghề.'
        ]
      },
      {
        id: 'dien-lanh',
        title: 'Điện – Điện lạnh ô tô',
        driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
        shortDesc: 'Sửa điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi, sửa đề/máy phát.',
        details: [
          'Vệ sinh dàn lạnh nội soi không cần tháo taplo, nạp gas điều hòa chuẩn áp suất, thay lọc ẩm.',
          'Sửa chữa lốc lạnh, van tiết lưu, khắc phục điều hòa kém mát hoặc lúc mát lúc không.',
          'Chẩn đoán lỗi hệ thống điện thân xe và hộp đen ECU bằng máy đọc lỗi chuyên dụng.',
          'Sửa chữa, thay thế hệ thống khởi động (củ đề), máy phát điện, bình ắc quy và hệ thống đèn.'
        ]
      },
      {
        id: 'cuu-ho',
        title: 'Cứu hộ ô tô 24/7',
        driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
        shortDesc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng 24/7.',
        details: [
          'Cứu hộ khẩn cấp 24/7 tại Tiên Phước, tuyến QL40B và các khu vực lân cận thuộc Đà Nẵng.',
          'Kích bình ắc quy, thay mới bình ắc quy tận nơi cho xe không đề nổ được.',
          'Vá lốp lưu động, hỗ trợ thay lốp dự phòng an toàn ngay trên đường.',
          'Xe chuyên dụng cẩu kéo, vận chuyển xe gặp tai nạn hoặc hư hỏng nặng về xưởng an toàn.'
        ]
      }
    ];

    /**
     * Dữ liệu 8 Gói sản phẩm & phụ tùng phổ biến (chia 2 cột trên mobile, tên đầy đủ rõ ràng)
     */
    const PRODUCTS_DATA = [
      {
        title: 'Gói Bảo Dưỡng Định Kỳ Cấp 5.000km – 10.000km',
        category: 'Bảo dưỡng định kỳ',
        price: 'Từ 550.000đ',
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0'
      },
      {
        title: 'Gói Bảo Dưỡng Cấp Lớn 40.000km Toàn Diện',
        category: 'Bảo dưỡng định kỳ',
        price: 'Liên hệ báo giá',
        driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy'
      },
      {
        title: 'Đại Tu Động Cơ & Sửa Chữa Hộp Số Tự Động',
        category: 'Sửa chữa Động cơ – Hộp số',
        price: 'Kiểm tra miễn phí',
        driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX'
      },
      {
        title: 'Xử Lý Chảy Nhớt Máy, Máy Yếu & Hao Xăng',
        category: 'Sửa chữa Động cơ – Hộp số',
        price: 'Từ 450.000đ',
        driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby'
      },
      {
        title: 'Cân Chỉnh Thước Lái, Thay Phuộc & Rô-Tuyn',
        category: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
        price: 'Từ 350.000đ',
        driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0'
      },
      {
        title: 'Bảo Dưỡng Hệ Thống Phanh & Thay Má Phanh',
        category: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
        price: 'Từ 300.000đ',
        driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB'
      },
      {
        title: 'Vệ Sinh Dàn Lạnh, Bơm Gas Điều Hòa & Đọc Lỗi',
        category: 'Điện – Điện lạnh ô tô',
        price: 'Từ 300.000đ',
        driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ'
      },
      {
        title: 'Cứu Hộ Ô Tô 24/7: Kích Bình, Thay Lốp, Cẩu Kéo',
        category: 'Cứu hộ ô tô 24/7',
        price: 'Hỗ trợ 24/7',
        driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514'
      }
    ];

    /**
     * Dữ liệu 9 Ảnh thực tế tại Garage Ô Tô TÚ HUY
     */
    const GALLERY_DATA = [
      { driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận và bảo dưỡng xe tại Garage ô tô TÚ HUY' },
      { driveId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Không gian xưởng sửa chữa rộng rãi mặt tiền QL40B' },
      { driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Kỹ thuật viên kiểm tra và bảo dưỡng khoang động cơ' },
      { driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Kiểm tra hệ thống gầm, lái và phanh trên cầu nâng' },
      { driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Thực hiện bảo dưỡng định kỳ chuẩn kỹ thuật tại xưởng' },
      { driveId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Chăm sóc và kiểm tra toàn diện các dòng xe du lịch' },
      { driveId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Trang thiết bị sửa chữa chuyên dụng tại Garage TÚ HUY' },
      { driveId: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Xử lý bảo dưỡng hệ thống máy – gầm – điện lạnh' },
      { driveId: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Bàn giao xe sạch sẽ, an toàn cho khách hàng tại Tiên Phước' }
    ];

    /**
     * Dữ liệu Tin tức & Cẩm nang chăm sóc xe (dùng đúng 3 ảnh tin tức Google Drive)
     */
    const NEWS_DATA = [
      {
        id: 'news-1',
        category: 'bao-duong',
        categoryName: 'Bảo dưỡng định kỳ',
        date: '05/12/2026',
        title: 'Lịch Bảo Dưỡng Ô Tô Định Kỳ Theo Mốc 5.000km, 10.000km Và 40.000km Chủ Xe Cần Biết',
        driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        excerpt: 'Tuân thủ đúng các cấp bảo dưỡng định kỳ giúp động cơ bền bỉ, tiết kiệm nhiên liệu và tránh các hư hỏng tốn kém về sau.',
        content: [
          'Bảo dưỡng định kỳ là yếu tố quan trọng nhất giúp chiếc ô tô luôn vận hành ổn định, an toàn và giữ giá trị lâu dài. Tại mỗi mốc km, các chi tiết dầu nhớt và lọc sẽ hao mòn theo thời gian.',
          'Ở mốc 5.000km: Thay nhớt máy, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, nước rửa kính và áp suất lốp.',
          'Ở mốc 10.000km: Thay nhớt máy, thay lọc nhớt, đảo lốp, kiểm tra hệ thống phanh, gầm và bình ắc quy.',
          'Ở mốc 40.000km (cấp lớn): Thay lọc nhiên liệu, lọc gió động cơ, lọc gió điều hòa, thay bugi, kiểm tra thay dầu hộp số, dầu phanh, nước làm mát và cân chỉnh thước lái. Hãy ghé Garage ô tô TÚ HUY tại QL40B, Tiên Phước để được kiểm tra miễn phí.'
        ]
      },
      {
        id: 'news-2',
        category: 'ky-thuat',
        categoryName: 'Kỹ thuật sửa chữa',
        date: '28/11/2026',
        title: 'Dấu Hiệu Nhận Biết Hệ Thống Gầm – Lái – Phanh Và Điều Hòa Ô Tô Cần Kiểm Tra Ngay',
        driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        excerpt: 'Vô lăng rung lệch, gầm kêu lộc cộc, phanh phát tiếng rít hay điều hòa mát kém là những cảnh báo không nên chủ quan.',
        content: [
          'Trong quá trình di chuyển trên nhiều dạng địa hình đèo dốc hoặc đường xấu, hệ thống gầm, lái và phanh chịu áp lực rất lớn.',
          'Nếu bạn nghe thấy tiếng kêu lạ dưới gầm khi qua gờ giảm tốc, xe bị nhao lái sang một bên hoặc vô lăng rung khi đạp phanh, rất có thể rô-tuyn, phuộc giảm xóc hoặc đĩa phanh đã xuống cấp.',
          'Bên cạnh đó, hệ thống điều hòa nếu có mùi ẩm mốc hoặc làm lạnh chậm cần được vệ sinh dàn lạnh và kiểm tra áp suất gas kịp thời để tránh hỏng lốc lạnh.',
          'Đội ngũ kỹ thuật viên Garage ô tô TÚ HUY luôn sẵn sàng kiểm tra bằng cầu nâng và máy chẩn đoán chuyên dụng, báo đúng lỗi để bạn yên tâm trên mọi hành trình.'
        ]
      },
      {
        id: 'news-3',
        category: 'an-toan',
        categoryName: 'Kinh nghiệm lái xe',
        date: '19/11/2026',
        title: 'Cần Làm Gì Khi Ô Tô Gặp Sự Cố Dọc Đường? Kinh Nghiệm Xử Lý An Toàn & Gọi Cứu Hộ 24/7',
        driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        excerpt: 'Hướng dẫn các bước xử lý bình tĩnh khi xe chết máy, hết bình ắc quy hoặc thủng lốp trên đường QL40B.',
        content: [
          'Khi xe bất ngờ báo lỗi đỏ trên bảng đồng hồ, chết máy đột ngột hoặc nổ lốp giữa đường, điều quan trọng nhất là giữ bình tĩnh và đảm bảo an toàn giao thông.',
          'Bước 1: Bật ngay đèn cảnh báo nguy hiểm (Hazard), giảm tốc từ từ và đưa xe vào lề đường an toàn.',
          'Bước 2: Đặt vật cảnh báo phản quang cách đuôi xe một khoảng hợp lý, không tự ý mở nắp két nước khi động cơ đang quá nhiệt.',
          'Bước 3: Gọi ngay Hotline cứu hộ 24/7 của Garage ô tô TÚ HUY: 0905.909.976. Chúng tôi sẽ điều động kỹ thuật viên mang thiết bị kích bình, thay lốp hoặc xe cẩu kéo đến hỗ trợ nhanh chóng nhất.'
        ]
      }
    ];

    /**
     * Danh sách các hãng xe phục vụ sửa chữa (dùng cho thanh logo tự trượt mỗi 3 giây)
     */
    const CAR_BRANDS = [
      'TOYOTA', 'HYUNDAI', 'KIA', 'MAZDA', 'FORD', 'HONDA', 'MITSUBISHI', 'SUZUKI', 'VINFAST', 'ISUZU', 'MERCEDES-BENZ', 'NISSAN'
    ];

    /* ======================================================================= */
    /* 1. SLIDER 2 BANNER TỰ TRƯỢT MỖI 3 GIÂY                                 */
    /* ======================================================================= */
    let currentBannerIndex = 0;
    let bannerTimer = null;

    function showBannerSlide(index) {
      const slides = document.querySelectorAll('#heroSlider .hero-slide');
      const total = slides.length;
      if (!total) return;

      currentBannerIndex = (index + total) % total;
      slides.forEach((slide, i) => {
        if (i === currentBannerIndex) {
          slide.classList.add('active');
        } else {
          slide.classList.remove('active');
        }
      });

      const dot0 = document.getElementById('bannerDot0');
      const dot1 = document.getElementById('bannerDot1');
      if (dot0 && dot1) {
        dot0.className = currentBannerIndex === 0
          ? 'w-6 h-2 rounded-full bg-brand-red transition-all'
          : 'w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
        dot1.className = currentBannerIndex === 1
          ? 'w-6 h-2 rounded-full bg-brand-red transition-all'
          : 'w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
      }
    }

    function nextBannerSlide() {
      showBannerSlide(currentBannerIndex + 1);
      resetBannerTimer();
    }

    function prevBannerSlide() {
      showBannerSlide(currentBannerIndex - 1);
      resetBannerTimer();
    }

    function goToBannerSlide(index) {
      showBannerSlide(index);
      resetBannerTimer();
    }

    function resetBannerTimer() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        showBannerSlide(currentBannerIndex + 1);
      }, 3000); // Tự trượt 3 giây
    }

    /* ======================================================================= */
    /* 2. THANH LOGO HÃNG XE TỰ TRƯỢT MỖI 3 GIÂY                              */
    /* ======================================================================= */
    let brandSlideIndex = 0;
    function initBrandSlider() {
      const track = document.getElementById('brandLogoTrack');
      if (!track) return;

      const items = [...CAR_BRANDS, ...CAR_BRANDS];
      track.innerHTML = items.map(brand => `
        <div class="w-1/3 sm:w-1/4 md:w-1/6 shrink-0 px-1.5">
          <div class="h-10 rounded-lg border border-slate-200 bg-slate-50 flex items-center justify-center px-2">
            <span class="text-[11px] sm:text-xs font-extrabold tracking-wider text-slate-600 whitespace-nowrap">${brand}</span>
          </div>
        </div>
      `).join('');

      setInterval(() => {
        brandSlideIndex++;
        if (brandSlideIndex >= CAR_BRANDS.length) {
          brandSlideIndex = 0;
        }
        const visibleCount = window.innerWidth >= 768 ? 6 : (window.innerWidth >= 640 ? 4 : 3);
        const shiftPercent = (100 / visibleCount) * brandSlideIndex;
        track.style.transform = `translateX(-${shiftPercent}%)`;
      }, 3000); // Tự trượt 3 giây
    }

    /* ======================================================================= */
    /* 3. RENDER DỊCH VỤ, SẢN PHẨM, GALLERY, TIN TỨC                          */
    /* ======================================================================= */
    function renderServices(filterKey = 'all') {
      const grid = document.getElementById('servicesGrid');
      if (!grid) return;

      const list = filterKey === 'all'
        ? SERVICES_DATA
        : SERVICES_DATA.filter(item => item.id === filterKey);

      grid.innerHTML = list.map(service => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
          <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${service.driveId}=w800"
              alt="${service.title}"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              loading="lazy"
              onerror="handleDriveImageError(this, '${service.driveId}', '${service.title}')"
            />
          </div>
          <div class="p-2.5 sm:p-4 flex-1 flex flex-col">
            <h3 class="card-title-safe text-[13px] sm:text-sm md:text-[15px] font-bold text-brand-navy leading-snug mb-1.5">
              ${service.title}
            </h3>
            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed mb-3 flex-1">
              ${service.shortDesc}
            </p>
            <div class="flex items-center gap-1.5 pt-2 border-t border-slate-100">
              <button
                type="button"
                onclick="openServiceDetail('${service.id}')"
                class="flex-1 py-1.5 px-2 bg-slate-100 hover:bg-brand-navy hover:text-white text-brand-navy text-[11px] sm:text-xs font-semibold rounded-md transition text-center"
              >
                Chi tiết
              </button>
              <button
                type="button"
                onclick="selectQuoteService('${service.title}')"
                class="flex-1 py-1.5 px-2 bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-xs font-semibold rounded-md transition text-center"
              >
                Báo giá
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterServices(filterKey) {
      renderServices(filterKey);
      document.querySelectorAll('.service-filter-btn').forEach(btn => {
        if (btn.getAttribute('data-filter') === filterKey) {
          btn.className = 'service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-brand-red text-white whitespace-nowrap transition';
        } else {
          btn.className = 'service-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition';
        }
      });
    }

    function renderProducts() {
      const grid = document.getElementById('productsGrid');
      if (!grid) return;

      grid.innerHTML = PRODUCTS_DATA.map(prod => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
          <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${prod.driveId}=w800"
              alt="${prod.title}"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              loading="lazy"
              onerror="handleDriveImageError(this, '${prod.driveId}', '${prod.title}')"
            />
          </div>
          <div class="p-2.5 sm:p-4 flex-1 flex flex-col">
            <p class="text-[10px] sm:text-[11px] font-medium text-slate-500 mb-1">${prod.category}</p>
            <h3 class="card-title-safe text-[12.5px] sm:text-sm md:text-[15px] font-bold text-brand-navy leading-snug mb-2 flex-1">
              ${prod.title}
            </h3>
            <div class="pt-2 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <span class="text-xs sm:text-sm font-extrabold text-brand-red">${prod.price}</span>
              <button
                type="button"
                onclick="selectQuoteService('${prod.category}')"
                class="w-full sm:w-auto px-3 py-1.5 bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold rounded-md transition text-center"
              >
                Đặt lịch
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function renderGallery() {
      const grid = document.getElementById('galleryGrid');
      if (!grid) return;

      grid.innerHTML = GALLERY_DATA.map((item, idx) => `
        <button
          type="button"
          onclick="openGalleryModal(${idx})"
          class="group block w-full text-left bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition focus:outline-none"
        >
          <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${item.driveId}=w900"
              alt="${item.caption}"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              loading="lazy"
              onerror="handleDriveImageError(this, '${item.driveId}', 'HINH ANH GARA TU HUY')"
            />
          </div>
        </button>
      `).join('');
    }

    function renderNews(catKey = 'all') {
      const grid = document.getElementById('newsGrid');
      if (!grid) return;

      const list = catKey === 'all'
        ? NEWS_DATA
        : NEWS_DATA.filter(n => n.category === catKey);

      grid.innerHTML = list.map(article => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
          <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${article.driveId}=w900"
              alt="${article.title}"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              loading="lazy"
              onerror="handleDriveImageError(this, '${article.driveId}', 'TIN TUC TU HUY')"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col">
            <div class="flex items-center justify-between text-[11px] text-slate-500 mb-2">
              <span class="font-semibold text-brand-red">${article.categoryName}</span>
              <span><i class="fa-regular fa-calendar mr-1"></i>${article.date}</span>
            </div>
            <h3 class="card-title-safe text-sm sm:text-base font-bold text-brand-navy leading-snug mb-2">
              ${article.title}
            </h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-4 flex-1">
              ${article.excerpt}
            </p>
            <button
              type="button"
              onclick="openNewsDetail('${article.id}')"
              class="self-start text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red transition flex items-center gap-1.5"
            >
              <span>Đọc chi tiết</span>
              <i class="fa-solid fa-arrow-right text-xs"></i>
            </button>
          </div>
        </article>
      `).join('');
    }

    function filterNews(catKey) {
      renderNews(catKey);
      document.querySelectorAll('.news-filter-btn').forEach(btn => {
        if (btn.getAttribute('data-news-cat') === catKey) {
          btn.className = 'news-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-brand-navy text-white whitespace-nowrap transition';
        } else {
          btn.className = 'news-filter-btn px-3 py-1.5 text-[11px] sm:text-xs font-semibold rounded-lg bg-white border border-slate-300 text-slate-700 hover:border-brand-red whitespace-nowrap transition';
        }
      });
    }

    /* ======================================================================= */
    /* 4. TÌM KIẾM TRÊN HEADER                                                 */
    /* ======================================================================= */
    function handleSearchSubmit(event) {
      event.preventDefault();
      performLiveSearch();
    }

    function performLiveSearch() {
      const input = document.getElementById('siteSearchInput');
      const box = document.getElementById('searchResultsBox');
      if (!input || !box) return;

      const keyword = input.value.trim().toLowerCase();
      if (!keyword) {
        box.classList.add('hidden');
        return;
      }

      const matchedServices = SERVICES_DATA.filter(s =>
        s.title.toLowerCase().includes(keyword) || s.shortDesc.toLowerCase().includes(keyword)
      );
      const matchedProducts = PRODUCTS_DATA.filter(p =>
        p.title.toLowerCase().includes(keyword) || p.category.toLowerCase().includes(keyword)
      );
      const matchedNews = NEWS_DATA.filter(n =>
        n.title.toLowerCase().includes(keyword) || n.excerpt.toLowerCase().includes(keyword)
      );

      let html = '';
      if (matchedServices.length) {
        html += `<p class="text-[11px] font-bold uppercase text-slate-400 px-2 pt-1 pb-1">Dịch vụ sửa chữa</p>`;
        html += matchedServices.map(s => `
          <button type="button" onclick="openServiceDetail('${s.id}'); hideSearchResults();" class="w-full text-left px-2.5 py-2 rounded-lg hover:bg-slate-100 text-xs font-semibold text-brand-navy block">
            ${s.title}
          </button>
        `).join('');
      }
      if (matchedProducts.length) {
        html += `<p class="text-[11px] font-bold uppercase text-slate-400 px-2 pt-2 pb-1">Gói dịch vụ & Phụ tùng</p>`;
        html += matchedProducts.map(p => `
          <button type="button" onclick="selectQuoteService('${p.category}'); hideSearchResults();" class="w-full text-left px-2.5 py-2 rounded-lg hover:bg-slate-100 text-xs text-slate-700 block">
            <span class="font-semibold text-brand-navy">${p.title}</span> – <span class="text-brand-red font-bold">${p.price}</span>
          </button>
        `).join('');
      }
      if (matchedNews.length) {
        html += `<p class="text-[11px] font-bold uppercase text-slate-400 px-2 pt-2 pb-1">Tin tức</p>`;
        html += matchedNews.map(n => `
          <button type="button" onclick="openNewsDetail('${n.id}'); hideSearchResults();" class="w-full text-left px-2.5 py-2 rounded-lg hover:bg-slate-100 text-xs font-medium text-slate-700 block">
            ${n.title}
          </button>
        `).join('');
      }

      if (!html) {
        html = `<p class="text-xs text-slate-500 p-3 text-center">Không tìm thấy kết quả phù hợp cho "${input.value.trim()}".</p>`;
      }

      box.innerHTML = html;
      box.classList.remove('hidden');
    }

    function hideSearchResults() {
      const box = document.getElementById('searchResultsBox');
      if (box) box.classList.add('hidden');
    }

    /* ======================================================================= */
    /* 5. MENU ĐIỆN THOẠI & MODAL TƯƠNG TÁC                                    */
    /* ======================================================================= */
    function toggleMobileMenu() {
      const panel = document.getElementById('mobileMenuPanel');
      const icon = document.getElementById('mobileMenuIcon');
      if (!panel) return;
      const isHidden = panel.classList.contains('hidden');
      panel.classList.toggle('hidden');
      if (icon) {
        icon.className = isHidden ? 'fa-solid fa-xmark text-base' : 'fa-solid fa-bars text-base';
      }
    }

    function closeMobileMenu() {
      const panel = document.getElementById('mobileMenuPanel');
      const icon = document.getElementById('mobileMenuIcon');
      if (panel) panel.classList.add('hidden');
      if (icon) icon.className = 'fa-solid fa-bars text-base';
    }

    function toggleMobileSubmenu() {
      const sub = document.getElementById('mobileSubmenu');
      const icon = document.getElementById('mobileSubIcon');
      if (!sub) return;
      sub.classList.toggle('hidden');
      if (icon) icon.classList.toggle('rotate-180');
    }

    function openAppModal(title, bodyHtml) {
      const modal = document.getElementById('appModal');
      const titleEl = document.getElementById('modalTitle');
      const bodyEl = document.getElementById('modalBody');
      if (!modal || !titleEl || !bodyEl) return;

      titleEl.textContent = title;
      bodyEl.innerHTML = bodyHtml;
      modal.classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeAppModal() {
      const modal = document.getElementById('appModal');
      if (modal) modal.classList.add('hidden');
      document.body.style.overflow = '';
    }

    function closeModalOnBackdrop(event) {
      if (event.target && event.target.id === 'appModal') {
        closeAppModal();
      }
    }

    function openServiceDetail(serviceId) {
      const service = SERVICES_DATA.find(s => s.id === serviceId);
      if (!service) return;

      const html = `
        <img
          src="https://lh3.googleusercontent.com/d/${service.driveId}=w1000"
          alt="${service.title}"
          class="w-full h-52 sm:h-64 object-cover rounded-xl mb-4"
          onerror="handleDriveImageError(this, '${service.driveId}', '${service.title}')"
        />
        <p class="font-semibold text-brand-navy mb-3">${service.shortDesc}</p>
        <ul class="space-y-2 mb-5 list-none p-0">
          ${service.details.map(line => `
            <li class="flex items-start gap-2 text-xs sm:text-sm text-slate-700">
              <i class="fa-solid fa-check text-brand-red mt-1 shrink-0"></i>
              <span>${line}</span>
            </li>
          `).join('')}
        </ul>
        <div class="flex flex-wrap items-center gap-2.5 pt-3 border-t border-slate-200">
          <button type="button" onclick="closeAppModal(); selectQuoteService('${service.title}');" class="px-4 py-2.5 bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm font-bold rounded-lg transition">
            Yêu cầu báo giá dịch vụ này
          </button>
          <a href="tel:0905909976" class="px-4 py-2.5 bg-brand-navy hover:bg-brand-dark text-white text-xs sm:text-sm font-semibold rounded-lg transition">
            Gọi 0905.909.976
          </a>
        </div>
      `;
      openAppModal(service.title, html);
    }

    function openNewsDetail(newsId) {
      const article = NEWS_DATA.find(n => n.id === newsId);
      if (!article) return;

      const html = `
        <div class="flex items-center gap-3 text-xs text-slate-500 mb-3">
          <span class="font-bold text-brand-red">${article.categoryName}</span>
          <span>•</span>
          <span>${article.date}</span>
        </div>
        <img
          src="https://lh3.googleusercontent.com/d/${article.driveId}=w1000"
          alt="${article.title}"
          class="w-full h-52 sm:h-64 object-cover rounded-xl mb-4"
          onerror="handleDriveImageError(this, '${article.driveId}', 'TIN TUC TU HUY')"
        />
        <div class="space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed mb-5">
          ${article.content.map(p => `<p>${p}</p>`).join('')}
        </div>
        <div class="pt-3 border-t border-slate-200 flex flex-wrap gap-2.5">
          <button type="button" onclick="closeAppModal(); selectQuoteService('Bảo dưỡng định kỳ');" class="px-4 py-2 bg-brand-red text-white text-xs sm:text-sm font-bold rounded-lg">
            Đặt lịch kiểm tra xe
          </button>
          <button type="button" onclick="closeAppModal()" class="px-4 py-2 bg-slate-100 text-slate-700 text-xs sm:text-sm font-semibold rounded-lg">
            Đóng bài viết
          </button>
        </div>
      `;
      openAppModal(article.title, html);
    }

    function openGalleryModal(index) {
      const item = GALLERY_DATA[index];
      if (!item) return;

      const html = `
        <img
          src="https://lh3.googleusercontent.com/d/${item.driveId}=w1200"
          alt="${item.caption}"
          class="w-full max-h-[65vh] object-contain rounded-xl bg-slate-900 mb-3"
          onerror="handleDriveImageError(this, '${item.driveId}', 'GARAGE TU HUY')"
        />
        <p class="text-xs sm:text-sm font-medium text-slate-700 text-center">${item.caption}</p>
      `;
      openAppModal('Hình ảnh thực tế tại Garage Ô Tô TÚ HUY', html);
    }

    function selectQuoteService(serviceName) {
      const select = document.getElementById('qService');
      if (select) {
        let matched = false;
        for (let i = 0; i < select.options.length; i++) {
          if (select.options[i].value === serviceName) {
            select.selectedIndex = i;
            matched = true;
            break;
          }
        }
        if (!matched) select.selectedIndex = 0;
      }
      const section = document.getElementById('bao-gia');
      if (section) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function handleQuoteSubmit(event) {
      event.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      const car = document.getElementById('qCar').value.trim() || 'Chưa cung cấp';
      const service = document.getElementById('qService').value;
      const note = document.getElementById('qNote').value.trim() || 'Yêu cầu tư vấn và báo giá chi tiết';

      if (!name || !phone) return;

      const bodyHtml = `
        <div class="text-center py-2">
          <div class="w-14 h-14 mx-auto rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl mb-3">
            <i class="fa-solid fa-circle-check"></i>
          </div>
          <h4 class="text-base sm:text-lg font-extrabold text-brand-navy mb-2">Đã tiếp nhận yêu cầu báo giá!</h4>
          <p class="text-xs sm:text-sm text-slate-600 mb-4">
            Cảm ơn <strong>${name}</strong>. Kỹ thuật viên <strong>Garage ô tô TÚ HUY</strong> sẽ liên hệ lại số <strong>${phone}</strong> trong ít phút.
          </p>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 text-left text-xs space-y-1.5 mb-5">
            <p><span class="text-slate-500">Dòng xe:</span> <strong class="text-brand-navy">${car}</strong></p>
            <p><span class="text-slate-500">Dịch vụ:</span> <strong class="text-brand-red">${service}</strong></p>
            <p><span class="text-slate-500">Ghi chú:</span> <span class="text-slate-700">${note}</span></p>
          </div>
          <div class="flex flex-wrap justify-center gap-2.5">
            <a href="tel:0905909976" class="px-4 py-2 bg-brand-red text-white text-xs sm:text-sm font-bold rounded-lg">
              Gọi ngay 0905.909.976
            </a>
            <button type="button" onclick="closeAppModal()" class="px-4 py-2 bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold rounded-lg">
              Đóng lại
            </button>
          </div>
        </div>
      `;

      openAppModal('Xác nhận đặt lịch & báo giá', bodyHtml);
      document.getElementById('quoteRequestForm').reset();
    }

    /* ======================================================================= */
    /* KHỞI TẠO KHI TẢI TRANG                                                  */
    /* ======================================================================= */
    window.addEventListener('DOMContentLoaded', () => {
      renderServices('all');
      renderProducts();
      renderGallery();
      renderNews('all');
      initBrandSlider();
      resetBannerTimer();

      const searchInput = document.getElementById('siteSearchInput');
      if (searchInput) {
        searchInput.addEventListener('input', performLiveSearch);
      }

      document.addEventListener('click', (e) => {
        const form = document.getElementById('siteSearchForm');
        const box = document.getElementById('searchResultsBox');
        if (form && box && !form.contains(e.target) && !box.contains(e.target)) {
          box.classList.add('hidden');
        }
      });

      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') closeAppModal();
      });
    });
  </script>
</body>
</html>
