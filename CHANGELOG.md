# Changelog

## Code.gs 7 — khoản thu qua Telegram (không cần cài lại app)

- `thu 15tr lương ck`, `thu nhập 2tr …` hoặc `+2tr bán quần áo cũ`: ghi thành **khoản thu**. Chỉ xét từ khoá thu, không
  khớp thì 💰 Thu nhập khác (trước đây `bán quần áo cũ` bị ghi thành chi 👗 Quần áo). Cách nhận tiền nhớ riêng với cách
  trả, nên lương không bị ghi vào Ví MoMo vì lần trước trả cà phê bằng MoMo.
- Số tiền đứng sau chữ (`Lãnh lương 71022k T11`, `lương: 10.000.000`): bot đọc được, nhưng hỏi **✓ Ghi / ✖️ Không**
  trước khi ghi, vì câu như vậy có thể chỉ là nói chuyện trong nhóm. Chỉ nhận số có đơn vị (`k`, `tr`, `triệu`) hoặc viết
  đủ (`71.022.000`), nên `tháng 11` không thành 11.000 ₫.
- Tin **đã sửa** mà bot chưa ghi thì bot đọc lại như tin mới; tin đã ghi hoặc đã hỏi thì sửa không đổi gì.
- Cài: `docs/DEPLOY.md` mục H8.

## 1.5.1 — không tính trùng, ngày chi

Release note cho người dùng: `docs/RELEASE-NOTES-1.5.1.md`. Quy tắc chống trùng: `docs/DEDUPE.md`.

- **Một quy tắc chống trùng cho mọi đường nhập** (`dedupe.py`): email, iPhone, Telegram, ảnh chụp, form trên Mac.
  Email MoMo/Shopee/TikTok khớp **đúng một** khoản ghi tay (cùng loại, số tiền khớp chính xác, cách trả không mâu thuẫn —
  email MoMo không bao giờ khớp khoản "Tiền mặt" —, ngày ghi tay từ 1 ngày trước tới 3 ngày sau ngày trong email) thì
  **gộp**: giữ mô tả và hạng mục người dùng chọn, nhãn **🔗 Email MoMo**, nút **Tách ra** để gỡ. Dòng email vẫn còn
  (`status = 'merged'`, không tính, không hiện, không lên bản sao Sheet). Khớp từ hai khoản trở lên thì không đoán: dòng
  email vào "Không tính" + 🔔 "Có thể trùng", người dùng chọn khoản đúng. Khoản nào về trước cũng được.
- **Hai khoản do người ghi không bao giờ tự gộp**: cùng số tiền, cùng ngày, khác người ghi hoặc khác kênh thì cả hai
  được đánh dấu **⚠️ Có thể trùng** (vẫn tính) và có 🔔; cửa sổ giao dịch có **Trùng — bỏ khoản này / Khác khoản — giữ
  cả hai**. Một người ghi hai lần cùng kênh (hai bữa trưa 45k) thì không hỏi.
- Email MoMo tự ghi cách trả **Ví MoMo**. Chip **Shopee / TikTok / MoMo** ở Giao dịch gồm cả khoản trả bằng ví đó (trước
  đây chỉ khoản đến từ email). Xoá khoản ghi tay đã gộp thì email tính lại.
- Cột mới trong `transactions`: `entered_by`, `link_ref`, `dup_with`, `dup_state` (migration trong `db.init`).
- **Code.gs bản 6** (app vẫn chỉ cần bản 2): cột **Ngày chi** đọc từ `hôm qua`, `hôm kia`, `01/11`… trong nội dung (bot
  và phím tắt, không cần cài lại phím tắt), nút **📅 Đổi ngày**; cùng người gửi lặp trong 3 phút thì hỏi "➕ Vẫn ghi";
  hai người ghi cùng khoản thì cảnh báo trong nhóm với **↩️ Trùng — huỷ / ✔ Khác khoản** (`khác` trong Trạng thái, gửi
  cho Mac là `kept`); khoản ghi qua iPhone được đăng vào nhóm Telegram. Cài: `docs/DEPLOY.md` mục H7.

## 1.5.0 — bot Telegram, Gmail qua Google Sheet, thống kê sử dụng (beta)

Release note cho người dùng: `docs/RELEASE-NOTES-1.5.0.md`.

- **Gmail qua Google Sheet, không cần App Password** (cho tài khoản Google không hiện trang Mật khẩu ứng dụng: chỉ
  dùng passkey/khoá bảo mật, Advanced Protection…). `Code.gs` bản 3 có `batQuetEmail`: cứ 30 phút chép email
  Shopee/TikTok/MoMo trong Gmail của chủ sheet, **cả nội dung**, vào tab "Email" (giữ 90 ngày/1000 dòng, nội dung tối
  đa 45.000 ký tự). App Mac lấy các dòng mới mỗi lần đồng bộ iPhone (`a=emails`, theo trang, nhớ con trỏ) và đọc bằng
  đúng bộ đọc email IMAP: bỏ quảng cáo, áp đơn huỷ, mỗi đơn tính một lần kể cả khi cùng đơn về qua IMAP. Thư của vợ
  tới bằng bộ lọc chuyển tiếp trong Gmail của vợ. Chuông "✉️ N đơn mới từ Gmail (qua Google Sheet)"; mục Gmail (Nhập
  dữ liệu và Cài đặt) có hướng dẫn và dòng trạng thái. Sheet còn Code.gs bản 2 thì iPhone vẫn chạy như cũ, mục Gmail
  báo cần bản 3. Cài: `docs/DEPLOY.md` mục G. Code: `sheet_email.py`.
- Code.gs bản 3 cần quyền Gmail (toàn quyền: Google không có mức chỉ đọc cho `GmailApp`); cho phép bằng `batQuetEmail`
  **trước** khi Deploy → New version. App giải thích trang "Authorization is required" của Google.
- **Bot Telegram cho nhóm gia đình** (anh + vợ + bot): gõ `45k phở`, `1tr5 học phí ck` trong nhóm, bấm nút hạng mục
  và cách trả, bot ghi vào tab Hộp thư đến (Kênh `telegram`, Người nhập `Telegram · <tên>`) và trả "✓ Đã ghi …" kèm nút
  ↩️ Huỷ; `/huy` huỷ khoản mình vừa ghi. Báo cáo `/homnay`, `/tuan`, `/thang`, `/ngansach`, `/ongheo`, cảnh báo ngân sách
  80%/100% một lần mỗi tháng, báo cáo tuần tối Chủ nhật 20:00 và tháng vào ngày 1 lúc 8:00. Số liệu = bản sao của Mac
  đẩy gần nhất + các khoản ghi sau đó. Không AI: số tiền đọc theo quy tắc, còn lại là nút bấm. Bot chạy trong Apps
  Script của sheet (`Code.gs` bản 4, `batTelegram`, đọc tin mỗi phút, chậm tối đa ~1 phút). Cài: `docs/DEPLOY.md` mục H.
- Code.gs bản 4: hai cột mới **Kênh** và **Trạng thái** ở Hộp thư đến; dòng `huỷ` không còn trong `a=list` (app 1.4.0
  không bao giờ lấy) và được liệt kê trong `cancelled`; app đánh dấu "Không tính" khoản đã lấy rồi bị huỷ (mỗi khoản một
  lần, khôi phục trong app thì giữ). Nguồn mới **💬 Telegram** (nhãn, bộ lọc ở Giao dịch). Bản sao gửi thêm nhóm
  `Ngân sách` vào tab Tổng hợp. App vẫn chỉ cần Code.gs bản 2; Code.gs bản 4 cần thêm quyền "kết nối dịch vụ bên ngoài":
  chạy `batTelegram` → Allow **trước** khi Deploy → New version.
- **Bot Telegram nhanh hơn** (`Code.gs` bản 5, app vẫn cần bản 2): mỗi lần đẩy bản sao app gửi kèm mọi từ khoá
  (`rules`: từ khoá, hạng mục, loại, biểu tượng; bản 4 bỏ qua trường này). Bot so khớp đúng như app (bỏ dấu, nguyên từ, từ
  khoá dài nhất; test so JS với Python), nhớ cách trả lần trước của từng người, nên `45k phở bò` được **ghi ngay**
  trong lượt đọc đầu tiên: "✓ Đã ghi … — Lan" kèm **✏️ Đổi hạng mục** (sửa cột Hạng mục khi Mac chưa lấy) và ↩️ Huỷ;
  không có từ khoá thì một lần bấm hạng mục. Sau mỗi tin, script chờ tin kế tiếp bằng long polling tới khoảng giây 50
  của lượt chạy, trong 2 phút sau tin cuối: trả lời và nút bấm gần như ngay, nút được trả lời trước khi ghi sheet, bấm
  lại chỉ báo "Đã ghi rồi", câu hỏi quá 6 giờ báo rõ thay vì im lặng. Tối đa 40 phút/ngày (`TG_FAST_MINUTES`), quá thì
  về chế độ mỗi phút; `kiemTraTelegram` báo số phút đã dùng và số từ khoá. Tin đầu tiên sau lúc im vẫn chậm tới ~1 phút.
  Nâng cấp: dán Code.gs 5, Deploy → New version, đẩy bản sao từ Mac một lần (`docs/DEPLOY.md` H6).
- **Thống kê sử dụng** (Cài đặt, bật sẵn, tắt được): số lần mở app, số lần dùng từng việc trong 30 ngày và 10 lỗi gần nhất (số thẻ/tài khoản được che) được ghi vào tab "Tổng hợp" của Google Sheet, nhóm "Hoạt động" và "Lỗi", để người cài app biết app có được dùng và chỗ nào hay vướng. Nút "Xem dữ liệu sẽ gửi" hiện đúng các dòng sẽ gửi. Không cần sửa Code.gs. Code: `usage.py`.

## 1.4.0 — nhập từ iPhone (beta dùng thử, chưa qua cổng QA)

Gồm cả các tính năng của 1.3.0, bản chưa từng phát hành vì lỗi S1 (bản đóng gói chỉ chạy trên macOS 26). Release note
cho người dùng: `docs/RELEASE-NOTES-1.4.0.md`.

- **Ghi khoản chi trên iPhone, không cần mở Mac:** Phím tắt "Ghi chi tiêu" hỏi số tiền, nội dung và cách trả, rồi
  gửi tới Apps Script trong tài khoản Google của người dùng. Script ghi một dòng vào sheet "Hộp thư đến". App trên Mac
  tự lấy các dòng mới mỗi lần mở (tab Nhập liệu → Từ iPhone), tự phân loại, không nhập trùng, và gộp với khoản đã
  thêm từ sao kê nếu có. Dòng gõ thẳng vào sheet bằng app Google Sheets (dùng được khi mất sóng) cũng được lấy về.
- Trên iPhone gõ đúng số tiền (45000); câu hỏi kế tiếp hiện lại số đã định dạng ("45.000 ₫ — chi cho gì?") để thấy ngay khi thiếu số 0. Dưới 1.000 ₫ bị từ chối. Dòng gõ tay trong sheet vẫn nhận 45k, 1tr5, 1,5tr, 1.500.000.
- **Bản sao trên Google Sheet:** app Mac ghi mọi giao dịch vào tab "Giao dịch" và số tổng theo tháng (theo hạng mục,
  theo cách trả) vào tab "Tổng hợp", vài giây sau mỗi thay đổi. Mỗi Mac ghi đè phần của mình (cột Máy). Sheet chỉ để
  xem; app trên Mac vẫn là dữ liệu gốc.
- **Cách trả:** biểu tượng theo cách trả (💵 💳 🏦 👛), lọc theo cách trả, thẻ "Chi theo cách trả" ở Tổng quan; hai ô
  nguồn ở Tổng quan là hai nguồn chi nhiều nhất trong tháng.
- **Ảnh chụp:** đọc màn hình lịch sử giao dịch (MoMo, app ngân hàng); tự nhận ra nguồn tiền (ví, ngân hàng) và có ô
  "Trả bằng" ở màn hình duyệt; khoản đã có trong app được bỏ chọn sẵn.
- Trên iPhone chọn **hạng mục** như form nhập tay (✨ Tự động để app tự phân loại); chọn Lương hoặc Thu nhập khác thì ghi thành khoản thu.
- Mã kết nối nằm trong Keychain. Đổi mã bằng hàm `doiMa`; mã cũ ngừng hoạt động ngay.
- **Cảnh báo ngân sách:** hạng mục chi tới 80% ngân sách tháng hiện cảnh báo ở đầu trang Tổng quan (bấm vào mở danh
  sách giao dịch của hạng mục) và nhãn "Đã dùng …%" trong "Chi theo hạng mục". Mac hiện thông báo hệ thống một lần
  khi chạm 80% và một lần khi vượt 100%, mỗi hạng mục mỗi tháng; chỉ cho tháng hiện tại. Code: `alerts.py`.
- **🐷 Ống heo (yêu cầu của người dùng):** cuối mỗi tháng (từ ngày cuối tháng, hoặc lần mở app đầu tiên sau đó) app
  ghi phần còn lại (thu nhập − chi) của tháng vào ống heo và báo trên chuông. Mục **Ống heo** trong menu có tổng, 3 và
  6 tháng gần nhất, và ước tính 12 tháng; bấm vào xem từng tháng. Số đã ghi là ảnh chụp: khoản thêm muộn hiện "Số liệu
  tháng này đã đổi … Cập nhật". Tháng chưa có khoản thu nào thì chưa ghi. Tab "Tổng hợp" trên Google Sheet có dòng
  "Bỏ ống heo". Code: `piggy.py`.
- **🔔 Chuông thông báo:** cảnh báo ngân sách, ống heo, khoản mới từ iPhone, đơn mới từ Gmail, phiên bản mới, lỗi ghi lên Google Sheet; số chưa đọc trên chuông, bấm để mở đúng chỗ. **📜 Nhật ký thay đổi** liệt kê mọi phiên bản.
- **Giao diện Sáng / Tối / Theo máy** (Cài đặt → Giao diện), không phụ thuộc chế độ của macOS.
- **Đồng bộ:** nút ↻ Đồng bộ ở trang đầu; tự lấy khoản mới lúc mở app, mỗi 5 phút và khi quay lại cửa sổ app.
- **Ảnh lịch sử app ngân hàng** (dòng ngày đứng riêng, số tiền không có ký hiệu đ): đọc được; tiền vào chọn sẵn là Thu, rút ATM và tiền lãi không chọn sẵn. Màn hình duyệt có "Chọn tất cả", dòng đếm, nút "Lưu n dòng", dòng không chọn mờ đi, bấm ảnh để xem to.
- **Từ khoá phân loại mới** (phở bò, bún bò, bánh mì, cơm tấm, lẩu, KFC, Phúc Long, taxi, đổ xăng…; khoản thu từ công ty vào Lương) và máy đã cài tự nhận từ khoá mới ở lần mở sau, không ghi đè lựa chọn của người dùng.
- **Sửa lỗi tìm ra khi audit độc lập phần đọc ảnh** (xác nhận không dùng AI, không bịa dữ liệu): số điện thoại không còn bị hiểu là số tiền; báo khi có giao dịch bị bỏ qua; ngày đoán được tô vàng, bỏ ngày trong tương lai, nhận dd/mm/yy; không chọn sẵn dòng "Khách đưa"; tiền vào ghi là Thu và đổi được Chi/Thu; tên ngân hàng trên tiêu đề thắng chữ "MoMo" trong nội dung; ảnh gốc hiện cạnh kết quả.
- **Sửa lỗi tìm ra khi thử trên iPhone thật:** mô tả, cách trả và người nhập bị trống (URL Encode); tiền mặt hiện biểu
  tượng thẻ; ảnh lịch sử MoMo bị đọc thành số dư; quy ước "tính theo nghìn" gây nhầm (7000 thành 7.000 ₫); tỷ lệ thu
  nhập đã chi 0,5% hiện thành 0%; dán nhầm địa chỉ trang soạn code hoặc chọn "Anyone with Google account" nay có thông
  báo nói rõ cách sửa.
- Code: `phone/Code.gs` (Apps Script), `phone/make_shortcut.py` (tạo và ký file Phím tắt), `phone_inbox.py`.
  Hướng dẫn cài và test: `phone/README.md`.

## 1.3.0 — đối chiếu sao kê

- **Tab Đối chiếu (góp ý của người dùng):** nhập sao kê thẻ Visa hoặc tài khoản ngân hàng (CSV, Excel, PDF, kể cả
  PDF có mật khẩu) rồi đối chiếu với khoản ghi tay, Gmail và ảnh chụp. Kết quả chia thành:
  - Khớp;
  - Chưa ghi trong app (bấm "Thêm vào app");
  - Gần khớp (ghép và sửa số tiền theo sao kê);
  - Ghi là trả bằng thẻ này nhưng không có trên sao kê;
  - Bỏ qua (thanh toán thẻ được bỏ qua tự động).
  Lựa chọn của người dùng được giữ qua các lần đối chiếu.
- **Trường "Trả bằng"** trên giao dịch; lần nhập sau tự điền sẵn thẻ đã dùng lần trước.
- **Không tính trùng:** đơn Gmail về sau được gộp vào giao dịch đã thêm từ sao kê.
- **Ô Shopee / TikTok / Số giao dịch bấm được:** mở danh sách giao dịch đã lọc sẵn (góp ý của người dùng).
- **Sửa lỗi:**
  - Đọc PDF theo vị trí dòng: PDFKit tách bảng thành các khối cột khi mô tả ngắn (test UX phát hiện).
  - Dấu CR trên sao kê thẻ không còn bị hiểu là dấu trừ.
  - Màu chữ của nút dạng link (lỗi S4 của bản 1.2.0).
- Thêm từ khoá ăn uống và quần áo; dữ liệu mẫu có thêm khoản quẹt Visa và sao kê Visa tháng 10.

## 1.2.0 — bản đầu tiên qua cổng QA

- **Quy trình:** có test tự động (unit, integration, OCR, E2E UX trên WebKit, smoke test bản đóng
  gói), bộ test case UX, tài liệu giới hạn, và script release có cổng QA.
- **Sửa lỗi (bắt được nhờ dữ liệu mẫu và test):**
  - Email "đang giao" đến cùng ngày với email đặt hàng có thể tạo giao dịch mang tiêu đề email thay
    vì tên sản phẩm. Giờ email được sắp theo đầy đủ ngày giờ.
  - Tên sản phẩm có chữ như "tổng hợp" bị lọc nhầm là dòng tổng tiền.
  - Ở màn hình hẹp (cỡ điện thoại), tab Cài đặt bị tràn ngang vì đường dẫn thư mục dữ liệu quá dài.
  - Khi mất mạng, đồng bộ Gmail báo lỗi kỹ thuật; giờ là thông báo tiếng Việt dễ hiểu.
- **Biên lai chuyển khoản ngân hàng:** đã kiểm thử OCR với mẫu Vietcombank, Techcombank, MB.
- **Email MoMo:** bộ lọc mặc định giờ gồm `momo`; đọc biên lai MoMo (số tiền, dịch vụ hoặc lời nhắn, mã giao
  dịch); khoản "nhận tiền" được ghi là khoản thu. Email ưu đãi/khuyến mãi bị bỏ qua để không sinh giao dịch giả.
- **Sau khi đồng bộ**, nếu không nhập được giao dịch nào, app giải thích lý do và gợi ý dùng ảnh chụp "Đơn mua".
- Phát hiện khi thử với Gmail thật: 180 ngày không có email đơn hàng Shopee nào (đã ghi trong LIMITATIONS).

## 1.1 — chưa qua QA, không phát hành

- Ứng dụng Mac độc lập (pywebview + PyInstaller), file `.dmg`, màn hình hướng dẫn kết nối Gmail,
  nhiều tài khoản Gmail, ngân sách, biểu tượng cho hạng mục.

## 1.0

- Bản web chạy local đầu tiên.
