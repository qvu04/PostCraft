# PostCraft — AI Content Generator for Social Media

Công cụ tạo nội dung bài đăng mạng xã hội bằng AI, nhắm đến chủ shop online và chủ homestay/khách sạn nhỏ tại Việt Nam.

---

## Vấn đề đang giải quyết

Chủ shop online và chủ homestay nhỏ tốn 15–30 phút mỗi ngày chỉ để nghĩ caption cho bài đăng — không chuyên về content, không có ngân sách thuê người viết, nhưng vẫn phải đăng bài đều đặn để tiếp cận khách hàng.

**PostCraft giải quyết:** Nhập thông tin sản phẩm/phòng → chọn nền tảng → AI tạo ngay 3 phiên bản caption sẵn dùng, chỉ cần copy paste.

---

## Đối tượng người dùng (MVP)

- **Chủ shop online:** bán quần áo, mỹ phẩm, đồ ăn, phụ kiện... cần đăng sản phẩm hàng ngày lên Facebook/Instagram.
- **Chủ homestay / khách sạn nhỏ:** cần đăng phòng, ưu đãi, thông báo còn phòng lên mạng xã hội.

---

## Tính năng MVP

### Input (người dùng nhập)
- Mô tả sản phẩm / dịch vụ / phòng (text tự do)
- Chọn nền tảng: Facebook / Instagram / TikTok / Threads
- Chọn tone giọng văn: Chuyên nghiệp / Vui vẻ thân thiện / Gấp — sale sốc
- Chọn loại bài: Giới thiệu sản phẩm / Khuyến mãi / Còn phòng / Review khách hàng

### Output (AI tạo ra)
- 3 phiên bản caption khác nhau, tối ưu cho nền tảng đã chọn
- Mỗi caption gồm: nội dung chính + hashtag phù hợp + emoji (nếu cần)
- Nút copy nhanh từng phiên bản
- Nút "Tạo lại" nếu chưa ưng

---

## Tech Stack

| Layer | Công nghệ |
|-------|-----------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| UI | TailwindCSS + shadcn/ui |
| AI | OpenRouter API (GPT-4o-mini) |
| Backend | Next.js API Routes (không cần server riêng) |
| Deploy | Vercel |

> Không cần database cho MVP. Mọi thứ chạy stateless — nhập → generate → copy.

---

## Cấu trúc dự án (dự kiến)

```
PostCraft/
├── src/
│   ├── app/
│   │   ├── page.tsx              # Trang chính — form + kết quả
│   │   ├── layout.tsx
│   │   └── api/
│   │       └── generate/
│   │           └── route.ts      # API route gọi OpenRouter
│   ├── components/
│   │   ├── InputForm.tsx         # Form nhập thông tin
│   │   ├── PlatformSelector.tsx  # Chọn nền tảng
│   │   ├── ToneSelector.tsx      # Chọn tone giọng văn
│   │   └── CaptionResult.tsx     # Hiển thị 3 caption + nút copy
│   ├── lib/
│   │   └── openrouter.ts         # Wrapper gọi AI API
│   └── types/
│       └── index.ts              # TypeScript types
├── .env.local                    # OPENROUTER_API_KEY
├── package.json
└── README.md
```

---

## Luồng hoạt động

```
User điền form
  → Chọn nền tảng + tone + loại bài
  → Nhấn "Tạo nội dung"
  → Next.js API route nhận request
  → Gọi OpenRouter (GPT-4o-mini) với prompt được build sẵn
  → Trả về 3 caption
  → User đọc, copy cái nào ưng, paste lên mạng xã hội
```

---

## Roadmap sau MVP

### V1.1 — Thêm giá trị
- [ ] Lưu lịch sử caption (localStorage)
- [ ] Chỉnh sửa caption trực tiếp trước khi copy
- [ ] Xem trước giao diện bài đăng (preview giả lập FB/IG)

### V1.2 — Mở rộng người dùng
- [ ] Đăng nhập / tài khoản (lưu lịch sử lên cloud)
- [ ] Template có sẵn theo ngành (thời trang / ẩm thực / homestay)
- [ ] Tạo caption từ ảnh sản phẩm (image input)

### V2.0 — Monetization
- [ ] Free: 5 lần generate/ngày
- [ ] Pro (99k/tháng): không giới hạn + template premium + lưu trữ
- [ ] Tích hợp thanh toán (VNPay / MoMo)

---

## Cài đặt & Chạy dự án

```bash
# Clone dự án
git clone <repo-url>
cd PostCraft

# Cài dependencies
npm install

# Tạo file .env.local
cp .env.example .env.local
# Điền OPENROUTER_API_KEY vào .env.local

# Chạy development
npm run dev
```

---

## Biến môi trường

```env
OPENROUTER_API_KEY=your_api_key_here
```

Lấy API key tại: https://openrouter.ai/keys

---

*Mục tiêu: ship MVP trong 1 tuần, có người dùng thật dùng trong tuần thứ 2.*
