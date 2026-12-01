# 📜 VietCoin – Vintage Dream 2026

**Đồ án Tiến giải thuật và Công nghệ Blockchain**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![Status](https://img.shields.io/badge/status-educational_demo-8b5a2b)

Ứng dụng web mô phỏng một blockchain thu nhỏ mang tên **VietCoin**, xây dựng bằng Python (Flask) với giao diện một trang. Dự án cài đặt từ đầu các thành phần cốt lõi của blockchain – băm SHA-256, liên kết khối, Proof-of-Work, kiểm tra toàn vẹn – và đặt chúng trong một ứng dụng có ví, giao dịch, staking và chợ NFT để người dùng có thể thao tác và quan sát trực tiếp.

> ⚠️ **Đây là sản phẩm học tập.** Hệ thống chạy trên một node duy nhất, dữ liệu nằm trong RAM và không có xác thực/chữ ký số. Không dùng để lưu trữ giá trị thật. Xem mục [Vấn đề đã biết](#-vấn-đề-đã-biết).

---

## Mục lục

- [Tính năng](#-tính-năng)
- [Nguyên lý hoạt động](#-nguyên-lý-hoạt-động)
- [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
- [Cài đặt và chạy](#-cài-đặt-và-chạy)
- [Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng)
- [API](#-api)
- [Thông số mặc định](#-thông-số-mặc-định)
- [Vấn đề đã biết](#-vấn-đề-đã-biết)
- [Hướng phát triển](#-hướng-phát-triển)
- [Tác giả](#-tác-giả)

---

## ✨ Tính năng

| Nhóm | Mô tả |
|---|---|
| **Blockchain lõi** | Khối genesis, liên kết khối bằng `previous_hash`, đào khối bằng Proof-of-Work, kiểm tra toàn vẹn toàn chuỗi. |
| **Ví & giao dịch** | 15 ví mẫu với tên Việt Nam, tạo ví mới, gửi VietCoin, hàng đợi giao dịch chờ (pending), lịch sử giao dịch theo ví. Mỗi ví có địa chỉ dạng `VCO_…` và mã QR. |
| **Mining & phần thưởng** | Đào khối chứa các giao dịch đang chờ; người đào nhận **+25 VietCoin**. Hiển thị `nonce`, thời gian đào. |
| **Staking** | Khóa (stake) và mở khóa (unstake) một phần số dư; số đã stake bị trừ khỏi số dư khả dụng. |
| **NFT Marketplace** | 6 vật phẩm "vintage" (cuộn giấy cổ, đèn lồng, bình sứ…), mua bằng VietCoin, xem bộ sưu tập của từng ví. |
| **Thống kê** | Số khối, số giao dịch, biểu đồ tổng giá trị giao dịch tích lũy theo khối (Chart.js), bảng Top 3 giàu nhất. |
| **Block Explorer** | Xem từng khối (hash, previous hash, nonce, danh sách giao dịch), sao chép hash, **xuất chuỗi ra JSON**. |
| **Giao diện** | Chủ đề giấy cổ/vintage, chế độ Dark, tự làm mới mỗi 4 giây. |

---

## 🧠 Nguyên lý hoạt động

### Luồng một giao dịch

```mermaid
flowchart LR
    A["Người dùng gửi giao dịch"] --> B{"Số dư khả dụng đủ?"}
    B -- "Không" --> X["Báo lỗi (HTTP 400)"]
    B -- "Có" --> C[("Pending<br/>(hàng đợi chờ đào)")]
    C --> D["Mine: tăng nonce đến khi<br/>hash bắt đầu bằng 00"]
    D --> E["Thêm khối vào chuỗi<br/>và xóa hàng đợi"]
    E --> F["Số dư cập nhật<br/>(quét lại toàn bộ chuỗi)"]
```

### Cấu trúc một khối (`Block`)

| Trường | Ý nghĩa |
|---|---|
| `index` | Vị trí khối trong chuỗi (genesis = 0). |
| `previous_hash` | Hash của khối liền trước (genesis dùng `"0"`). |
| `timestamp` | Thời điểm tạo khối (Unix time). |
| `data` | Danh sách giao dịch `{sender, receiver, amount, timestamp}`, hoặc chuỗi `"Không có giao dịch nào"`. |
| `nonce` | Số được tăng dần trong quá trình đào. |
| `hash` | SHA-256 của `{index, previous_hash, timestamp, data, nonce}`. |

### Các giải thuật được cài đặt

1. **Băm SHA-256** – `Block.calculate_hash()` tuần tự hóa các trường của khối thành JSON (`sort_keys=True`, `ensure_ascii=False` để giữ tiếng Việt có dấu) rồi băm bằng `hashlib.sha256`. Chỉ cần đổi một ký tự trong khối, hash thay đổi hoàn toàn.
2. **Proof-of-Work** – `Blockchain.mine_block()` tăng `nonce` và băm lại cho đến khi hash bắt đầu bằng `"0" * difficulty`. Với `difficulty = 2` (hai ký tự hex `0`), kỳ vọng khoảng 16² = 256 lần thử mỗi khối; độ khó tăng theo cấp số nhân 16 cho mỗi ký tự `0` thêm vào.
3. **Liên kết khối** – mỗi khối lưu hash của khối trước nên sửa một khối cũ sẽ làm vỡ liên kết của mọi khối sau nó.
4. **Kiểm tra toàn vẹn** – `Blockchain.is_valid()` duyệt từ khối 1 trở đi (độ phức tạp O(n)), kiểm tra `previous_hash` khớp với hash khối trước và `hash` khớp với hash tính lại.
5. **Tính số dư (mô hình tài khoản)** – `get_balance()` quét toàn bộ chuỗi:

   `số dư khả dụng = Σ nhận − Σ gửi (đã vào khối) − Σ gửi (đang chờ) − số đã stake`

   Giao dịch chờ chỉ làm giảm số dư người gửi; người nhận chỉ thấy tiền sau khi khối được đào.
6. **Địa chỉ ví** – `"VCO_" + SHA-256(tên)[:16]`.
7. **Khởi tạo** – mỗi trong 15 ví nhận ngẫu nhiên 180–850 VietCoin từ tài khoản `🌟 GENESIS`, mỗi lần cấp được đào thành một khối riêng, nên chuỗi bắt đầu với **16 khối** (genesis + 15).

---

## 🧰 Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Backend | Python, [Flask](https://flask.palletsprojects.com/) 3.1.3, thư viện chuẩn `hashlib`, `json`, `time`, `random` |
| Giao diện | HTML + JavaScript thuần, nhúng trong `app.py` và phục vụ qua `render_template_string` |
| CSS | [Tailwind CSS](https://tailwindcss.com/) (CDN), [Font Awesome](https://fontawesome.com/) 6.5.0, Google Fonts (Playfair Display, Space Grotesk) |
| Thư viện JS | [Chart.js](https://www.chartjs.org/) 4.4.1 (biểu đồ), [qrcodejs](https://github.com/davidshimjs/qrcodejs) 1.0.0 (mã QR) |

> Môi trường phát triển: Python 3.14.3 trên Windows. Giao diện tải các thư viện từ CDN nên **cần kết nối Internet** để hiển thị đầy đủ.

---

## 📁 Cấu trúc thư mục

```text
Do an tien giai thuat va CN Blockchain/
├── app.py              # Toàn bộ ứng dụng: lớp Block, Blockchain, các route Flask và giao diện HTML/JS
├── index.html          # Bản giao diện thử nghiệm đời đầu (Bootstrap) – không dùng nữa, xem "Vấn đề đã biết"
├── .vscode/
│   └── launch.json     # Cấu hình VS Code mở index.html bằng Microsoft Edge
└── venv/               # Môi trường ảo Python tạo trên Windows – không phải mã nguồn
```

`app.py` chứa ba phần chính:

- **`Block`** – một khối và hàm tính hash.
- **`Blockchain`** – chuỗi khối, hàng đợi giao dịch, ví, staking, NFT, mining, kiểm tra toàn vẹn.
- **Routes Flask** – các endpoint JSON (xem [API](#-api)) và trang chủ `/`.

---

## 🚀 Cài đặt và chạy

**Yêu cầu:** Python 3.9 trở lên (Flask 3.1 yêu cầu tối thiểu 3.9) và `pip`.

> Thư mục `venv/` đi kèm được tạo trên Windows với đường dẫn tuyệt đối của máy gốc, nên **không dùng lại được trên máy khác**. Hãy xóa và tạo môi trường mới như bên dưới.

**1. Vào thư mục dự án** (tên thư mục có dấu cách nên cần đặt trong ngoặc kép):

```bash
cd "Do an tien giai thuat va CN Blockchain"
```

**2. Tạo và kích hoạt môi trường ảo**

Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Windows (CMD):

```bat
python -m venv venv
venv\Scripts\activate.bat
```

macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Cài thư viện**

```bash
pip install flask
```

**4. Chạy ứng dụng**

```bash
python app.py
```

**5. Mở trình duyệt** tại <http://localhost:5000>

> Mỗi lần khởi động, blockchain được tạo lại từ đầu với số dư ban đầu ngẫu nhiên (xem [Vấn đề đã biết](#-vấn-đề-đã-biết)).

---

## 📖 Hướng dẫn sử dụng

1. **Chọn ví** – bấm vào một thẻ trong *TẤT CẢ TÀI KHOẢN* hoặc dùng ô chọn *VÍ ĐANG QUẢN LÝ*. Nút **+ Tạo ví mới** thêm một ví với số dư 0.
2. **Gửi tiền** – nhập tên người nhận và số lượng rồi bấm **GỬI**. Giao dịch xuất hiện ở khung *ĐANG CHỜ*, chưa được ghi vào chuỗi.
3. **Đào khối** – bấm **⛏️ MINE & +25 REWARD**. Các giao dịch chờ được gói vào một khối mới, ví đang chọn nhận 25 VietCoin. *(Cần ít nhất một giao dịch đang chờ – xem [Vấn đề đã biết](#-vấn-đề-đã-biết).)*
4. **Staking** – nhập số lượng rồi bấm **STAKE** hoặc **UNSTAKE**.
5. **Mua NFT** – bấm vào một thẻ trong *NFT MARKETPLACE*. Việc mua tạo giao dịch chờ gửi tới `NFT_MARKET`; vật phẩm hiện ở *NFT CỦA BẠN*.
6. **Khám phá chuỗi** – kéo xuống *KHÁM PHÁ CHUỖI KHỐI* để xem từng khối, **COPY HASH**, **Export JSON** hoặc **Kiểm tra toàn vẹn**.
7. **Chế độ tối** – nút **Dark** ở góc trên phải.

---

## 🔌 API

Tất cả endpoint trả về JSON (trừ `/` trả về HTML). Dữ liệu gửi lên dùng `Content-Type: application/json`.

| Method | Đường dẫn | Tham số | Kết quả |
|---|---|---|---|
| GET | `/` | – | Trang giao diện |
| GET | `/chain` | – | `{chain: [...], pending_transactions: [...]}` |
| GET | `/all_balances` | – | `{balances: [{name, balance}]}` |
| GET | `/balance` | `address` (tên ví) | `{balance}` |
| GET | `/history` | `address` | Danh sách giao dịch của ví, mới nhất trước |
| GET | `/wallet_address` | `name` | `{address}` dạng `VCO_…` |
| GET | `/staked` | `address` | `{staked}` |
| GET | `/my_nfts` | `address` | `{nfts: [...]}` |
| GET | `/validate` | – | `{valid: true/false}` |
| POST | `/add_wallet` | `{name}` | `{status: "ok"}` hoặc `{status: "exists"}` |
| POST | `/add_transaction` | `{sender, receiver, amount}` | `{status: "ok"}` hoặc `{error}` (HTTP 400) |
| POST | `/mine` | `{miner}` (tùy chọn) | `{block: {index, hash}, mining_time}` |
| POST | `/stake` | `{address, amount}` | `{status: "ok"}` hoặc `{error}` (HTTP 400) |
| POST | `/unstake` | `{address, amount}` | `{status: "ok"}` hoặc `{error}` (HTTP 400) |
| POST | `/buy_nft` | `{address, nft_id}` (0–5) | `{nft}` hoặc `{error}` (HTTP 400) |

**Ví dụ** – gửi 10 VietCoin từ Lan sang Minh rồi đào khối:

```bash
curl -X POST http://localhost:5000/add_transaction \
  -H "Content-Type: application/json" \
  -d '{"sender": "Lan", "receiver": "Minh", "amount": 10}'

curl -X POST http://localhost:5000/mine \
  -H "Content-Type: application/json" \
  -d '{"miner": "Lan"}'
```

---

## 🔧 Thông số mặc định

| Thông số | Giá trị | Vị trí |
|---|---|---|
| Độ khó Proof-of-Work | 2 (hash bắt đầu bằng `00`) | `Blockchain.difficulty` |
| Phần thưởng đào khối | 25 VietCoin | `Blockchain.mine_block` |
| Số dư khởi tạo mỗi ví | Ngẫu nhiên 180 – 850 | `Blockchain.distribute_initial_coins` |
| Cổng chạy | 5000 | cuối `app.py` |

**Ví mẫu (15):** Lan, Minh, Huy, Anh, Thảo, Quang, Mai, Long, Hương, Tuấn, Linh, Phúc, Khánh, Vy, Bình.

**Tài khoản hệ thống:** `🌟 GENESIS` (cấp vốn ban đầu), `⛏️ BLOCK REWARD` (thưởng đào), `NFT_MARKET` (nhận tiền mua NFT).

**Danh mục NFT:**

| ID | Vật phẩm | Giá (VietCoin) |
|---|---|---|
| 0 | 📜 Ancient Scroll | 65 |
| 1 | 🏮 Old Lantern | 95 |
| 2 | 🏺 Porcelain Vase | 140 |
| 3 | 🪭 Vintage Fan | 45 |
| 4 | 🖌️ Ink Painting | 110 |
| 5 | 🪑 Wooden Chest | 75 |

---

## 🐞 Vấn đề đã biết

Các điểm dưới đây được ghi nhận khi đọc mã nguồn và chạy thử backend. Mục 1, 2, 4 và 10 đã được tái hiện trực tiếp. Chúng cho thấy khoảng cách giữa "chạy được" và "đạt chuẩn sản xuất".

| # | Vấn đề | Ảnh hưởng | Hướng xử lý |
|---|---|---|---|
| 1 | `POST /mine` có `miner` nhưng **không có giao dịch chờ** trả về HTTP 500: `mine_block` gọi `.append` trên chuỗi `"Không có giao dịch nào"`. | Nút *MINE & +25 REWARD* không hoạt động khi hàng đợi rỗng. | Khởi tạo `data = []` rồi thêm giao dịch thưởng. |
| 2 | `add_transaction` **không kiểm tra `amount > 0`**. | Số tiền âm đảo chiều chuyển khoản (đã thử: người gửi tăng từ 404 lên 504). | Từ chối `amount <= 0`. |
| 3 | **Không có xác thực hay chữ ký số**; "địa chỉ ví" chỉ là hash của tên và số dư tra theo tên. | Bất kỳ ai gọi API đều có thể gửi tiền từ ví bất kỳ. | Dùng cặp khóa (ECDSA/Ed25519), ký và xác minh giao dịch. |
| 4 | `buy_nft` với `nft_id` ngoài 0–5 trả về HTTP 500 (`IndexError`). | Lỗi không được xử lý. | Kiểm tra phạm vi và trả về 400. |
| 5 | Staking và quyền sở hữu NFT lưu trong dict ngoài chuỗi; staking không sinh lãi. | Không thể kiểm chứng trên blockchain. | Ghi thành giao dịch/khối. |
| 6 | Toàn bộ dữ liệu nằm trong RAM. | Khởi động lại là mất sạch; số dư ban đầu được tạo ngẫu nhiên lại. | Lưu vào SQLite/file JSON. |
| 7 | Ô **TỔNG LƯU HÀNH** luôn hiển thị `0` (biến `totalCoins` trong `renderStatsAndChart` không được tính). | Số liệu thống kê sai. | Tính tổng các giao dịch từ `🌟 GENESIS` và `⛏️ BLOCK REWARD`. |
| 8 | Tên ví được chèn vào `innerHTML` và thuộc tính `onclick` mà không escape. | Nguy cơ XSS khi tạo ví có ký tự đặc biệt. | Escape HTML hoặc dùng `textContent`. |
| 9 | `app.run(host='0.0.0.0', debug=True)`. | Trình gỡ lỗi Werkzeug mở ra toàn bộ mạng LAN, có thể bị khai thác để chạy mã từ xa. | Dùng `host='127.0.0.1'` và `debug=False` khi chạy ngoài máy cá nhân. |
| 10 | `is_valid()` không kiểm tra điều kiện Proof-of-Work và khối genesis. | Sửa một khối rồi tính lại hash từ khối đó trở đi (không cần đào lại) vẫn qua kiểm tra. | Kiểm tra thêm `hash` đạt độ khó (`"0" * difficulty`). |
| 11 | `index.html` là prototype đời đầu: gửi `{data}` và đọc `.message` trong khi backend hiện tại trả `block`/`mining_time`; ngoài ra gọi chéo nguồn tới `127.0.0.1:5000` mà backend không bật CORS. | Mở trực tiếp file này sẽ không hoạt động. | Dùng giao diện tại `http://localhost:5000`, hoặc xóa file. |
| 12 | Giao diện phụ thuộc CDN. | Không có Internet thì mất định dạng và biểu đồ. | Tải thư viện về cục bộ. |

---

## 🧭 Hướng phát triển

- Ký và xác minh giao dịch bằng mật mã khóa công khai; địa chỉ ví sinh từ khóa công khai.
- Cây Merkle cho danh sách giao dịch trong mỗi khối.
- Mạng nhiều node (P2P) và đồng thuận theo quy tắc chuỗi dài nhất.
- Điều chỉnh độ khó động theo thời gian đào mục tiêu.
- Lưu trữ bền vững (SQLite) và đưa staking/NFT thành giao dịch trên chuỗi.
- Tách `app.py` thành các module (`blockchain.py`, routes, templates/static) và bổ sung kiểm thử tự động (pytest).
- Đóng gói bằng Docker.

---

## 👤 Tác giả

**Nguyễn Quang Vinh** – Sinh viên Công nghệ thông tin, Trường Đại học Kinh doanh và Công nghệ Hà Nội (HUBT)

GitHub: [github.com/NguyenVinh68](https://github.com/NguyenVinh68)

*Dự án phục vụ mục đích học tập.*
