# Bắt đầu với Embra

Embra là hosting app và PostgreSQL cho developer và team nhỏ tại Việt Nam: deploy từ GitHub, database riêng có review migration, backup liên tục và restore theo thời điểm. Máy chủ đặt tại TP.HCM.

[Website](https://embra.cloud/) · [Bảng giá](https://embra.cloud/bang-gia/) · [GitHub](https://github.com/embra-labs) · [Hỗ trợ / Báo lỗi](https://github.com/embra-labs/.github/blob/main/SUPPORT.md)

**Beta trả phí từ 25/10/2026.** Bạn tự đăng ký được: đăng nhập [console](https://console.embra.cloud/) bằng GitHub (tài khoản từ 30 ngày tuổi) là có 14 ngày dùng thử miễn phí. App và database production có [cam kết uptime 99,9% mỗi tháng](https://embra.cloud/terms/#uptime). Embra đang chạy trên một server, chưa có failover.

## Có phù hợp với dự án của bạn?

Bạn đang xây website, web app hoặc API, và người viết code cũng là người cấu hình server và deploy. Embra gom app và database vào một project để bạn không phải tự nối phần vận hành giữa hai thứ. Beta tập trung vào frontend, Node.js / Next.js và PostgreSQL. Bạn có thể bắt đầu từ frontend rồi thêm backend sau.

## Có gì trong beta

- Deploy từ GitHub qua dashboard, Embra tự build từ mã nguồn.
- PostgreSQL riêng. Migration được chạy thử trên bản sao và hiện tác động trước khi bạn duyệt.
- Backup liên tục, restore về thời điểm bất kỳ trong 7 ngày gần nhất ra một bản riêng để kiểm tra.
- Worker, cron và bucket lưu file. File trong bucket chưa có bản sao lưu.
- Domain riêng + HTTPS, log và metrics.
- [CLI](https://docs.embra.cloud/cli/cai-dat/) và [MCP](https://docs.embra.cloud/huong-dan/mcp/). Qua MCP, agent được build, tạo plan, chạy thử migration và đọc log, nhưng không được duyệt, xoá, export hay restore. Deploy production mặc định chờ Owner hoặc Admin duyệt.
- Tự xuất app và dữ liệu trên dashboard (Cài đặt → Export): image, manifest, pg_dump và danh sách object, không kèm giá trị secret.

Chưa có: queue, auth, email, realtime.

## Chọn bước tiếp theo

| Bạn muốn… | Bắt đầu ở đây |
| :--- | :--- |
| Xem giá | [Bảng giá](https://embra.cloud/bang-gia/): tài khoản 49.000đ, mỗi database 79.000đ, RAM dùng thật 260.000đ mỗi GiB. App nhỏ có một database khoảng 171.000đ mỗi tháng |
| So Embra với Vercel, Supabase, Railway, Render, VPS | [So sánh](https://embra.cloud/so-sanh/) |
| Bắt đầu dùng | [Bắt đầu nhanh](https://docs.embra.cloud/bat-dau/bat-dau-nhanh/) |
| Hiểu một lần deploy đi qua những đâu | [Bài kiến trúc](https://embra.cloud/engineering/how-embra-works/) |
| Đọc thử nghiệm kỹ thuật và xem số liệu | [Engineering](https://embra.cloud/engineering/). Kết quả lab, không phải cam kết production |
| Chuẩn bị app có database trước khi deploy | [Hướng dẫn deploy với Postgres](https://embra.cloud/engineering/deploy-with-postgres/), dùng được cả khi tự host |
| Hiểu quyền truy cập dữ liệu, restore và hỗ trợ | [Hỏi đáp](https://embra.cloud/hoi-dap/) |
| Xem Embra vừa cập nhật gì | [Changelog](https://github.com/embra-labs/.github/blob/main/docs/changelog.md) |

## Bắt đầu như thế nào

1. Đăng nhập [console](https://console.embra.cloud/) bằng GitHub, workspace dùng thử có sẵn.
2. Chọn repo rồi deploy theo [Bắt đầu nhanh](https://docs.embra.cloud/bat-dau/bat-dau-nhanh/). Chuyển app đang chạy thật thì nhắn Embra, hai bên thử restore trên bản sao database trước.
3. Muốn chạy tiếp sau 14 ngày thì nạp tiền bằng VietQR. Chưa từng nạp thì app tạm dừng, dữ liệu giữ 30 ngày rồi bị xoá.

## Những điều cần biết

**Chi phí:** giá niêm yết là số tiền bạn chuyển. Embra chưa có pháp nhân nên chưa xuất hoá đơn VAT. Xem [bảng giá](https://embra.cloud/bang-gia/).

**Phục hồi:** rollback code và restore database là hai việc khác nhau. Restore về mốc cũ có thể bỏ các lần ghi sau mốc đó.

**Dữ liệu ứng dụng:** Owner hoặc Admin tự xuất app và dữ liệu trên dashboard (Cài đặt → Export). Embra đọc log, metrics hay database của bạn bằng token vận hành thì có ghi lại kèm lý do; lệnh quản trị và lần vào thẳng máy chủ lúc xử lý sự cố thì không ([Quyền riêng tư](https://embra.cloud/privacy/#truy-cap-van-hanh)). Bạn chịu trách nhiệm code và logic ứng dụng.

**Dữ liệu đăng ký:** xem [thông báo xử lý dữ liệu](https://embra.cloud/chinh-sach-du-lieu.html). Không gửi mật khẩu, token hoặc dữ liệu khách hàng qua form hay GitHub Issues.

**Hỗ trợ:** qua [hello@embra.cloud](mailto:hello@embra.cloud). Người trả lời là người làm Embra, cố gắng phản hồi trong ngày làm việc, chưa có hỗ trợ 24/7.

---

[Xem bảng giá →](https://embra.cloud/bang-gia/)

Cập nhật ngày 23/12/2026.
