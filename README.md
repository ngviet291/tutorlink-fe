# TutorLink Frontend

Ứng dụng frontend web của TutorLink, xây dựng bằng React và TypeScript. Giao diện hỗ trợ các luồng dành cho học viên, gia sư và quản trị viên; dữ liệu nghiệp vụ được tích hợp qua API backend.

## 1. Giới thiệu TutorLink

TutorLink là nền tảng kết nối người học với gia sư. Frontend cung cấp các trang công khai để tìm gia sư, tìm lớp và xem hồ sơ; sau khi đăng nhập, người dùng có các chức năng theo vai trò như quản lý bài đăng, ứng tuyển, trò chuyện, ví và quản trị.

Repository này chứa phần frontend của TutorLink. Các luồng nghiệp vụ được tích hợp với backend thông qua API.

## 2. Các chức năng chính

Các chức năng được thể hiện hiện tại:

- Đăng ký học viên/gia sư, đăng nhập, xác thực mã đăng ký, quên và đặt lại mật khẩu.
- Tìm gia sư và tìm lớp; xem hồ sơ gia sư, học viên và chi tiết bài đăng.
- Tạo, sửa, xuất bản, đóng bài đăng; theo dõi bài đăng của tôi.
- Ứng tuyển lớp, xem danh sách ứng viên, chọn/từ chối ứng viên và xem gợi ý xếp hạng Top 5.
- Hồ sơ gia sư, hồ sơ môn dạy và chứng chỉ.
- Danh sách gia sư yêu thích dành cho học viên.
- Nhắn tin, trạng thái kết nối realtime, thông báo.
- Đánh giá và khiếu nại liên quan đến đánh giá.
- Ví gia sư: nạp tiền, giao dịch, thanh toán phí và gửi yêu cầu rút tiền.
- Chatbot hỗ trợ tìm kiếm/nội dung TutorLink.
- Trang quản trị thống kê, người dùng, duyệt gia sư, môn học, bài đăng/đăng ký, giao dịch, yêu cầu rút tiền, tỷ lệ phí và khiếu nại.

## 3. Công nghệ sử dụng

- React 19, TypeScript 6, Vite 8.
- React Router DOM 6; trang được tải lazy qua router.
- Tailwind CSS 4 và `@tailwindcss/vite`.
- Redux Toolkit và React Redux cho state ứng dụng.
- TanStack React Query 5 cho dữ liệu server và cache.
- React Hook Form cho biểu mẫu.
- Axios cho HTTP; STOMP.js và SockJS cho realtime.
- i18next và react-i18next cho giao diện tiếng Việt/tiếng Anh.
- Vitest, Testing Library và jsdom cho kiểm thử; Oxlint cho lint.

## 4. Kiến trúc Frontend

Ứng dụng chia theo feature. Mỗi feature thường tổ chức thành `api/` (gateway/hợp đồng), `service/` (nghiệp vụ), `hooks/` (kết nối UI và React Query), cùng `types/`, `mapper/` và `components/` khi cần.

- `src/app/`: router, Redux store và khởi tạo i18n.
- `src/config/`: cấu hình môi trường, dependency container, Axios HTTP clients, token refresh và realtime client.
- `src/features/`: các module auth, tutor, student, post, application, wallet, chat, notification, admin và các nghiệp vụ liên quan.
- `src/shared/`: thành phần dùng chung, layout, guards, hooks, tiện ích, kiểu dữ liệu và realtime bridge.
- Redux Toolkit giữ state giao diện/toast, xác thực và một số state theo feature; TanStack Query quản lý dữ liệu lấy từ server. Query mặc định có `staleTime` 30 giây, không refetch khi focus và retry một lần.
- `src/config/di/container.ts` khởi tạo các HTTP gateway và service. Public client không gắn token; private client gắn Bearer token và xử lý refresh khi nhận 401.
- `src/app/router.tsx` định nghĩa route công khai, guest-only, route yêu cầu đăng nhập và route giới hạn theo role. Các trang được lazy load. Layout dùng chung gồm PublicLayout, AppLayout, AuthShell, cùng Navbar, Sidebar, MobileBottomNav và Footer; component UI dùng chung nằm trong src/shared/components/ui/.
- Realtime chat và thông báo sử dụng STOMP/SockJS; cấu hình mặc định lấy URL từ API base URL cộng `/ws`.

## 5. Cấu trúc thư mục

```text
.
├── docs/                 # Tài liệu hướng dẫn tracking
├── public/               # Tài nguyên tĩnh
├── src/
│   ├── app/              # Router, store, i18n
│   ├── assets/           # Hình ảnh và tài nguyên import trong ứng dụng
│   ├── config/           # Env, HTTP, DI, token, realtime
│   ├── constants/        # Route, query key, enum và hằng số
│   ├── features/         # Các feature nghiệp vụ
│   ├── pages/            # Trang theo route, gồm pages/admin/
│   └── shared/           # UI, layout, guards, hooks, types, utils
├── .env                  # Cấu hình cục bộ, được Git ignore
├── package.json          # Dependencies và npm scripts
├── package-lock.json     # Lockfile npm
├── vite.config.ts        # Cấu hình Vite và Vitest
└── tsconfig*.json        # Cấu hình TypeScript
```

## 6. Yêu cầu môi trường

- Node.js `^20.19.0` hoặc `>=22.12.0` (theo yêu cầu của Vite trong dependency đã cài).
- npm tương thích với Node.js.
- Backend TutorLink đang chạy và có thể truy cập nếu muốn sử dụng API nghiệp vụ.

Repository có `package-lock.json`, vì vậy hướng dẫn dưới đây sử dụng npm. File `.env.example` chứa mẫu cấu hình không có thông tin bí mật.

## 7. Clone repository và mở bằng VS Code

Mở terminal tại thư mục muốn lưu project, sau đó chạy:

```bash
git clone https://github.com/ngviet291/tutorlink-fe.git
cd tutorlink-fe
code .
```

Lệnh `code .` mở thư mục project hiện tại bằng Visual Studio Code. Nếu terminal chưa nhận lệnh `code`, hãy mở thư mục `tutorlink-fe` trực tiếp từ VS Code.

## 8. Cài đặt project

Tại thư mục gốc:

```bash
npm install
cp .env.example .env
```

Chỉnh `.env` theo backend và dịch vụ bạn sử dụng. File `.env` bị Git ignore; không commit token, mật khẩu hoặc thông tin bí mật.

## 9. Cấu hình Environment Variables

Vite nạp biến môi trường từ file `.env` ở thư mục gốc. Các biến `VITE_*` được đưa vào bundle phía trình duyệt, vì vậy không đặt secret vào những biến này.

| Biến | Mục đích |
|---|---|
| `VITE_API_BASE_URL` | URL gốc của API backend; cần thiết cho HTTP API và URL realtime mặc định. |
| `VITE_WS_URL` | URL STOMP/SockJS tùy chọn; mặc định là `VITE_API_BASE_URL` cộng `/ws`. |
| `VITE_CHATBOT_API_URL` | Endpoint chatbot bên ngoài tùy chọn; nếu để trống, chatbot dùng endpoint backend. |
| `VITE_CHATBOT_API_KEY` | Bearer key tùy chọn cho chatbot bên ngoài. Giá trị phía frontend không được xem là secret an toàn. |
| `VITE_TRACKING_ENABLED` | Tắt tracking bằng giá trị `false`; mặc định tracking được bật. |
| `VITE_TRACKING_FLUSH_SECONDS` | Chu kỳ gửi batch tracking tính bằng giây; nếu không hợp lệ/dương, dùng mặc định trong source (5 giây). |
| `VITE_GA_ID` | Google Analytics ID tùy chọn. |
| `VITE_SUPPORT_EMAIL` | Email hỗ trợ hiển thị trong luồng tranh chấp; mặc định là email được đặt trong source. |
| `VITE_VIETQR_SIMULATE` | Bật mô phỏng callback VietQR khi chạy development nếu đặt `true`. Chỉ dùng để phát triển. |
| `VITE_VIETQR_CALLBACK_USERNAME` | Tài khoản callback cần thiết cho mô phỏng VietQR ở development. |
| `VITE_VIETQR_CALLBACK_PASSWORD` | Mật khẩu callback cần thiết cho mô phỏng VietQR ở development. |

Ví dụ cấu hình tối thiểu (thay URL bằng địa chỉ backend của bạn):

```dotenv
VITE_API_BASE_URL=http://localhost:8080
```

Hai biến callback VietQR được đóng gói vào ứng dụng trình duyệt khi bật mô phỏng. Không đưa thông tin tài khoản thật hoặc bí mật dùng ở production vào frontend; không bật mô phỏng này trong bản production.

## 10. Chạy project ở môi trường development

```bash
npm run dev
```

Vite mặc định phục vụ tại `http://localhost:5173`. Cấu hình hiện tại bind host `0.0.0.0`.

## 11. Build production

```bash
npm run build
```

Lệnh chạy TypeScript project build (`tsc -b`) rồi tạo bundle production bằng Vite trong thư mục `dist/`.

Xem thử bản build cục bộ:

```bash
npm run preview
```

## 12. Kết nối Backend

Đặt `VITE_API_BASE_URL` thành URL gốc của backend đang chạy. Các HTTP client cấu hình timeout 15 giây; private client gắn access token và thử refresh khi gặp 401. URL realtime mặc định là `<VITE_API_BASE_URL>/ws`, hoặc có thể ghi đè bằng `VITE_WS_URL`.

Frontend và backend cần thống nhất API contract, quyền truy cập, CORS và cấu hình realtime. Mã nguồn dùng các endpoint phiên bản `/v1` cho nhiều feature; response envelope HTTP được xử lý theo dạng `{ code, message, data }` tại HTTP client. Tham khảo gateway từng feature để biết endpoint và DTO cụ thể.

## 13. Backend Repository

Backend Repository:
[GitHub - TutorLink Backend](https://github.com/ngviet291/tutorlink-be)


## 14. Các role và chức năng chính

| Vai trò | Chức năng được thể hiện trong frontend |
|---|---|
| Student (học viên) | Tìm gia sư, đăng bài tìm gia sư, quản lý bài đăng/ứng viên, lưu gia sư yêu thích, chat, đánh giá và khiếu nại. |
| Tutor (gia sư) | Tìm lớp, ứng tuyển, quản lý hồ sơ giảng dạy/chứng chỉ, đăng bài tìm học viên, chat, ví và các nghiệp vụ phí/rút tiền. |
| Admin (quản trị viên) | Xem thống kê; quản lý/duyệt hồ sơ gia sư, người dùng, môn học, bài đăng/đăng ký, giao dịch, rút tiền, phí và khiếu nại. |

Route được bảo vệ ở frontend theo trạng thái đăng nhập và role; backend vẫn cần thực thi kiểm tra quyền cho API.

## 15. Tài khoản test mặc định

Các tài khoản dưới đây dùng để kiểm tra các luồng theo từng vai trò:

| Vai trò | Email | Mật khẩu | Ghi chú |
|---|---|---|---|
| Học viên | `match.student1@gmail.com` | `Student@123` | Tài khoản học viên test |
| Gia sư | `rec.tutor@gmail.com` | `Tutor@123` | Tài khoản gia sư test |
| Admin | `admin@gmail.com` | `Admin@123` | Tài khoản admin test |

Chỉ sử dụng các tài khoản này trong môi trường test; không dùng cho production.

## 16. API/Backend integration

Các gateway HTTP được tổ chức trong `src/features/<feature>/api/`, service nghiệp vụ ở `src/features/<feature>/service/`, và dependency được lắp ghép trong `src/config/di/container.ts`. Một số nhóm API chính:

- Auth: `/v1/auth`.
- Bài đăng: `/v1/posts`.
- Ứng tuyển/thanh toán: gateway ứng tuyển và ví trong các feature tương ứng.
- Tracking: `/v1/tracking/events`.
- Chatbot: mặc định `/v1/chatbot`; có thể cấu hình endpoint bên ngoài.
- Các gateway khác bao gồm tutor, user, student, subject, favorite, review, notification, chat và admin.

Access/refresh token được quản lý qua storage abstraction; private HTTP client tự thêm Bearer token và xử lý refresh. Chat và thông báo có binding realtime riêng. Kiểm tra các file gateway/DTO tương ứng trước khi thay đổi hợp đồng API.

## 17. Các lưu ý khi development

- Đổi ngôn ngữ qua giao diện: i18next khởi tạo tiếng Việt hoặc tiếng Anh, lưu lựa chọn trong localStorage; tiếng Việt là fallback. Một số nội dung giao diện vẫn được viết trực tiếp bằng tiếng Việt.
- Biểu mẫu dùng React Hook Form; quy tắc đăng nhập/đăng ký được đặt trong feature auth và các component/page tương ứng.
- VietQR simulation chỉ có hiệu lực ở development và yêu cầu callback backend; không dùng cấu hình callback trong production.
- Thư mục `docs/tracking/` có hướng dẫn kiểm tra tích hợp tracking; một số điểm trong tài liệu được đánh dấu cần xác minh với backend thực tế.

## 18. NPM scripts

Các lệnh dưới đây lấy từ `package.json`:

| Lệnh | Tác dụng |
|---|---|
| `npm run dev` | Chạy Vite development server. |
| `npm run build` | Chạy `tsc -b` và build production bằng Vite. |
| `npm run preview` | Preview bản build Vite. |
| `npm run lint` | Chạy Oxlint. |
| `npm test` | Chạy Vitest một lượt (`vitest run`). |