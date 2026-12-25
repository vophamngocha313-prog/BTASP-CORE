# BaiTap_CaNhan_ASP_CORE_LMS — 89244020034 – Võ Phạm Ngọc Hà

Ứng dụng web thương mại điện tử xây dựng bằng **ASP.NET Core MVC** và **Entity Framework Core**, hỗ trợ quản lý danh mục/sản phẩm, tải ảnh lên `wwwroot/images`, giỏ hàng dựa trên `Session`, thanh toán (`Checkout`) lưu đơn hàng vào SQL Server trên Somee và gửi email xác nhận qua Gmail SMTP.

## Công nghệ sử dụng

- **Framework:** ASP.NET Core MVC (`.NET 10` theo cấu hình dự án hiện tại)
- **ORM & CSDL:** Entity Framework Core, Migrations, SQL Server (Somee)
- **Session & Serialization:** ASP.NET Core Session + `Newtonsoft.Json` (`ReferenceLoopHandling.Ignore`)
- **Gửi email:** `System.Net.Mail.SmtpClient` (`smtp.gmail.com`, cổng `587`, SSL) qua Gmail App Password
- **Giao diện:** Bootstrap 5, Razor Views, CSS tùy chỉnh (`wwwroot/css/site.css`)

## Chức năng chính

- Quản lý thể loại (`Genres`) và sản phẩm/phim (`Movies`), hiển thị dạng lưới và hỗ trợ upload ảnh (`wwwroot/images`).
- Giỏ hàng lưu trong `Session` (`AddToCart`, `RemoveFromCart`, `Summary.cshtml` trên thanh điều hướng).
- Xử lý đặt hàng (`Checkout`): kiểm tra giỏ hàng, lưu `HoaDon`, `ChiTietHoaDons`, `ShippingDetails` vào CSDL trước, sau đó gửi email thông báo đơn hàng và xóa `Session` giỏ hàng.
- Tùy biến giao diện `_Layout.cshtml` với dòng bản quyền động `&copy; @DateTime.Now.Year – 89244020034 – Võ Phạm Ngọc Hà`.

## Cấu trúc thư mục trong repository

```text
Existing-Repository/
├── <Các bài hành thực trước đó>/
└── ASP-CORE/
    ├── README.md
    ├── SourceCode/                  # Mã nguồn ASP.NET Core MVC (_89244020034_VoPhamNgocHa)
    │   ├── Controllers/
    │   ├── Data/
    │   ├── Extension/
    │   ├── Models/
    │   ├── Validation/
    │   ├── Views/
    │   ├── wwwroot/
    │   ├── 89244020034_VoPhamNgocHa.csproj
    │   ├── Program.cs
    │   └── appsettings.example.json
    └── Report/
        ├── BaiTap_CaNhan_ASP_CORE_LMS.docx
        └── images/