# GG88 Web – Bản dựng sảnh game trực tuyến

Project web fullstack xây dựng bằng **Next.js App Router + PostgreSQL + Drizzle ORM + Tailwind CSS**.

## Tính năng chính

- Trang chủ sảnh game, banner, jackpot, game HOT, nhà cung cấp
- Đăng ký tài khoản nhận ngay **100.000đ**
- Đăng nhập/đăng xuất bằng session cookie, mật khẩu băm an toàn
- Ví tiền, nạp/rút mô phỏng, lịch sử giao dịch và lịch sử cược
- Thể thao & E-Sports: bảng kèo, phiếu cược, vé cược tự trả kết quả mô phỏng
- Casino: Baccarat, Ba Cào, Rồng Hổ, Roulette, Blackjack/Xì Dách
- Nổ Hũ, Tài Xỉu, Bầu Cua, Xóc Đĩa, Bắn Cá, Đá Gà, Xổ Số, Mega 6/45
- Khuyến mãi: điểm danh hằng ngày, vòng quay may mắn, thưởng nạp đầu
- VIP 0–10 theo tổng cược tích lũy

## Chạy local

Yêu cầu: Node.js 20+, PostgreSQL.

```bash
npm install
cp .env.example .env
# sửa DATABASE_URL trong .env trỏ tới database PostgreSQL của bạn
npx drizzle-kit push
npm run dev
```

Mở: http://localhost:3000

## Đưa lên GitHub

1. Giải nén file ZIP (nếu bạn tải bản đóng gói).
2. Tạo repository mới trên GitHub.
3. Upload toàn bộ file/folder trong project lên repository, **không upload** `node_modules`, `.next`, `.env`.
4. Commit với nội dung ví dụ: `Initial commit - GG88 web`.

Hoặc dùng Git:

```bash
git init
git add .
git commit -m "Initial commit - GG88 web"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

## Deploy thành web thật

Project này có API server và database PostgreSQL nên **không deploy trực tiếp bằng GitHub Pages** (GitHub Pages chỉ chạy web tĩnh). Cách chuẩn là kết nối GitHub với một nền tảng chạy Next.js như **Vercel**, **Render** hoặc **Railway**.

### Deploy bằng Vercel

1. Tạo database PostgreSQL trên Neon/Supabase/Railway.
2. Vào Vercel → **Add New Project** → Import repository GitHub vừa tạo.
3. Framework Preset chọn **Next.js**.
4. Thêm Environment Variable:

```env
DATABASE_URL=postgresql://user:password@host:5432/database
```

5. Deploy.
6. Sau khi có DATABASE_URL thật, chạy lệnh tạo bảng database từ máy local:

```bash
npm install
DATABASE_URL="postgresql://..." npx drizzle-kit push
```

Nếu dùng Windows PowerShell, hãy sửa tạm `dbCredentials.url` trong `drizzle.config.json` thành DATABASE_URL production rồi chạy `npx drizzle-kit push`.

## Ghi chú

- Không commit file `.env` lên GitHub.
- File `.env.example` chỉ là mẫu, không chứa mật khẩu thật.
- Đây là bản dựng phục vụ học tập/trải nghiệm giao diện và luồng chức năng.