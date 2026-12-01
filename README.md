<div align="center">

# 🛒 TechShop AWS E-commerce Platform

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=2800&pause=900&color=2563EB&center=true&vCenter=true&width=900&lines=Laravel+E-commerce+Platform;AWS+Cloud+Deployment;Customer+%E2%86%92+Cart+%E2%86%92+Checkout+%E2%86%92+Order" alt="Typing SVG" />

<br/>

<img src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" width="420" alt="Animated coding banner" />

<br/>

<img src="https://skillicons.dev/icons?i=php,laravel,mysql,aws,docker,git" alt="Technology Icons" />

<br/>

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS%20%7C%20S3-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Demo%20Ready-22C55E?style=flat-square)
![HTTPS](https://img.shields.io/badge/HTTPS-Let's%20Encrypt-16A34A?style=flat-square)

</div>

---

TechShop là hệ thống thương mại điện tử thiết bị công nghệ được xây dựng cho môn Cloud Computing. Dự án sử dụng Laravel theo mô hình Modular Monolith và được triển khai trên AWS để minh họa một hệ thống web có database quan hệ, object storage, phân quyền, network security và monitoring.

> Đây là source chính thức của project. Không commit `.env`, credentials, dữ liệu khách hàng hoặc AWS secrets vào repository.

## 1. Mục tiêu dự án

- Xây dựng storefront cho khách hàng: catalog, tìm kiếm, lọc, giỏ hàng, checkout, đơn hàng và tài khoản.
- Xây dựng khu vực Admin để quản lý sản phẩm, tồn kho, đơn hàng, thanh toán, voucher và người dùng.
- Triển khai ứng dụng Laravel trên Amazon EC2, kết nối Amazon RDS MySQL và Amazon S3.
- Áp dụng IAM Role, Security Group, HTTPS và CloudWatch trong môi trường AWS.

## 2. Kiến trúc hệ thống

```text
Customer / Admin
       |
       | HTTPS
       v
DuckDNS + Apache trên Amazon EC2
       |
       | Laravel 13 · Sanctum · REST APIs
       +--------------------+---------------------+
       |                    |                     |
       v                    v                     v
Amazon RDS MySQL       Amazon S3              CloudWatch
private database       catalog images          logs and metrics
```

Ứng dụng được tổ chức theo hướng:

```text
Route -> Controller -> Service -> Repository -> Database / S3
                         |
                         +-> Validation, authorization, business rules
```

Blade cung cấp page shell và giao diện; Vanilla JavaScript gọi REST API để nạp dữ liệu và xử lý tương tác.

## 3. Chức năng

### Customer

- Đăng ký, đăng nhập, đăng xuất và cập nhật hồ sơ.
- Xem danh mục, tìm kiếm, lọc và xem chi tiết sản phẩm/biến thể.
- Giỏ hàng cho khách và người dùng đã đăng nhập; tự đồng bộ giỏ sau đăng nhập.
- Checkout COD hoặc VietQR demo.
- Xem lịch sử đơn hàng, chi tiết đơn hàng và hủy đơn Pending.
- Yêu thích sản phẩm, voucher và gợi ý sản phẩm.

### Admin

- Dashboard tổng quan.
- Quản lý danh mục, sản phẩm, biến thể, ảnh catalog và tồn kho.
- Quản lý trạng thái đơn hàng và thanh toán COD/VietQR.
- Quản lý voucher và người dùng.
- Phân quyền bằng role/permission và bảo vệ route Admin bằng middleware.

## 4. Công nghệ

| Nhóm | Công nghệ |
| --- | --- |
| Backend | PHP 8.3+, Laravel 13, Laravel Sanctum |
| Database | MySQL 8 / Amazon RDS MySQL |
| Frontend | Blade, Vanilla JavaScript, CSS, Bootstrap utilities |
| Object storage | Amazon S3, Flysystem AWS S3 adapter |
| Runtime | Apache trên Amazon EC2; Docker cho local development |
| Cloud | VPC, Security Groups, IAM Role, CloudWatch, DuckDNS, Let's Encrypt |
| Testing | PHPUnit Feature/Unit tests, static checks, smoke tests |

## 5. Cấu trúc source

```text
app/                 Backend, models và module services
app/Modules/         Identity, Catalog, Cart, Order, Payment, Voucher...
bootstrap/           Laravel bootstrap/cache
config/              Cấu hình ứng dụng
database/            Migrations và seeders
deploy/ec2/          Readiness check và deployment script
docs/                Tài liệu kiến trúc, kế hoạch và quy tắc dự án
public/              CSS, JavaScript, ảnh và entrypoint public
resources/views/     Blade templates
routes/              Web/API routes
tests/               Feature và Unit tests
```

Các file ở thư mục gốc như `artisan`, `composer.json`, `Dockerfile`, `docker-compose.yml` và `phpunit.xml` là cấu hình chuẩn của Laravel/Composer/Docker, không nên di chuyển sang folder khác.

## 6. Chạy local bằng Docker

### Yêu cầu

- Docker Desktop và Docker Compose.
- Git.

### Khởi động

```bash
cp .env.example .env
docker compose up -d --build
docker compose exec app php artisan migrate --seed
```

Mở:

- Storefront: `http://localhost:8000`
- Admin: `http://localhost:8000/admin`

`.env` chỉ dùng cho môi trường local và không được commit. Tài khoản demo được tạo bởi seeder cho môi trường local/staging; thông tin credentials không được nhúng vào giao diện frontend.

## 7. Database và storage

Schema được quản lý bằng Laravel migrations. Các nhóm bảng chính gồm:

- Identity: `roles`, `permissions`, `role_permissions`, `users`.
- Catalog: `categories`, `products`, `product_variants`, `product_images`, `variant_images`, `inventory`.
- Cart: `carts`, `cart_items`.
- Order/payment: `orders`, `order_items`, `payments`, `payment_attempts`, `order_status_histories`.
- Supporting features: `favorites`, `vouchers`, `voucher_redemptions`.

Ảnh catalog có thể dùng local public disk ở local hoặc S3 private disk ở staging. Ứng dụng tạo URL thông qua service thay vì hard-code URL S3 trong frontend.

## 8. Kiểm thử và quality checks

Các kiểm tra static đã chạy trong release:

```bash
composer validate --no-check-publish
node --check public/assets/js/pages/account.js
find app config routes database/migrations tests -name '*.php' -print0 | xargs -0 -n1 php -l
php artisan view:cache
php artisan route:list
git diff --check
```

Staging đã được kiểm tra production readiness, Blade/config/route cache và smoke test đăng nhập Admin. Trang đăng nhập HTTPS không còn credentials demo trong HTML; `/api/auth/login` và `/api/auth/me` trả HTTP 200 khi dùng tài khoản demo đã cấu hình trên staging.

PHPUnit có Feature tests cho authentication, CSRF, Admin access, cart, checkout/VietQR, catalog image, order workflow và recommendation. Khi tạo database test cô lập, chạy:

```bash
php artisan test
```

Không chạy PHPUnit trên database local hoặc production. Trong môi trường phát triển hiện tại, PHPUnit chưa chạy đầy đủ vì MySQL test chưa được cấp quyền kết nối; đây là giới hạn môi trường kiểm thử, không phải kết quả xác nhận toàn bộ test đã pass.

## 9. Triển khai EC2

Script triển khai nằm tại `deploy/ec2/deploy_application.sh`. Script yêu cầu source đã có sẵn trên EC2, `.env` production hợp lệ và kiểm tra `APP_ENV=production` trước khi chạy.

Kiểm tra không thay đổi dữ liệu:

```bash
bash deploy/ec2/application_readiness.sh
bash deploy/ec2/deploy_application.sh --dry-run
```

Deploy source thông thường:

```bash
bash deploy/ec2/deploy_application.sh
```

Không dùng `--migrate`, `--seed` hoặc `--import-catalog` nếu release không yêu cầu thay đổi database/catalog. Trước deploy production cần backup, xác nhận rollback và kiểm tra đúng `.env`/database.

Website demo hiện tại: [https://techshop-demo.duckdns.org](https://techshop-demo.duckdns.org)

## 10. AWS deployment status

Các thành phần đã được xác minh cho môi trường staging/demo:

- Amazon EC2 chạy Laravel qua Apache.
- HTTPS với DuckDNS và Let's Encrypt; HTTP chuyển hướng sang HTTPS.
- Amazon RDS MySQL chạy private.
- Amazon S3 có Block Public Access và SSE-S3 encryption mặc định.
- EC2 sử dụng IAM Role thay vì long-lived AWS access key.
- CloudWatch có log Laravel/Apache và metric EC2 cơ bản.

Trong phạm vi bài demo chưa triển khai Application Load Balancer, CloudFront, Multi-AZ RDS, Auto Scaling hoặc CI/CD pipeline.

## 11. Giới hạn phạm vi

- VietQR là luồng chuyển khoản demo, không tự động đối soát giao dịch ngân hàng.
- Chưa thực hiện load/performance test hoặc disaster-recovery restore drill.
- S3 Versioning và Lifecycle chưa bật trong phạm vi demo.
- PHPUnit cần database test cô lập để chạy đầy đủ.
- Các tính năng CloudFront, ALB, Auto Scaling, Multi-AZ và CI/CD nằm ngoài phạm vi release hiện tại.

## 12. Release và repository workflow

- Nhánh chính thức: `main`.
- Release source gần nhất: `564c4d9` — sửa hiển thị trạng thái đơn hàng Customer.
- Commit trước đó: `f7e430b` — gỡ credentials demo khỏi frontend.
- Không commit `.env`, vendor, log, cache, dữ liệu runtime hoặc credentials.
- Mọi thay đổi database/AWS cần review, backup, validation và phương án rollback.

Tài liệu kiến trúc và quy tắc dự án nằm trong `docs/` và [working_rule.md](working_rule.md). Các tài liệu nộp bài/evidence có thể quản lý riêng ngoài source code để repository gọn và tránh chứa thông tin nhạy cảm.
