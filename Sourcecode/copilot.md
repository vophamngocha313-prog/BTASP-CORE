# Nguyên tắc làm việc cho Copilot / Codex (ASP.NET Core MVC - .NET 10)

Tài liệu này là **nguồn sự thật duy nhất** cho dự án `89244020034_VoPhamNgocHa` (theo `BaiTap_CaNhan_ASP_CORE_LMS.pdf`). Mọi thay đổi code phải tuân thủ nghiêm ngặt các quy tắc dưới đây.

## 1. Ràng buộc cốt lõi (KHÔNG tự ý làm khác)
- **Không** đổi kiến trúc, không tự ý thêm thư viện/NuGet mới, không chuyển sang Minimal API, Razor Pages hay Blazor.
- **Không** sửa `appsettings.json` để chèn mật khẩu thật, connection string có credential hoặc App Password thật.
- **Không** tự ý đổi tên class, tên thuộc tính, tên action, tên route hoặc tên bảng mà tài liệu đã quy định.
- **Giữ nguyên** `<Nullable>disable</Nullable>` trong `.csproj` và dùng SQL Server (`UseSqlServer`).
- Namespace chuẩn của dự án: `89244020034_VoPhamNgocHa` (thay cho `MSSV_HoVaTen` trong tài liệu).

## 2. Quy ước theo từng phần
- **Phần 5 (Models, Validation, DbContext, Scaffold Movie, Migration `Movie`, Route mặc định):**
  - `Movie`, `Genre`, `CheckDateGreaterThanTodayAttribute`, `GenreAttribute` đúng thuộc tính & validation.
  - `ApplicationDbContext` kế thừa `IdentityDbContext`, thêm `DbSet<Movie>`, `DbSet<Genre>`.
  - Scaffold `MoviesController` bằng `dotnet aspnet-codegenerator` (phiên bản `10.0.*` đã cài).
  - Sau khi thêm DbSet: chạy `dotnet ef migrations add Movie` và `dotnet ef database update`.
  - Đổi route mặc định sang `Movies` / `Index`.
- **Phần 6 (Scaffold Genre):**
  - Tạo `GenresController` và views bằng `dotnet aspnet-codegenerator`.
- **Phần 7 (Upload ảnh & hiển thị lưới):**
  - Trong `MoviesController`: tiêm `IWebHostEnvironment`, viết `SaveImageAsync` lưu vào `wwwroot/images` và trả về `/images/<guid><ext>`, ảnh mặc định `/images/no-image.jpg`.
  - Dropdown `GenreID` hiển thị `Name`.
  - `Create` (POST) & `Edit` (POST) xử lý ảnh đúng (Edit giữ ảnh cũ nếu không upload ảnh mới, có hidden `PicturePath`).
  - `Create.cshtml` & `Edit.cshtml` có `enctype="multipart/form-data"` và input file `PictureUpload`.
  - `Index.cshtml` hiển thị dạng lưới Bootstrap 5 kèm ảnh, thông tin và nút `Mua` (`AddToCart`).
- **Phần 8 (Shopping Cart bằng Session):**
  - `HoaDon` (`TongTien` kiểu `decimal`, `[Column(TypeName = "decimal(18,2)")]`) và `ChiTietHoaDon`.
  - Thêm `DbSet<HoaDon>`, `DbSet<ChiTietHoaDon>` → migration `HoaDon` & update DB.
  - `Program.cs`: đăng ký `AddSession` (timeout 100 phút) và `UseSession` sau `UseAuthorization`.
  - `Extension/SessionExtensions.cs` dùng `Newtonsoft.Json` (`ReferenceLoopHandling.Ignore`).
  - `AddToCart`, `RemoveFromCart`, `Views/Movies/AddToCart.cshtml`, `Views/Movies/Summary.cshtml`, cập nhật `Views/Shared/_LoginPartial.cshtml` (đặt `PartialAsync` sau `</ul>`).
- **Phần 9 (Checkout & Email):**
  - `ShippingDetail` (`Mobile` kiểu `string`), thêm `DbSet<ShippingDetail>` → migration `Shipping` & update DB.
  - `Views/Movies/Checkout.cshtml` và `Views/Movies/CheckoutCompleted.cshtml`.
  - `Extension/EmailServiceNew.cs` gửi SMTP Gmail (`smtp.gmail.com`, port 587, SSL).
  - `Checkout` trong `MoviesController`: lưu DB trước, gửi email sau (lỗi email không làm hỏng đơn), `Session.Remove("HoaDon")`.
  - `Views/Shared/_Layout.cshtml`: cập nhật footer `&copy; @DateTime.Now.Year – 89244020034 – Võ Phạm Ngọc Hà` (hoặc giữ đúng định dạng theo yêu cầu).
- **Phần 10 (Publish & chuẩn bị nộp):**
  - Lệnh publish: `dotnet publish -c Release -o ./publish`.
  - Nhớ nhắc người dùng lưu ý bảo mật khi đưa lên GitHub (`appsettings.example.json`, không commit secrets).

## 3. Quy trình làm việc bắt buộc của Copilot/Codex
1. Đọc file hiện có trước khi sửa.
2. Làm **đúng 1 phần** được yêu cầu trong prompt, liệt kê các file đã tạo/sửa.
3. Chạy `dotnet build` (nếu có thay đổi C#) và báo cáo rõ lỗi/cảnh báo nếu có.
4. Nếu thiếu thông tin hoặc gặp mâu thuẫn với tài liệu, **hỏi lại** thay vì tự đoán.