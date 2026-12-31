<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1231.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612314-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612314-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612314-NasDHSolutions.json)</sup></sup></sub>
- ✨: Laboratory (xét nghiệm): phát hành cùng `DH.ChuKySo.dll` 24.26.1231.0 - khung chữ ký Viettel MySign trên phiếu hiện theo cấu hình của đơn vị: ảnh chữ ký nhân viên (bên trái, bên phải hoặc phía trên), người ký, chức danh, ngày ký, viền, dấu tích.
- 🐛: Ký PDF 1 người bằng Viettel MySign không kèm metadata nay ghi đúng mã nhân viên của người ký.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/316
- 📗: Không thêm bảng, cột.
- 📕: Cần `DH.ChuKySo.dll` 24.26.1231.0 và dịch vụ ký số Go 1.26.1231.2 trở lên. Cấu hình tại HospitalAdmin, chưa cấu hình thì khung ký giữ như cũ. Hướng dẫn: [Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md))
  - ![Ô chữ ký mẫu theo 4 lựa chọn](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-o-chu-ky-mau.png)
  - ![Chữ ký trên PDF - máy chủ Viettel giả lập](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukysogo-khungkyviettel-pdf-da-ky.png)

## [v.3.26.1231.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612313-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612313-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612313-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ `Laboratory.exe` tiêu thụ bộ DLL Chặng 4 (`OTH.Entity`, `OTH.Adapter`, `OTH.XForms`, `XtraRPT`, `DH.XML4750`, `DH.ReportCLS`, `Utilities.Executable`) hỗ trợ xem & in bắt buộc phiếu PDF kết quả xét nghiệm đã ký số từ đối tác (LabConn) trên Web Go (`xem-xn.html`) qua SSO vé 1 lần 30s (tại `FrmXetNghiem` nút `BADT - Ký số EMR` / `Xem`, `FrmKhangSinhDo`, `FrmKetQuaTruyenMau`, `FrmSinhThiet`, `FrmTeBaoTuCung`; khóa "Hủy ký" với `LIS_PARTNER`; Fail-Closed khi `bosung_pending` hoặc lỗi kết nối; gỡ mục nhật ký push nhầm `TOLAPTRINH#314` ở `v.3.26.1231.2`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/307
- 📗: Zero-DDL 100% (tương thích PostgreSQL 9.4+). Cần cấu hình tham số `current.system` `emr.web.url` trỏ tới dịch vụ `dh-emr-web-go` (`>= a355765`) và `dh-chukyso-go` (`>= 857dfe8`). Không sửa API đối tác LabConn.
- 📕: Đã kiểm chứng E2E trực tiếp trên `Laboratory.exe` → `FrmXetNghiem` bấm `BADT - Ký số EMR` tự bật `FrmEmrWebViewer` (WebView2, SSO 30s) hiển thị PDF ký số LabConn (0% PII):
![HIS FrmXetNghiem trước khi bấm nút BADT - Ký số EMR](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-307/debug-image-laboratory-frmxetnghiem-truoc-bam-in.png)
![HIS FrmXetNghiem sau khi bấm nút tự bật WebView2 xem-xn.html](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-307/debug-image-laboratory-frmxetnghiem-sau-bam-in-webgo.png)

## Laboratory.v.3.26.1231.0

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (Item #391 · PA 1 · PR #915)

- **Vị trí trên phần mềm (UI HIS):**
  - **Thiết kế & in mọi mẫu EMR có chữ ký bệnh nhân (`<<BNSIGN>>`):** **Tình hình phẫu thuật** → **Giấy cam kết PTTT TT32** (`treat_giay_camket_pt`) và toàn bộ các mẫu có `<<BNSIGN>>` / `<<PATIENTSIGN>>` / `<<VTSIGN>>` / `<<BNNAME>>` / `<<BNTIME>>` trên các phân hệ dùng chung `XtraRPT.dll`, `DH.SignEvolis.dll`, `DH.XML4750.dll`.
- **Mục đích nghiệp vụ:**
  1. **Chuẩn hóa 3 parameter chữ ký bệnh nhân ẩn đồng nhất với `Printer` (Zero-DDL, mọi mẫu có `<<BNSIGN>>`):**
     - `pTenNguoiKyBenhNhan` — Tên người ký (bệnh nhân / thân nhân)
     - `pNgayKyBenhNhan` — Ngày ký của bệnh nhân (`Ngày dd tháng MM năm yyyy`, để trống `""` khi chưa ký trên phiếu EMR — không chèn dấu chấm)
     - `pNgayGioKyBenhNhan` — Ngày giờ ký của bệnh nhân (`dd/MM/yyyy HH:mm:ss`, để trống `""` khi chưa ký)
     - Tự động xuất hiện trong **Field List → Parameters** ngay lần mở Report Designer đầu tiên (kể cả mẫu cũ lưu trong DB chưa khai báo), không ghi đè parameter đã tồn tại, không làm rác báo cáo thống kê thuần túy.
     - **Bảo toàn 100% `[Parameters.loaiqh]`** (lấy từ `current.psdangky.loaiqh`, không bị ghi đè bởi `tennguoiky`).
  2. **Bổ sung marker `<<BNTIME>>` / `<<BNTIME:report>>` / `<<BNTIME:<key>>>`:** Tự lấy font/cỡ chữ/căn lề/màu giống `<<BNNAME>>`, giữ nguyên tiền tố/hậu tố xung quanh (VD: `Ký lúc: <<BNTIME>>`), tự xóa thành `""` khi chưa ký để không lọt chữ marker ra bản in/PDF.
  3. **Khai báo sẵn 3 parameter trên mẫu mặc định Giấy cam kết PTTT TT32** (`xtraGiay_CamKet_PhauThuat`) và **gửi trường JSON tùy chọn `"tennguoiky"`** cho luồng **Ký sau qua QR** (`DH.SignEvolis` → `POST /api/his/phien` & `POST /api/his/phien/{id}/kysau`, tương thích ngược 100% server `dh-benhnhan-ky-go` cũ).
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không chạy script SQL).
- **Lưu ý triển khai:** Nếu đơn vị muốn bật lưu `tennguoiky` cho luồng **Ký sau qua QR** trên web/tablet, cần triển khai đồng bộ bản nâng cấp dịch vụ `dh-benhnhan-ky-go` trên server khách hàng.
- **Bảng phiên bản tương thích (DAG 8 repo — Item #391 · PR #915):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 (DLL) | `DH.SignEvolis.dll` | `1.26.1224.0` | `1.26.1231.0` |
  | 1 (DLL) | `XtraRPT.dll` | `3.26.1230.3` | `3.26.1231.0` |
  | 1 (DLL) | `DH.XML4750.dll` | `1.26.1230.0` | `1.26.1231.0` |
  | 2 (EXE) | `Prescription.exe` (`Prescription`) | `3.26.1230.10` | `3.26.1231.0` |
  | 2 (EXE) | `Treatment.exe` (`Treatment`) | `4.26.1230.7` | `4.26.1231.0` |
  | 2 (EXE) | `Diagnose.exe` (`Diagnose`) | `3.26.1230.5` | `3.26.1231.0` |
  | 2 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1231.1` | `3.26.1231.2` |
  | 2 (EXE) | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` | `3.26.1231.0` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- 📦: `[Laboratory v.3.26.1231.0 | Item #391 | PR #915]` Phát hành đồng bộ EXE tiêu thụ `XtraRPT.dll v.3.26.1231.0`, `DH.SignEvolis.dll v.1.26.1231.0` và `DH.XML4750.dll v.1.26.1231.0` (không sửa mã nguồn C# của EXE).
- 🐛: Qua independent read-only review đã vá triệt để 3 P1: (1) không ghi `pTenNguoiKyBenhNhan` / `pNgayKyBenhNhan` / `pNgayGioKyBenhNhan` vào static `Xtra.htPara` (tránh rò rỉ chéo giữa 2 BN & xung đột kiểu `DateTime`), (2) chọn slot đã ký cho parameter cấp báo cáo trong multi-slot `<<BNSIGN>>`, (3) bảo vệ Phiếu 01/KBCB (`preserveExistingDates`) không ghi đè `"Ngày ..... tháng ..... năm ......"` hoặc timestamp của `Printer`; đồng thời ưu tiên `soleKey` trước `sqlAny` và tách `hasModifiedPdf` khỏi `hasEmbedded`.
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/915
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · tương thích ngược `tennguoiky`, `ptennguoiky`, `<<BNNAME...>>` và `Printer` (Phiếu 01/KBCB).
- 📕: Build Release 0 lỗi + Unit tests `95/95 PASS` + E2E thực địa `dh-his-bridge v3.31.8` (`0% PII`, `6/6` ảnh S3 `HTTP 200`):

![Ca 1 — Report Designer Giấy cam kết PTTT TT32 tự hiện sẵn 3 parameter mới](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612301959-743_capture_e2e-item391-tt32_1798660746917.png)

![Ca 4 — Chưa ký: không lọt chữ <<BNTIME>> hay <<BNNAME>>, giữ nguyên tiền tố Ký lúc:](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302001-746_capture_e2e-item391-tt32_1798660859452.png)

![FormSign — Ký lần đầu với chuỗi quan hệ tùy chỉnh Người thân test (Con)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-747_capture_e2e-item391-tt32_1798660923939.png)

![Ca 2 — Ký lần đầu: nét ký + <<BNNAME>> + Ký lúc: <<BNTIME>> + 3 parameter + loaiqh giữ nguyên](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-748_capture_e2e-item391-tt32_1798660947306.png)

![Đối chiếu side-by-side Ca 4 (Chưa ký) vs Ca 2 (Ký lần đầu)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302012-752_item391_compare_ca4_vs_ca2.png)

![Ca 3 — Hồi quy HospitalPrinter.exe Phiếu 01/KBCB (0% PII, giữ nguyên layout)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302013-753_item391_ca3_phieu01_regression_redacted.png)

---

## [v.3.26.1231.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612312-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612312-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612312-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Vị trí trên phần mềm (UI HIS):**
  - **Khám bệnh (`Prescription.exe`):** `FrmKhamBenh` → Tab **Đăng ký** → radio **BANT** / **Tất cả** (danh sách chờ khám & khám 2 phòng) và tab **Bệnh án ngày (Hồ sơ EMR)**.
  - **Ngoại trú PHCN (`Prescription.exe`):** `FrmBANTPHCN` (nhận viện) & `FrmTKBANTPHCN` (tổng kết): nút **`In không ký ▼`** (`btnInTK`, `btnTomTatBA`), nút **`Bệnh án mẫu`**.
  - **Quản trị (`HospitalAdmin.exe`):** `XFrmOptionAdmin` → Tab **Khám bệnh** → nhóm **Bệnh án mẫu (PA 2)**.
  - **Phiếu nghỉ ốm (`CT07` — `HosReg.Code.dll`):** `FrmNghiOm` → nút **`In & ký số DH EMR ▼`** (`btnArr.btnInan`) và màn hình cấu hình **`XFrmPrintSignConfig`** (dùng chung toàn hệ thống qua `OTH.XForms.dll`).
- **Tầng UI — Trước vs Sau:**
  - **Danh sách BANT:** *Trước:* trùng 2 dòng BN khi chuyển phòng hoặc có nhiều bản ghi xử trí (`1×2` fan-out). *Sau:* hiển thị đúng 1 dòng/lượt khám, giữ nguyên cờ `chuyen` (`1/0`) cho ca khám 2 phòng.
  - **Popup menu In & Ký số (42 form / 46+ nút):** *Trước:* bấm `In & ký số DH EMR` để lại popup menu treo đè lên hộp thoại xem trước. *Sau:* popup menu đóng hoàn toàn trước khi mở hộp thoại in/ký số.
  - **Tóm tắt & Tổng kết BANT PHCN (`FrmTKBANTPHCN`):** *Trước:* `inTongKetBANT` hardcode `pSoHoa = false` (bấm ký số vẫn mở in thường) và nút `Tóm tắt` chưa có menu hợp nhất DH-EMR. *Sau:* cả 2 tờ hành chính/tổng kết PHCN đều đi đúng luồng ký số DH-EMR; nút `Tóm tắt` (`btnTomTatBA`) có menu hợp nhất (`In & ký số DH EMR`, `In không ký`, `Xem lại các file đã ký số...`, `Cấu hình In & Ký số`).
  - **Bệnh án mẫu (PA 2) cho PHCN:** *Trước:* chưa hỗ trợ PHCN; mô tả trong `HospitalAdmin` chưa ghi PHCN. *Sau:* `FrmBANTPHCN` (12/20 trường) & `FrmTKBANTPHCN` (20/20 trường) hiện nút **`Bệnh án mẫu`** tương thích song song cả mã danh mục cũ `mahsba = 9` và mới `mahsba = 29`; `XFrmOptionAdmin` hiển thị rõ **`Chung 20, RHM 21, YHCT 26/28, PHCN 9/29`**.
  - **Phiếu nghỉ ốm (`FrmNghiOm` — `CT07`):** *Trước:* chưa có nút hợp nhất `Xem lại` / `Hủy ký số DH EMR`; ký 2 chữ ký (`046`, `044`) gửi lưu trùng cả 2 lượt và trùng `MaPhieu` Liên 1/Liên 2. *Sau:* gắn menu hợp nhất (mặc định **TẮT**, `0%` đổi hành vi KH cũ); Liên 1 giữ `MaPhieu = makb`, Liên 2 tách `MaPhieu = {makb}_Lien2`; hỗ trợ xem lại, hủy ký gộp 2 liên (`state = 5`), và bổ sung liên kết **`Xem hướng dẫn triển khai & sử dụng (Wiki) ↗`** trên `XFrmPrintSignConfig` (bấm được cả ở chế độ Xem).
- **Cách bật / tắt & mặc định an toàn:**
  - `Zero-DDL 100%` (tương thích PostgreSQL `9.4+`, không tạo/sửa bảng, cột, index hay hàm SQL).
  - `0%` bắt buộc sửa file `.repx` đơn vị (giữ tương thích ngược `100%` với dữ liệu cũ và KH chưa bật DH-EMR / chưa bật `Bệnh án mẫu`).
  - Mặc định `PrintSignUnified` cho `HosReg.Code.FrmNghiOm` và `Prescription.FrmTKBANTPHCN.TomTatBA` đang **TẮT** (`Enabled = false`); Quản trị bật riêng trong `XFrmPrintSignConfig` khi đơn vị sẵn sàng.
  - **Lưu ý vận hành dịch vụ ký số:** khuyến nghị nâng cấp dịch vụ **`dh-chukyso-go >= 1.26.1229.0`** (nhánh QT10 `EMR_KY_THEO_QUY_TRINH=true`) trên server triển khai; bản vá C# này KHÔNG nâng cấp live service trên máy chủ khách hàng và giữ nguyên tương thích fallback cho server cũ.
  - **Lưu ý mẫu in `Prescription_TomTatBANTPHCN`:** Quản trị đơn vị lưu mẫu `.repx` có marker chữ ký lần đầu trước khi ký số độc lập (đồng nhất hành vi với `Prescription_TomTatBANTChung` và `Prescription_TomTatBANTYHCT`).
- **Bảng phiên bản đồng bộ DAG (13 repo — `TOLAPTRINH#314` / `PR #917`):**
| Tầng | Repo / Module | Phiên bản trước | Phiên bản mới |
| :---: | :--- | :---: | :---: |
| DLL | `OTH` | `1.26.1230.0` | `1.26.1231.0` |
| DLL | `OTH.XForms` | `1.26.1230.3` | `1.26.1231.0` |
| DLL | `OTH.XForms.v.1.0` | `1.26.1230.5` | `1.26.1231.0` |
| DLL | `XtraRPT` | `3.26.1231.0` | `3.26.1231.1` |
| DLL | `HosPre.DataAccess` | `1.26.1231.0` | `1.26.1231.1` |
| DLL | `HosReg.Code` | `3.26.1230.2` | `3.26.1231.0` |
| EXE | `Prescription` | `3.26.1231.1` | `3.26.1231.2` |
| EXE | `Register` | `3.26.1230.2` | `3.26.1231.0` |
| EXE | `Treatment` | `4.26.1231.1` | `4.26.1231.2` |
| EXE | `Printer` | `3.26.1231.2` | `3.26.1231.3` |
| EXE | `Diagnose` | `3.26.1231.0` | `3.26.1231.1` |
| EXE | `Laboratory` | `3.26.1231.0` | `3.26.1231.1` |
| EXE | `HospitalAdmin` | `3.26.1230.5` | `3.26.1231.0` |
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan
---
### Phần 2 — Chi tiết thay đổi (Tầng Code, Phạm vi ảnh hưởng / Blast Radius & Kiểm chứng)
- **Tầng Code & phạm vi ảnh hưởng (blast radius):**
  - `[A]` **`HosPre.DataAccess`** (`DmBenhNhanAdapter.GetDSBenhNhan`, `GetDSBenhNhanCC`, `BNNoiTruAdapter.InsBANgoaiTru`): bỏ join `NV × TT` gây fan-out `1×2`, thay cờ `chuyen` bằng `EXISTS` 1:1 trên `current.chuyenphong`, đổi lọc ngày sang khoảng SARGable `>= :ngay_tu AND < :ngay_den` kèm neo index `KB.thangkt`/`KB.namkt` (nhánh không phải `p48h`), gỡ 2 `LEFT JOIN` chết; bổ sung kiểm tra idempotency `bnnoitru` và cập nhật `current.khambenh.maxt = '07'` trong cùng transaction có phạm vi `WHERE madv = :madv AND maphong = :maphong AND COALESCE(maba, '') = '' AND xoa = 0` (bảo toàn 100% quy tắc `TOLAPTRINH#299` / `PR #879`). Đồng bộ state `maxt` tại `Prescription/Forms/FrmKhamBenh.EmrBantTab.cs` & `UcEmrBantWorkspace.CoBenhAnHienTai`. **Blast radius:** chỉ ảnh hưởng truy vấn danh sách BN khám bệnh / cấp cứu và thao tác lập BANT.
  - `[B]` **`XtraRPT`** (`UnifiedPrintSignButtonHelper.DispatchMenuActionDeferred`), **`OTH`** (`ReportSignPresetCatalog.cs`), **`Prescription`** (`FrmTKBANTPHCN.cs`): trì hoãn callback popup menu qua `BeginInvoke` (có kiểm `IsDisposed`/`IsHandleCreated`, cờ chống re-entrancy `_isDispatchingMenuAction`, không dùng `Application.DoEvents()`) cho cả 3 nhánh menu (`UIContextMenu`, `DXPopupMenu`, `ContextMenuStrip`) — **blast radius:** khắc phục triệt để treo popup cho `42` form / `46+` nút toàn hệ thống. Sửa `inTongKetBANT(bool pSoHoa)` truyền đúng `pSoHoa` cho cả 2 tờ PHCN; bổ sung `InitUnifiedPrintSignTomTatBA`, `manv_bacsi` fallback, `ApDungCheckboxTomTatBenhAn`, `DHEmrContext` (`BA_NGOAITRU_PHCN`, `MaPhieu = "TOM_TAT"`) và preset `Prescription_TomTatBANTPHCN`.
  - `[C]` **`Prescription`** (`FrmBANTPHCN.cs`, `FrmBANTPHCN.BantMau.cs`, `FrmTKBANTPHCN.cs`, `FrmTKBANTPHCN.BantMau.cs`, `BantMauFieldRegistry.cs`, `BantMauRepository.cs`, `BantMauReportPreviewHelper.cs`, `FrmBantMauPicker.cs`, `FrmBantMauDesigner.cs`, `Prescription.csproj`) & **`OTH.XForms.v.1.0`** (`XFrmOptionAdmin.cs`): mở rộng 20 trường mẫu PHCN, xem trước 2 tờ `xtraPHCN_PhanChung` & `xtraPHCN_TongKetBA` (`0% PII` placeholder), dùng `DmHsbaResolver.IsBantMaHsbaPHCN` / `GetBantEquivalentMaHsba` (không hardcode `"29"`), cập nhật mô tả `grpBantMau`. **Blast radius:** chỉ kích hoạt khi Admin bật `khambenh_option.BantMauEnable = true`.
  - `[D]` **`XtraRPT`** (`ClsXtraRPT.chukyso.cs`, `ClsXtraRPT.void.baseCreateRptIn.cs`), **`HosReg.Code`** (`FrmNghiOm.cs`), **`OTH.XForms`** (`XFrmPrintSignConfig.cs`):
    - **Kiểm định nguyên tắc 3 tầng DH-EMR:** tuân thủ 100% — form C# truyền đủ `DHEmrContext` / `MaNvTrinhKy` / `NguoiThaoTac`; `XtraRPT` không tự khóa tài khoản/người ký theo thứ tự, không lọc `dmcts` mới, không gửi `manv_dang_nhap=""`, không chạm `kyso/api.go`; quyền ký do Go/NodeJS quyết định qua `EMR_KY_THEO_QUY_TRINH`.
    - **Blast radius `[D.1]` (`GoiKySoPdf` + nhánh fallback `ClsXtraRPT.chukyso.cs`):** tính `remainingSteps` thực tế sau probe và bổ sung tham số `autoSkipIntermediateSave` để gửi `isSaveFile = false` cho bước trung gian `0..N-2` và `isSaveFile = true` cho bước cuối `N-1` (vá lỗi trước đây `GoiKySoPdf` bỏ qua `laBuocCuoi` khi `KyTrungGianKhongLuuFile = false`). Giữ nguyên `100%` JSON payload cho phiếu 1 chữ ký, phiếu không có `EmrContext.IdHoSo` (BAĐT), trường hợp caller chủ động truyền `KySoOption.IsSaveFile`, và nhánh QT10 trên server mới. Nếu bước giữa lỗi (`step 1` throw), bước 0 không để lại file mồ côi trên server.
    - **`FrmNghiOm` (`CT07`):** tách helper `BuildNghiOmEmrContext(bool isLien2)` (Liên 1 = `makb`, Liên 2 = `{makb}_Lien2`, đúng `LoaiHoSoKcb`/`MaBa`), gắn `UnifiedPrintSignButtonHelper` (`FunctionKey = "HosReg.Code.FrmNghiOm"`), Preview Liên 1 rồi Liên 2 (`SkipAdminDesignPrompt = true`), `HuyKySoDhEmrNghiOm` idempotent qua `XMsgBox.Ques` + `MarkCancelledState` (`state = 5`), và bỏ các lệnh `CreateXtrRpt` thừa với `htPara` rỗng. Sửa null-check `option` trước `option.SkipAdminDesignPrompt` trong `ClsXtraRPT.void.baseCreateRptIn.cs`.
    - **`XFrmPrintSignConfig`:** gắn hyperlink `lnkHuongDanPrintSignWiki` trỏ tới `https://i.dh-his.com/dh-assets/dh-huong-dan` (`UseMnemonic = false`, `try/catch` + `XMsgBox.Warn`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/314
- 📗: `Zero-DDL 100%` (PostgreSQL `9.4+`) · `0%` bắt buộc sửa `.repx` · dùng `XMsg` / `XMsgBox` chuẩn hệ thống · không chạm `FrmCauHinhMay.cs` · không thêm biến môi trường ngoài `EMR_KY_THEO_QUY_TRINH`.
- 📕: Đã review độc lập chỉ-đọc (vá sạch 2 P0 + 8 P1 + 1 P0 bổ sung tại `GoiKySoPdf` và 1 lỗi z-order kiểm định E2E) · MSBuild Release `0` lỗi toàn DAG · Unit tests `15/15 PASS` · Benchmark đa DB (`77154`, `96148`, `96152`, `92007`) `EXACT MATCH`, nhanh hơn `1.8×–7.8×`, giảm buffers `3×–27×` (ca fan-out `1×2` giảm từ `2 → 1` dòng) · Test giao dịch khám 2 phòng `PASS` · 10 ảnh E2E WinForms `0% PII` (`HTTP 200`):
![Radio BANT trên FrmKhamBenh hết trùng 2 dòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-779_capture_agent-frmmain-9aud_1798664350067.png)
![Danh sách Tất cả trên FrmKhamBenh sạch 0 PII](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-780_capture_agent-frmmain-9aud_1798664356861.png)
![Kịch bản khám 2 phòng giữ chính xác cờ chuyển phòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-781_capture_agent-frmmain-9aud_1798664480013.png)
![FrmTKBANTPHCN mở từ mã danh mục 9 hiện đủ nút ký số và Bệnh án mẫu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-783_capture_agent-frmmain-9aud_1798664616360.png)
![Menu hợp nhất DH-EMR trên nút Tóm tắt FrmTKBANTPHCN](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-784_capture_agent-frmmain-9aud_1798664654880.png)
![Popup menu đóng hoàn toàn sau khi bấm In và ký số DH EMR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-785_capture_agent-frmmain-9aud_1798664676231.png)
![FrmBantMauPicker cho PHCN mã 9 xem trước 2 tờ không chứa PII](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-787_capture_agent-frmmain-kqh7_1798664838873.png)
![FrmNghiOm CT07 tích hợp nút hợp nhất In và ký số DH EMR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-788_capture_agent-frmmain-kqh7_1798664866106.png)
![HospitalAdmin Tab Khám bệnh liệt kê phạm vi Chung 20 RHM 21 YHCT 26 28 PHCN 9 29](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-790_capture_agent-frmmain-pm8t_1798665055396.png)
![XFrmPrintSignConfig hiển thị liên kết Wiki hướng dẫn triển khai](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-791_capture_agent-frmmain-qtjh_1798665176550.png)

## [v.3.26.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612310-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (Item #391 · PA 1 · PR #915)

- **Vị trí trên phần mềm (UI HIS):**
  - **Thiết kế & in mọi mẫu EMR có chữ ký bệnh nhân (`<<BNSIGN>>`):** **Tình hình phẫu thuật** → **Giấy cam kết PTTT TT32** (`treat_giay_camket_pt`) và toàn bộ các mẫu có `<<BNSIGN>>` / `<<PATIENTSIGN>>` / `<<VTSIGN>>` / `<<BNNAME>>` / `<<BNTIME>>` trên các phân hệ dùng chung `XtraRPT.dll`, `DH.SignEvolis.dll`, `DH.XML4750.dll`.
- **Mục đích nghiệp vụ:**
  1. **Chuẩn hóa 3 parameter chữ ký bệnh nhân ẩn đồng nhất với `Printer` (Zero-DDL, mọi mẫu có `<<BNSIGN>>`):**
     - `pTenNguoiKyBenhNhan` — Tên người ký (bệnh nhân / thân nhân)
     - `pNgayKyBenhNhan` — Ngày ký của bệnh nhân (`Ngày dd tháng MM năm yyyy`, để trống `""` khi chưa ký trên phiếu EMR — không chèn dấu chấm)
     - `pNgayGioKyBenhNhan` — Ngày giờ ký của bệnh nhân (`dd/MM/yyyy HH:mm:ss`, để trống `""` khi chưa ký)
     - Tự động xuất hiện trong **Field List → Parameters** ngay lần mở Report Designer đầu tiên (kể cả mẫu cũ lưu trong DB chưa khai báo), không ghi đè parameter đã tồn tại, không làm rác báo cáo thống kê thuần túy.
     - **Bảo toàn 100% `[Parameters.loaiqh]`** (lấy từ `current.psdangky.loaiqh`, không bị ghi đè bởi `tennguoiky`).
  2. **Bổ sung marker `<<BNTIME>>` / `<<BNTIME:report>>` / `<<BNTIME:<key>>>`:** Tự lấy font/cỡ chữ/căn lề/màu giống `<<BNNAME>>`, giữ nguyên tiền tố/hậu tố xung quanh (VD: `Ký lúc: <<BNTIME>>`), tự xóa thành `""` khi chưa ký để không lọt chữ marker ra bản in/PDF.
  3. **Khai báo sẵn 3 parameter trên mẫu mặc định Giấy cam kết PTTT TT32** (`xtraGiay_CamKet_PhauThuat`) và **gửi trường JSON tùy chọn `"tennguoiky"`** cho luồng **Ký sau qua QR** (`DH.SignEvolis` → `POST /api/his/phien` & `POST /api/his/phien/{id}/kysau`, tương thích ngược 100% server `dh-benhnhan-ky-go` cũ).
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không chạy script SQL).
- **Lưu ý triển khai:** Nếu đơn vị muốn bật lưu `tennguoiky` cho luồng **Ký sau qua QR** trên web/tablet, cần triển khai đồng bộ bản nâng cấp dịch vụ `dh-benhnhan-ky-go` trên server khách hàng.
- **Bảng phiên bản tương thích (DAG 8 repo — Item #391 · PR #915):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 (DLL) | `DH.SignEvolis.dll` | `1.26.1224.0` | `1.26.1231.0` |
  | 1 (DLL) | `XtraRPT.dll` | `3.26.1230.3` | `3.26.1231.0` |
  | 1 (DLL) | `DH.XML4750.dll` | `1.26.1230.0` | `1.26.1231.0` |
  | 2 (EXE) | `Prescription.exe` (`Prescription`) | `3.26.1230.10` | `3.26.1231.0` |
  | 2 (EXE) | `Treatment.exe` (`Treatment`) | `4.26.1230.7` | `4.26.1231.0` |
  | 2 (EXE) | `Diagnose.exe` (`Diagnose`) | `3.26.1230.5` | `3.26.1231.0` |
  | 2 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1231.1` | `3.26.1231.2` |
  | 2 (EXE) | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` | `3.26.1231.0` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- 📦: `[Laboratory v.3.26.1231.0 | Item #391 | PR #915]` Phát hành đồng bộ EXE tiêu thụ `XtraRPT.dll v.3.26.1231.0`, `DH.SignEvolis.dll v.1.26.1231.0` và `DH.XML4750.dll v.1.26.1231.0` (không sửa mã nguồn C# của EXE).
- 🐛: Qua independent read-only review đã vá triệt để 3 P1: (1) không ghi `pTenNguoiKyBenhNhan` / `pNgayKyBenhNhan` / `pNgayGioKyBenhNhan` vào static `Xtra.htPara` (tránh rò rỉ chéo giữa 2 BN & xung đột kiểu `DateTime`), (2) chọn slot đã ký cho parameter cấp báo cáo trong multi-slot `<<BNSIGN>>`, (3) bảo vệ Phiếu 01/KBCB (`preserveExistingDates`) không ghi đè `"Ngày ..... tháng ..... năm ......"` hoặc timestamp của `Printer`; đồng thời ưu tiên `soleKey` trước `sqlAny` và tách `hasModifiedPdf` khỏi `hasEmbedded`.
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/915
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · tương thích ngược `tennguoiky`, `ptennguoiky`, `<<BNNAME...>>` và `Printer` (Phiếu 01/KBCB).
- 📕: Build Release 0 lỗi + Unit tests `95/95 PASS` + E2E thực địa `dh-his-bridge v3.31.8` (`0% PII`, `6/6` ảnh S3 `HTTP 200`):

![Ca 1 — Report Designer Giấy cam kết PTTT TT32 tự hiện sẵn 3 parameter mới](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612301959-743_capture_e2e-item391-tt32_1798660746917.png)

![Ca 4 — Chưa ký: không lọt chữ <<BNTIME>> hay <<BNNAME>>, giữ nguyên tiền tố Ký lúc:](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302001-746_capture_e2e-item391-tt32_1798660859452.png)

![FormSign — Ký lần đầu với chuỗi quan hệ tùy chỉnh Người thân test (Con)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-747_capture_e2e-item391-tt32_1798660923939.png)

![Ca 2 — Ký lần đầu: nét ký + <<BNNAME>> + Ký lúc: <<BNTIME>> + 3 parameter + loaiqh giữ nguyên](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-748_capture_e2e-item391-tt32_1798660947306.png)

![Đối chiếu side-by-side Ca 4 (Chưa ký) vs Ca 2 (Ký lần đầu)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302012-752_item391_compare_ca4_vs_ca2.png)

![Ca 3 — Hồi quy HospitalPrinter.exe Phiếu 01/KBCB (0% PII, giữ nguyên layout)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302013-753_item391_ca3_phieu01_regression_redacted.png)

## [v.3.26.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612301-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Khám bệnh / Bệnh án ngoại trú (Hồ sơ EMR):** `Prescription.exe` → **Khám bệnh** (`FrmKhamBenh`) → Tab **Bệnh án ngày (Hồ sơ EMR)** → `Chung (20)` → **Phiếu khám bệnh vào viện** (`Prescription_BANTChung`) → Tab **Trang in / Ký số** (và toàn bộ các phân hệ in/ký số dùng chung thư viện lõi `XtraRPT.dll`: `HospitalPrinter.exe`, `Treatment.exe`, `Diagnose.exe`, `DH.Laboratory.exe`).
- **Mục đích nghiệp vụ:**
  1. **Hết báo động giả xung đột mẫu đa vai trò (`<<SIGN:1:044>>`):** Khi mẫu in hợp lệ có sẵn ô ký phục vụ người ký hiện tại (khớp trực tiếp `manv` hoặc ô động `[Parameters.*]` / `[Field]` / `DataBindings` hoặc ô tĩnh `<<SIGN>>` / `<<SIGN:n>>`), hệ thống không còn báo xung đột giả với các ô cố định vai trò khác (như ô Giám đốc `<<SIGN:1:044>>` đặt cạnh ô động Bác sĩ `<<SIGN:1:[Parameters.manv_bacsi]>>`). Vẫn bảo toàn 100% cảnh báo thật (`TOLAPTRINH#244`) khi mẫu *chỉ* có marker hardcode khác người ký, và giữ nguyên chốt chặn cứng marker đánh giá rỗng `<<SIGN:n:>>` (`PR #901`).
  2. **Ẩn modal cảnh báo khi mới mở tab xem trước nhúng:** Không bật hộp thoại cảnh báo chặn ngang lúc người dùng mới chuyển tab **Trang in / Ký số** (`EmbeddedMode`); chỉ kiểm tra và cảnh báo xung đột thật đúng thời điểm người dùng bấm **Ký số** (chống lặp 2 lần ở chế độ non-embedded, không chặn cứng luồng ký 3 tầng DH-EMR).
  3. **Hiển thị sắc nét `[‹‹SIGN:1:044››]` trên hộp thoại cảnh báo:** Chuẩn hóa chuỗi hiển thị bằng `EscapeXMsgBoxText` tương thích DevExpress v17.1 `XFrmMsgBox` (`AllowHtmlString=true`, `UseMnemonic=true`), hết lỗi hiện `[lt;lt;SIGN:1:044gt;gt;]`.
- **Yêu cầu CSDL & mẫu in:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột, index hay hàm SQL) · **`0%` sửa `.repx`**.
- **Lưu ý triển khai cho đơn vị `77154`:** Đơn vị xác nhận lại nghiệp vụ mẫu **Phiếu khám bệnh vào viện** (`Prescription_BANTChung`) có cần Giám đốc (`044`) ký cùng Bác sĩ không và kiểm tra tham số **`EMR_KY_THEO_QUY_TRINH`** trên dịch vụ ký số (khi đặt `false`, dịch vụ ký số tự ký cả CTS Giám đốc `044` nếu cả 2 tài khoản đều có CTS hoạt động).
- **Bảng phiên bản tương thích (DAG 6 repo):**
  | Tầng | Module | Phiên bản |
  | :---: | :--- | :--- |
  | DLL | `XtraRPT.dll` | `3.26.1230.3` |
  | EXE | `Prescription.exe` (`Prescription`) | `3.26.1230.8` |
  | EXE | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.7` |
  | EXE | `Treatment.exe` (`Treatment`) | `4.26.1230.7` |
  | EXE | `Diagnose.exe` (`Diagnose`) | `3.26.1230.4` |
  | EXE | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- ✨: Nâng cấp `PrintSignSignerResolver.FindConflictingHardcodedSignMarkers` (`XtraRPT/PrintSign/PrintSignSignerResolver.cs`) hỗ trợ quét đủ `XRLabel` / `XRTableCell` / `XRSubreport` (bỏ qua control ẩn tĩnh `Visible=false`), `DataBindings` / `ExpressionBindings`, phân tích chuẩn `:Chức danh`, unwrap `{{manv}}`, bỏ qua `<<SIGN:QR>>` và không để marker rỗng `<<SIGN:1:>>` che lấp xung đột thật; bổ sung overload `(XtraReport, IEnumerable<string>)` & `BuildHardcodedConflictWarningMessage` (giữ nguyên chữ ký public `(XtraReport, string)` tương thích ngược ABI 100%).
- 🐛: Điều chỉnh `Xtra._ShowPdfSignVerificationForm` (`XtraRPT/ClsXtraRPT.SignVerification.cs`) không bật modal `XMsgBox.Warn` khi nạp xem trước nhúng (`option.EmbeddedMode` / `IsPreviewTabSwitch`), chuyển kiểm tra xung đột thật sang thời điểm bấm **Ký số** (`thucHienKySoAction` / trước `CallSignAPI`) với cờ `hasWarnedHardcodedConflict` chống lặp 2 lần, chuẩn hóa `taikhoan → manv` cho `dicSignManv` qua `GetManvByTaikhoanlv`, và chọn top-level owner form an toàn cho form nhúng.
- 🐛: Chuẩn hóa escape chuỗi cảnh báo trên `XFrmMsgBox` bằng `EscapeXMsgBoxText` (`<` → `‹`, `>` → `›`, `&` → `&&`) tại `BuildHardcodedConflictWarningMessage` và 3 vị trí chặn marker rỗng trong `XtraRPT/ClsXtraRPT.chukyso.cs` giúp hiển thị sắc nét `[‹‹SIGN:1:044››]` trên DevExpress v17.1.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/312
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/911
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · `0%` sửa `.repx` · bảo toàn kiến trúc 3 tầng DH-EMR (không ghi đè `vt.MaNv`, không chặn cứng cục bộ sau khi đóng cảnh báo).
- 📕: Kiểm thử Release DLL `10/10 PASS` + E2E WinForms thực địa `0% PII` (4 ảnh S3 `HTTP 200`):

![Mẫu thật 77154 — Chuyển tab Trang in / Ký số (0 popup cảnh báo giả)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1521_item387_e2e_a_preview_0popup_v2.png)

![Mẫu thật 77154 — Bấm Ký số (0 popup xung đột giả, đi thẳng CallSignAPI)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1522_item387_e2e_a_click_kyso_no_conflict.png)

![Giả lập TOLAPTRINH#244 (chỉ 1 ô hardcode 044) — Tab Trang in / Ký số (0 modal lúc xem trước)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1523_item387_e2e_b_preview_0popup_clean.png)

![Giả lập TOLAPTRINH#244 — Bấm Ký số (hiển thị sắc nét cảnh báo [‹‹SIGN:1:044››])](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301247-item387_e2e_b2_clean.png)

<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612300-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **In phiếu KCB / Bảng kê chi phí 01/KBCB & Mở khóa chứng từ:** `HospitalPrinter.exe` → **In phiếu KCB** (`FrmInPhieuKCB` — menu in lại / ký số / **Mở khóa chứng từ** / **Hủy ký số Phiếu 01**), **Khám bệnh** / **Điều trị** / **CLS** dùng chung thư viện `XtraRPT.dll`, `DH.ChuKySo.dll`, `OTH.dll`, `OTH.XForms.dll`, `HosPrinter.dll`.
  - **Giấy ra viện Bệnh án ngoại trú (BANT):** `Prescription.exe` → **Khám bệnh / Bệnh án ngoại trú** (`FrmTKBANTChung`, `FrmTKBANTPHCN`, `FrmTKBANTRHM`, `FrmTKBANTYHCT`) → **In Giấy ra viện / Ký số**.
  - **Thiết kế & kiểm tra mẫu báo cáo:** **Report Designer** (`OTH.dll` — preset `Prescription_GiayRaVien` và công cụ kiểm tra mẫu `DesignerTemplateValidator`).
- **Phạm vi phát hành này (`Laboratory v.3.26.1230.0`):** Đóng gói lại `DH.Laboratory.exe` dùng chung bản `XtraRPT.dll 3.26.1230.2`, `OTH.dll 1.26.1230.0`, `OTH.XForms.dll 1.26.1230.2` (không đổi mã nguồn C# của `Laboratory`, gom đủ `TOLAPTRINH#308` & `#309`).
- **Mục đích nghiệp vụ:**
  1. **Tự chữa lệch trạng thái in lại thông minh & đồng bộ hủy ký số (`PR #900` / `TOLAPTRINH#309`):** Khi phiếu đã bị hủy/thu hồi/từ chối trên Web EMR (`trang_thai ∈ {3, 4, 5}` hoặc `da_huy = true`), hệ thống không còn mở nhầm PDF `[ĐÃ HỦY KÝ]`, không bung popup *"chưa có mã đối chiếu nội dung"* cho phiếu cũ, tự động cập nhật `current.uuid_state.state = 5`, xóa cache và chuyển thẳng sang ký mới; khi mất mạng/HTTP `5xx`/timeout tuyệt đối không ghi nhầm `state = 5`; xử lý idempotent khi đua trạng thái `HUYKY` trả `SAI_TRANG_THAI (4/5)` hoặc `KHONG_TIM_THAY`; đồng bộ mở khóa UUID v5 & hủy trạng thái UUID v7 trên Phiếu 01 (`HuyKySoPhieu01TatCa`).
  2. **Chuẩn hóa người ký Giấy ra viện BANT & chặn marker rỗng (`PR #901` / `TOLAPTRINH#308`):** Quy đổi bắt buộc `taikhoan → manv` trên 4 form BANT (`Chung`, `PHCN`, `RHM`, `YHCT`) và `ClsDhEmrOutpatientHelper`; truyền đủ `Parameters.manv_truongkhoa`, `Parameters.manv_giamdoc` và `DataSet("GiayRaVienBANT")` đồng nhất; không nhồi bác sĩ điều trị vào slot `<<SIGN>>` của Giấy ra viện; chặn rõ ràng marker động evaluate rỗng (`<<SIGN:1:>>`, `<<SIGN:2:>>`) bằng `XMsgBox.Warn` và **escape HTML** (`WebUtility.HtmlEncode`) để thông báo hiển thị nguyên văn `<<SIGN:178>>` thay vì `[ >]`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột, index hay hàm SQL.
- **Hành vi mặc định an toàn cho 3 nhóm khách hàng:**
  - **Nhóm 1 — Đang tắt ký số / tắt `SmartReprint` / nút mặc định `In toa thuốc + Mẫu BHYT ▼` (`Enabled = false`):** Giữ nguyên 100% luồng cũ, `0` thay đổi hành vi, `0` phát sinh thao tác thêm.
  - **Nhóm 2 — Đang bật ký số / `SmartReprint` / Phiếu 01 & mẫu Giấy ra viện cũ (`77154`):** Tự động chữa lệch trạng thái `3/4/5` an toàn khi Gateway xác nhận rõ; mẫu cũ `[TruongKhoa.manv_truongkhoa]` / `[NguoiDaiDien.manv_nguoidaidien]` tự nhận đúng `manv` và họ tên từ `DataSet("GiayRaVienBANT")`.
  - **Nhóm 3 — Đang bật ký theo quy trình nhiều cấp (`EMR_KY_THEO_QUY_TRINH`) / mẫu chuẩn mới:** Preset `Prescription_GiayRaVien` dùng `<<SIGN:1:[Parameters.manv_truongkhoa]>>` + `<<SIGN:2:[Parameters.manv_giamdoc]>>`, truyền đúng `manv` chuẩn theo thứ tự `1 → 2` và cảnh báo `TRAP_11` / `TRAP_12` trên mẫu lỗi.
- **Bảng phiên bản tương thích (DAG 10 repo — phát hành chung 1 bản `XtraRPT.dll`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | DLL 1 | `DH.ChuKySo.dll` | `24.26.1230.1` |
  | DLL 2 | `XtraRPT.dll` | `3.26.1230.2` |
  | DLL 3 | `OTH.dll` | `1.26.1230.0` |
  | DLL 3 | `OTH.XForms.dll` | `1.26.1230.2` |
  | DLL 4 | `HosPrinter.dll` | `3.26.1230.2` |
  | EXE | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.5` |
  | EXE | `Prescription.exe` (`Prescription`) | `3.26.1230.4` |
  | EXE | `Treatment.exe` (`Treatment`) | `4.26.1230.3` |
  | EXE | `Diagnose.exe` (`Diagnose`) | `3.26.1230.3` |
  | EXE | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.0` |
- **Tài liệu hướng dẫn:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan)

---

### Phần 2 — Chi tiết thay đổi

- ✨: [TOLAPTRINH#309 | PR #900] Bổ sung `XemTaiLieuResult`, `XemTaiLieuChiTiet(..., layTep)` và `LayPdfDaKyConHieuLuc(...)` trong `DH.ChuKySo/CallAPI.cs` (giữ nguyên chữ ký cũ `XemTaiLieu`/`LayPdfDaKy` đảm bảo tương thích nhị phân); tự chữa lệch trạng thái `3/4/5` trong `UnifiedPrintSignCoordinator.cs` (không ghi nhầm `state = 5` khi HTTP `5xx`/timeout); xử lý idempotent `KHONG_TIM_THAY`/`SAI_TRANG_THAI (4/5)` và quyền `moKhoaKhacEkip` trong `ClsXtraRPT.SignVerification.cs`; đồng bộ hủy UUID v7 trong `OTH.XForms/HosPrinter/callForm.cs` và `HosPrinter/Classes/MoKhoaHuyKySoHelper.cs`.
- 🐛: [TOLAPTRINH#308 | PR #901] Chuẩn hóa quy đổi `taikhoan → manv`, truyền đủ `Parameters.manv_truongkhoa`/`manv_giamdoc` và `DataSet("GiayRaVienBANT")` trên 4 form `FrmTKBANTChung`/`PHCN`/`RHM`/`YHCT` và `ClsDhEmrOutpatientHelper.cs`; chặn marker động evaluate rỗng `<<SIGN:n:>>` bằng `XMsgBox.Warn` trong `ClsXtraRPT.SignBrickExtractor.cs`/`ClsXtraRPT.chukyso.cs`; cập nhật preset & validator (`TRAP_11`/`TRAP_12`) trong `OTH/ClsXtraRPT/DesignerTools/`; escape HTML (`WebUtility.HtmlEncode`) cho marker `<<SIGN:...>>` trong `XFrmMsgBox` (`c2621226d`) để `<<SIGN:178>>` hiển thị nguyên văn thay vì `[ >]`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/308
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/309
- 📗: Zero-DDL 100% — tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột hay SQL nâng cấp; tái sử dụng `current.uuid_state` và `current.dmcts` hiện hữu.
- 📕: E2E ký số thật `0% PII`, `15/15` ảnh S3 `HTTP 200` (bucket `ohau27.08` & `votranh415`), `outboundGuard` 100% host test `192.168.50.88:5441` (`0` traffic CA/HĐĐT prod):
  - **PR #900 / TOLAPTRINH#309 (8 ảnh):**
  - ![SC3 legacy rec==null OK](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-988_sc3_legacy_rec_null_ok_clean.png)
  - ![SC4 mokhoact before](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-989_sc4_mokhoact_before.png)
  - ![SC4 resigned after unlock](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-991_sc4_resigned_after_unlock_clean.png)
  - ![SC5 mokhoa confirm popup](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-992_sc5_mokhoa_confirm_popup_clean.png)
  - ![SC5 resigned after race](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-993_sc5_resigned_after_race_clean.png)
  - ![SC6 PDF real signatures v2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-996_sc6_pdf_real_signatures_v2_clean.png)
  - ![Item 378 printer regression v1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612300740-capture_item378-printer_1798616091941.png)
  - ![Item 378 printer regression v2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300740-capture_item378-printer-v2_1798616389464.png)
  - **PR #901 / TOLAPTRINH#308 (7 ảnh):**
  - ![Item 374 real S1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300851-732_capture_item374-real_1798620641794.png)
  - ![Item 374 real S2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300856-734_capture_item374-real_1798620998816.png)
  - ![Item 374 r2fresh S3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300822-730_capture_item374-r2fresh_1798618951129.png)
  - ![Item 374 real S4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300858-735_capture_item374-real_1798621115306.png)
  - ![Item 374 pre 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612300751-capture_item374-pre_1798617080098.png)
  - ![Item 374 pre 2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300752-capture_item374-pre_1798617113582.png)
  - ![Item 374 77154 bound synthetic](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300751-giayravien_77154_bound_synthetic.png)

## [v.3.26.1229.0]()
### v.3.26.1229.0 — Chuyển `FrmTienSuXN.btnXem` / `btnInan` sang XtraReport TT32 & Ký số DH-EMR 3 tầng (`TOLAPTRINH#289`)
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Chuyển luồng xem/in phiếu tiền sử xét nghiệm (`FrmTienSuXN.btnXem` / `btnInan`) và nhánh tự in kết quả (`FrmXetNghiem`, `xn.hienthikq = 2`) từ Crystal Report cũ (`FrmRptPhieuXN`) sang **XtraReport TT32** (`XRptPhieuXetNghiem_TT32_Design` / mẫu chuẩn TT32) tích hợp **Ký số DH-EMR 3 tầng** (`XFrmPdfSignVerification` → `XtraRPT` → `dh-chukyso-go` → Web EMR `dh-emr-web-go`), đồng thời xử lý triệt để lỗi mượn tài khoản BS xét nghiệm (`taikhoan = tkBacsiXN`) và bổ sung đầy đủ JSON `data_payload` (`EMR_Info.DanhSachKetQua`, `HIS_Info`, `EMR_XtraPara`).
- **Phạm vi ảnh hưởng & tương thích ngược:** Áp dụng cho `DH.XML4750`, `DH.ReportCLS`, `Utilities.Executable` và `DH.Laboratory.exe`. Giữ nguyên 100% hành vi Crystal Report khi cơ sở dùng `xn.sudungmauchuan = 0..7`; bảo toàn binary ABI 8 tham số của `HOSO.ShowKqXetNghiem` cho các EXE chưa build lại (`Prescription.exe`, `Treatment.exe`); bảo toàn chính sách khóa in `CamIn` + `ketquacls` (`0/2/3/4`) trên các khoa lâm sàng và thứ tự ký `[1,2,3]` trên mẫu 3 chữ ký CD-03 (`xn.thongtinmau_morong = 1`).
- **Cấu hình mặc định & tham số:** Không yêu cầu thêm tham số mới. Tự động kích hoạt XtraReport khi `xn.sudungmauchuan = 8` hoặc `9`, và tự động bật ký số DH-EMR khi `cks.ketquacls = 1` hoặc `2` cùng `cks.url` hợp lệ (đọc tham số qua `LibraryApp.ClsThamSo.GetThamSo(...).toVString().Trim()`). Khi `cks.ketquacls = 0`, mở xem trước / in thẳng XtraReport sạch đẹp không lỗi.
- **Yêu cầu dịch vụ ký số (`dh-chukyso-go`):** Đã kiểm chứng thực tế hoạt động chuẩn trên **cả 2 chế độ**:
  - `EMR_KY_THEO_QUY_TRINH = false`: kiểm tra `dmcts` trước khi ký (cảnh báo rõ thiếu CTS, không mượn CTS), ký trực tiếp đủ `2/2` lượt (`DA_KY`) trong 1 lệnh khi đủ `dmcts` (cần `dh-chukyso-go >= e737ee5` / `5f4b6c5` cho payload Item #323 của `XtraRPT v3.26.1229.1`).
  - `EMR_KY_THEO_QUY_TRINH = true`: người ngoài lượt nhận `DA_TRINH_KY`, đúng lượt nhận `DA_KY`, thiếu `dmcts` báo lỗi rõ không mượn CTS.
  - Không thay đổi hành vi kênh cập nhật đôi (`CAPNHAT_BAT_TU_DONG=false`) theo xác nhận [#72217](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/289#issuecomment-72217 (hdhiswork/TOLAPTRINH#289)).
- **CSDL:** **`Zero-DDL`** — không chạy SQL thay đổi cấu trúc bảng, tương thích PostgreSQL `9.4+` (đã đối chiếu `EXPLAIN (ANALYZE, BUFFERS)` + cấu trúc `pg_index` trên 5 DB thực địa 27–60 GB: 100% Index Scan, 0 `Seq Scan`).
- **Phiên bản phần mềm tương thích:** `XtraRPT >= v.3.26.1229.1`, `OTH.Entity >= v.1.26.1229.0`, `DH.XML4750 v.1.26.1229.0`, `DH.ReportCLS v.1.26.1229.0`, `Utilities.Executable v.1.26.1229.0`, `DH.Laboratory v.3.26.1229.0`, `dh-emr-web-go >= v.1.0.7`, `dh-chukyso-go >= e737ee5` (`5f4b6c5`).
- **Tài liệu hướng dẫn & đặc tả:** [Wiki hướng dẫn DH-HIS](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki) · [Đặc tả kỹ thuật TOLAPTRINH#289](https://github.com/DH-Hospital/Mo-ta-he-thong/blob/main/XETNGHIEM/Mo-ta-chuyen-frmtiensuxn-xtrareport-kyso-emr-tolaptrinh-289.md).
---
### Phần 2 — Chi tiết thay đổi
- ✨: [TOLAPTRINH#289 | `DH.XML4750`, `DH.ReportCLS`, `Utilities.Executable`, `Laboratory`] Chuyển `FrmTienSuXN.btnXem` / `btnInan`, `FrmXetNghiem` (`xn.hienthikq = 2`) và `ClsXetNghiem.Preview` sang `DH.XML4750.HOSO.ShowKqXetNghiem` khi `xn.sudungmauchuan = 8|9`; chuẩn hóa đọc tham số sang `LibraryApp.ClsThamSo.GetThamSo(...).toVString().Trim()`; bổ sung overload 9 & 10 tham số (`pViewSignForm`, `pDirectPrint`) giữ nguyên ABI 8 tham số; cung cấp bảng `chukyso.sign_bschidinh`, đầy đủ `Option.EmrContext` (`TenPhieu` rõ nhóm XN, `CustomSignSuccessTitle`, `MaNvTrinhKy`/`NguoiThaoTac` theo tài khoản đăng nhập thật, không khóa `NguoiKyTheoThuTu`), map `SIGN2 = mabsxn` cho mẫu 2 chữ ký, nạp `"kqxetnghiem"` cho cả mẫu chuẩn/chung/nồng độ cồn, và thêm `RenderOrPrintXtraReport` (`PrintWithDefault` với `Hoso = null`).
- 🐛: Gỡ lỗi `taikhoan = tkBacsiXN` gây mượn CTS trong `HOSO.KqXetNghiem.cs`; khắc phục treo `FrmStatus` khi xem tiền sử XN; sửa lỗi `InphieuKetQuaNongDoCon` ghi đè `Xtra.ds` làm mất bảng `qrcode`; bỏ gán `ManvBacSiChiDinh` vô điều kiện tránh lệch thứ tự `[2,3,4]` trên mẫu CD-03; bổ sung `finally` dọn cờ static và null-guard (`drXN`, `drBacsiXN`, `ketqua`, `dtKetQuaCON`, `RowType.Record`, `MaBN`, `dgCLS.DataSource`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/289#issuecomment-71817 (hdhiswork/TOLAPTRINH#289)
- 📗: Zero-DDL — không thay đổi cấu trúc CSDL, tương thích PostgreSQL `9.4+`. Kiểm chứng `EXPLAIN (ANALYZE, BUFFERS)` + `pg_index` trên **5 DB thực địa (204 GB)** + DB E2E (`100% Index Scan`, `0 Seq Scan`): `pkpn_26122026_full` 28.5 GB (`GetTienSu 4.18ms`, `GetKetQua 7.72ms`), `pknp_26122026_full` 39.0 GB (`2.05ms` / `10.64ms`), `emr_omon` 27.1 GB (`1.43ms` / `0.54ms`), `an_medic_md_f_01122026` 48.6 GB (`5.94ms` / `2.00ms`), `emr_q12` 60.8 GB (`8.43ms` / `9.67ms`), `tmp_repro_e2e_item323_pkpn_2812` (`0.64ms` / `0.17ms`).
- 📕: Đặc tả đầy đủ tại [Mo-ta-chuyen-frmtiensuxn-xtrareport-kyso-emr-tolaptrinh-289.md](https://github.com/DH-Hospital/Mo-ta-he-thong/blob/main/XETNGHIEM/Mo-ta-chuyen-frmtiensuxn-xtrareport-kyso-emr-tolaptrinh-289.md). Kiểm chứng E2E WinForms thật qua `dh-his-bridge` (`eInvoiceMode=block`, `0% PII`, review độc lập chỉ-đọc đa DB **`0 P0 / 0 P1`**) + dịch vụ `dh-chukyso-go` (cả chế độ `false` bản `5f4b6c5` và `true`) + Web EMR `dh-emr-web-go v1.0.7` + smoke đa DB trên `emr_omon` (**9/9 ảnh S3 `HTTP 200`**):
  1. **So sánh Trước vs Sau sửa (`FrmTienSuXN.btnXem`):** ![So sánh Trước vs Sau sửa](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290319-350_debug-image-laboratory-frmtiensuxn-before-vs-after-clean.png)
  2. **Case 1 (Trước sửa — Crystal Report `FrmRptPhieuXN` + kẹt `FrmStatus`):** ![Case 1 Trước sửa](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290319-326_debug-image-laboratory-frmtiensuxn-case1-before-crystal-clean.png)
  3. **Case 2a-1 (`EMR_KY_THEO_QUY_TRINH=false` — NV 561 thiếu `dmcts`, cảnh báo rõ, 0 mượn CTS):** ![Case 2a-1 Mode False Thiếu CTS](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290634-364_debug-image-laboratory-frmtiensuxn-case2a-modefalse-missing-cts-clean.png)
  4. **Case 2a-2 (`EMR_KY_THEO_QUY_TRINH=false` — ký trực tiếp `DA_KY` đủ `2/2` lượt NV 523 + NV 561 trong `XFrmPdfSignVerification`):** ![Case 2a-2 Mode False DA_KY 2/2](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290634-365_debug-image-laboratory-frmtiensuxn-case2a-modefalse-daky-clean.png)
  5. **Case 2b-1 (`EMR_KY_THEO_QUY_TRINH=true` — NV 466 ngoài lượt nhận `DA_TRINH_KY`):** ![Case 2b-1 DA_TRINH_KY](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290318-345_debug-image-laboratory-frmtiensuxn-case2b-trinhky-outofturn-clean.png)
  6. **Case 2b-2 (`EMR_KY_THEO_QUY_TRINH=true` — NV 523 đúng lượt cấp 1 ký `DA_KY` trong `XFrmPdfSignVerification`):** ![Case 2b-2 DA_KY lượt 1](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290318-347_debug-image-laboratory-frmtiensuxn-case2b-daky-clean.png)
  7. **Case 2b-3 (`EMR_KY_THEO_QUY_TRINH=true` — NV 561 thiếu `dmcts`, cảnh báo `[LOI_CA]`, không mượn CTS NV 523):** ![Case 2b-3 Thiếu dmcts](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290318-348_debug-image-laboratory-frmtiensuxn-case2b-missing-cts-561-clean.png)
  8. **Case 2c (Web EMR `dh-emr-web-go` — hiển thị phiếu đã ký `2/2`, UUIDv7, `PHIEU_XN_HOASINH`, `data_payload` JSON & PDF):** ![Case 2c Web EMR](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290318-349_debug-image-laboratory-frmtiensuxn-case2c-web-emr-clean.png)
  9. **Case 3 (Tắt CKS `cks.ketquacls=0` — mở `FrmPrintPreviewWithDefault` mẫu TT32 sạch đẹp, không kẹt `FrmStatus`):** ![Case 3 Tắt CKS](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-289/202612290318-343_debug-image-laboratory-frmtiensuxn-case3-nocks-xtrareport-clean.png)
---
### v.3.26.1228.0 — Đồng bộ lại DH.Laboratory.exe theo bộ DLL PR #848 (TOLAPTRINH#282 · DH.XML4750, OTH, OTH.XForms, XtraRPT)
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Chuẩn hóa kiến trúc ký số EMR **3 tầng** (Form C# → `XtraRPT` → Gateway `dh-chukyso-go`/NodeJS), mở rộng trích xuất JSON `du_lieu_dac_ta` phủ đủ **92/92 mã `EnumMauBieuMauEMR`** (kèm chốt chặn lọc bí mật đệ quy), và vá trọn bộ **6 lỗi thật** phát hiện qua kiểm thử E2E thực địa trên **PKĐK Phương Nam (`50.88:5441`)** và **PKĐK Nam Phương (`50.88:5000`)**.
- **Đồng bộ lại EXE (e9871):** Phát hành lại EXE từ mã nguồn GitHub mới nhất để liên kết đúng bộ DLL PR #848 (OTH v.1.26.1228.0, XtraRPT v.3.26.1228.0, OTH.XForms v.1.26.1228.0, DH.XML4750 v.1.26.1228.0, HosPre.Reports v.1.26.1228.0). **Không sửa mã nguồn C# của EXE này**, Zero-DDL.
- **Phạm vi ảnh hưởng (8 repo DAG):** `OTH v.1.26.1228.0` → `XtraRPT v.3.26.1228.0` → `OTH.XForms v.1.26.1228.0` → `DH.XML4750 v.1.26.1228.0` → `HosPre.Reports v.1.26.1228.0` → `HospitalToaThuoc v.1.26.1228.0` → `Prescription.exe v.3.26.1228.0` → `Treatment.exe v.4.26.1228.0`.
- **Yêu cầu CSDL:** **`Zero-DDL`** — không chạy SQL thay đổi cấu trúc bảng, không thêm tham số bắt buộc mới, tương thích ngược 100% với cấu hình `current.system` / `current.dmcts` hiện hành.
- **Yêu cầu dịch vụ ký số:** Hoạt động chuẩn với cả **2 chế độ** trên gateway (`EMR_KY_THEO_QUY_TRINH = false` ký trực tiếp bằng đúng CTS `manv_dang_nhap` trên `dh-chukyso-go`, và `EMR_KY_THEO_QUY_TRINH = true` trả `DA_KY` khi đúng lượt hoặc `DA_TRINH_KY` khi khác tài khoản). **Tuyệt đối không ký thay bằng CTS của bác sĩ khác** khi tài khoản đăng nhập không khớp hoặc chưa cấu hình CTS (`NO_CTS`).
- **Tài liệu đặc tả chính thức:** [EMR — Tổng quan đặc tả số hóa](https://i.dh-his.com/hdhiswork/TOLAPTRINH/wiki/EMR-Tong-Quan-Dac-Ta-So-Hoa) | [EMR — Đặc tả dịch vụ NodeJS ký số và tích hợp C#](https://i.dh-his.com/hdhiswork/TOLAPTRINH/wiki/EMR-Dac-Ta-Dich-Vu-NodeJS-Ky-So-Va-Tich-Hop-CSharp).
- **Lưu ý / cảnh báo tách riêng (ngoài phạm vi đợt vá này):**
  - Dịch vụ NodeJS cũ trên `50.88:5000` (`dhchukyso 1.26.1222.1912`) còn lỗi runtime `n is not a constructor` ở phía máy chủ; sau khi vá `PR #848`, client đã hiển thị nguyên văn lỗi máy chủ (không crash `JValue`, chỉ 1 popup).
  - NRE có sẵn khi `pskhamxn.manv` rỗng trong `DH.XML4750/HOSO.KqXetNghiem.cs:1084,1370` và bố cục mẫu `.repx` Giấy ra viện (cắt `Lời dặn` / đè ngày) trên DB khách hàng cần xử lý tách riêng.
---
### Phần 2 — Chi tiết thay đổi
- ✨: [TOLAPTRINH#282 | `PR #848` (`9b8c06de9`)] Chuẩn hóa ký số EMR 3 tầng trên 8 module (`OTH`, `XtraRPT`, `OTH.XForms`, `DH.XML4750`, `HosPre.Reports`, `HospitalToaThuoc`, `Prescription`, `Treatment`): bỏ khóa cứng `enforceAccountLock` / copy ép `dicSign` → `NguoiKyTheoThuTu`, chuẩn hóa `MaNvTrinhKy` = `manv` người đăng nhập thật, luôn gửi `manv_dang_nhap` thật (bỏ bypass `""` + `ky_tat_ca:true`), hiển thị rõ `DA_TRINH_KY`, và mở rộng trích xuất JSON `du_lieu_dac_ta` lên 92/92 mã `EnumMauBieuMauEMR` (sửa `FrmTongHopHoSoBenhAn` không làm mất JSON).
- 🐛: Vá trọn bộ 6 lỗi thật từ E2E 2 phòng khám (`c241ada07`):
  1. `[P0]` Crash `Cannot access child value on Newtonsoft.Json.Linq.JValue` khi `quy_trinh_ky`/`data`/`emr` là `null` hoặc non-object (`XtraRPT/ClsXtraRPT.chukyso.cs`, `ClsXtraRPT.SignVerification.cs`).
  2. `[P1]` Lỗ hổng lọc bí mật `EmrSecretKeyRegex` trên 16/21 mapper — bổ sung `IsSafeEmrKey` + `IsSafeEmrStringValue` trong `PopulateEmrBaPayload`, mở rộng regex camelCase, và chốt chặn đệ quy `SanitizeEmrJsonToken` fail-closed (`XtraRPT/Emr/...`).
  3. `[P1]` `TRINHKY` trên `TD32` (`36/BV2`) thiếu `emr.luot_ky[].manv` / `EmrDHKyso.manv_kyso1` — sửa dựng `emr.luot_ky` không mutate `p.MaNv`/`NguoiKyTheoThuTu`, chặn slot cao `^SIGN(?:[:_ -]?[2-9]\d*)` mượn `SIGN_ORDER.SIGN` (`XtraRPT/Emr/DHEmrContext.cs`).
  4. `[P2]` Popup `XFrmMsgBox` bật lặp 2 lần liên tiếp — bổ sung `return;` bị thiếu tại `OTH/ClsDevexpress/ClsXMsgBox.cs:18` và gộp cảnh báo về đúng 1 popup (`XtraRPT/ClsXtraRPT.SignVerification.cs`).
  5. `[P0/P1]` Cache `SignedPdfBase64` cũ của lượt 1 gây báo *"Ký số toa thuốc thành công!"* giả khi `admin`/`BS khác` bấm `Ký lần 2` (`XtraRPT/ClsXtraRPT.SignVerification.cs:1551-1692`).
  6. `[P0]` `Prescription/Forms/FrmRaToa.cs` (dòng `5967`, `12971`, `13007`) truyền `GetTaikhoanByManv(txtMaBS.Text)` làm `pTaiKhoan` thay vì `FrmMain.strUserName`, gây mượn danh tính/CTS bác sĩ kê toa.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/282
- 📗: Zero-DDL 100% — giữ nguyên cấu trúc bảng và tham số hiện hành.
- 📕: Build Release 8/8 DAG `0` lỗi, review độc lập chỉ-đọc `0 P0 / 0 P1`, C# probe `JValue` 3/3 PASS, secret canary `21/21` (`0/21` leak), `TD32 ToNodeJsTrinhKyRequest` `0` fail, E2E thực địa `PKĐK Phương Nam (50.88:5441, EMR_KY_THEO_QUY_TRINH=false)` & `PKĐK Nam Phương (50.88:5000, EMR_KY_THEO_QUY_TRINH=true)` (`26/26` ảnh S3 `0% PII`, `HTTP 200`):
  - **Đợt vá 6 lỗi (`F0`–`F3`, sau khi vá `c241ada07`):**
    - **[F0] Board 4 panel kiểm chứng 6 lỗi thật (PKNP `:5000` & PKPN `:5441`, 0% PII):** ![F0](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272240-542_pr848_fixes_e2e_board_t282.png)
    - **[F1] PKNP `:5000` Toa TT05 (BS `175`, hết crash `JValue`, 1 popup):** ![F1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272240-535_capture_np282-v2_1798410460370.png)
    - **[F2] PKPN `:5441` Toa TT05 (`admin 00 NO_CTS`, 1 popup, không mượn `439`):** ![F2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272240-540_capture_pn282-reg3_1798411129486.png)
    - **[F3] PKPN `:5441` Toa TT05 (BS khác `264`, chặn ký thay `439`, `TOTAL=6`):** ![F3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272240-541_capture_pn282-reg3_1798411194172.png)
  - **E2E PKĐK Phương Nam (`50.88:5441`, `EMR_KY_THEO_QUY_TRINH=false`, `PN-B1`–`PN-05`):**
    - **[PN-B1] Board 1 — Prescription `DA_KY` thật:** ![PN-B1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-282/202612272129-529_pn282_board1_prescription_daky.png)
    - **[PN-B2] Board 2 — Chốt chặn 3 tầng & XN:** ![PN-B2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-282/202612272129-530_pn282_board2_guards_and_lab.png)
    - **[PN-B3] Board 3 — BANT & CĐHA:** ![PN-B3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-282/202612272129-531_pn282_board3_bant_and_cdha.png)
    - **[PN-01] Capture PN-01:** ![PN-01](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272129-517_capture_pn282-pre_1798405619442.png)
    - **[PN-02] Capture PN-02:** ![PN-02](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-282/202612272129-523_capture_pn282-pre_1798406374886.png)
    - **[PN-03] Capture PN-03:** ![PN-03](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272129-526_capture_pn282-pre_1798406457934.png)
    - **[PN-04] Capture PN-04:** ![PN-04](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272129-525_capture_pn282-pre_1798406424192.png)
    - **[PN-05] Capture PN-05 (Lab):** ![PN-05](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-282/202612272129-518_capture_pn282-lab_1798405762282.png)
  - **E2E PKĐK Nam Phương (`50.88:5000`, `EMR_KY_THEO_QUY_TRINH=true`, `NP-01`–`NP-11` — phát hiện 4 lỗi gốc trước khi vá):**
    - **[NP-01] CLS chỉ định (`admin`, trước vá `JValue`):** ![NP-01](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1224_pknp_01_cls_chidinh_admin_bug_jvalue.png)
    - **[NP-02] CLS chỉ định (BS `258`, trước vá `JValue`):** ![NP-02](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1232_pknp_08_cls_chidinh_bs258_bug_jvalue.png)
    - **[NP-03] Lab XN NRE cũ (`HOSO.KqXetNghiem.cs`):** ![NP-03](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1234_pknp_10_lab_xn_nre_bug_1633.png)
    - **[NP-04] Lab XN `2026126136` số hóa (`admin`):** ![NP-04](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1235_pknp_11_lab_xn_2026126136_sohoa_admin.png)
    - **[NP-05] CĐHA Siêu âm (BS `311`, trước vá `JValue`):** ![NP-05](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1236_pknp_12_diag_sieuam_bs311_bug_jvalue.png)
    - **[NP-06] Toa thuốc (BS `258`, trước vá `JValue`):** ![NP-06](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1233_pknp_09_toathuoc_bs258_bug_jvalue.png)
    - **[NP-07] Phiếu `01/KBCB` (`admin`, trước vá `JValue`):** ![NP-07](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1237_pknp_13_phieu01_kbcb_admin_bug_jvalue.png)
    - **[NP-08] EMR BANT workspace (`admin`):** ![NP-08](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272200-1225_pknp_02_emr_bant_workspace_admin.png)
    - **[NP-09] `TD32` (`admin`, trước vá `JValue`):** ![NP-09](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-282/202612272201-1227_pknp_04_td32_admin_bug_jvalue.png)
    - **[NP-10] BANT Số hóa & Giấy ra viện (đã che PII):** ![NP-10](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-282/202612272200-1238_pknp_bant_sohoa_and_giayravien_redacted.png)
    - **[NP-11] Nhật ký `PHIEU GOP` (`admin`):** ![NP-11](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-282/202612272200-1231_pknp_07_phieugop_log_admin.png)
  - **Vòng kiểm chứng đầu (`R1-01`–`R1-03`):**
    - **[R1-01] Capture R1-01:** ![R1-01](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-282/202612271554-508_capture_t282-pre_1798386313169.png)
    - **[R1-02] Capture R1-02:** ![R1-02](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-282/202612271554-509_capture_t282-pre_1798386347508.png)
    - **[R1-03] Composed R1-03:** ![R1-03](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-282/202612271554-512_composed_horizontal_1798386878989.png)
---

## [v.3.26.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612240-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[DH.DALCLS]`, `[DH.BLLCLS]`, `[DH.XML4750]`, `[Utilities.Executable]` Bổ sung mẫu kết quả xét nghiệm **CD-03** (`XRptPhieuXetNghiem_TT32_Design`, `xn.sudungmauchuan = 9`) hiển thị đầy đủ 10 trường thông tin mẫu và hỗ trợ ký số EMR 3 vị trí (`SIGN`, `SIGN2`, `SIGN3`); bổ sung cụm nhập liệu CD-03 (`pnlThongTinMauCD03`, control Janus đặt trong `panel1` dưới `dgLoaiXN`) trên `FrmXetNghiem` khi bật `xn.thongtinmau_morong = '1'`, kèm cặp ô `Mã NV` + `Họ tên` (hỗ trợ `Enter`/`F2` mở form DevExpress `XFrmChonNhanVienCD03` lọc nhân viên đang làm việc theo `ClsCauHinhMay.Madv` hoặc tất cả) và tự động lấy mặc định Trưởng khoa theo khoa cấu hình.
- 🐛: Truyền `ClsBacSiTruc.Manv` vào `objSttCLS.Insert` trong `FrmDanhSach.cs:454` ngay từ lần lấy mẫu đầu (`stt == 0`); khắc phục `GetXetNghiem` chỉ trả `giolaymau` nội suy thay vì `giolaymau_thuc` (1 query `LEFT JOIN dmnhanvien`, không kéo `BYTEA`, giữ nguyên `tinhtranglaymau`/`nguoi_thuc_hien` cho `XML03`); bỏ cache `static` `sudungmauchuan`; sửa 4 lỗi nhánh `sudungmauchuan == "9"` trong `HOSO.KqXetNghiem.cs`; bổ sung null-guard `DateTime.TryParse` và giữ mặc định `optCd03Dat = true` khi `chatluongmau` rỗng/`NULL`; thêm nhánh `"9"` cho `btnKhangSinhDo`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1149
- 📗: Bổ sung 6 cột trên `current.pskhamxn` (`manv_nguoinhanmau`, `ngaynhanmau`, `diengiai`, `manv_xemxet`, `manv_lanhdaokhoa`, `mucchatluong`) và 5 tham số `current.system` (`xn.thongtinmau_morong`, `xn.mucchatluong`, `xn.manv_truongkhoa`, `xn.manv_nguoixemxet`, `xn.tieudenguoixemxet` — mặc định tắt `'0'`) qua SQL Admin `UpdateStruc` (PG 9.4+, đạt 15/15 DB ma trận 50.79 + `emr_omon`); cập nhật mẫu `XRptPhieuXetNghiem_TT32_Design` trong `current.xtrareports`.
  - Ảnh cập nhật cấu trúc (`UpdateStruc`): ![UpdateStruc ScriptSQL_YEUCAU1149_CD03](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1149/202612240850-media_1798102016203_175bfb73.png)
- 📕: Bật `xn.thongtinmau_morong = '1'` và `xn.sudungmauchuan = '9'`; vào `Laboratory` -> `Thực hiện xét nghiệm` (hoặc `FrmLaboratory` -> `Lấy mẫu` -> `Nhập kết quả`) -> nhập/chọn thông tin mẫu mở rộng CD-03 -> `Lưu` -> `Xem` / `Bệnh án điện tử` (`Prescription` `ShowKqXetNghiem` và Web EMR) để xem/ký số phiếu CD-03 đủ 3 vị trí (`SIGN`, `SIGN2`, `SIGN3`). Tài liệu đặc tả: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XETNGHIEM/Mo-ta-bo-sung-mau-kq-xn-cd03-yeucau-1149.md
  - Đối chiếu `FrmXetNghiem` (Tắt vs Bật CD-03, 0% PII): ![E2E FrmXetNghiem](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1149/202612240244-551_debug-image-laboratory-frmxetnghiem-cd03-tat-vs-bat.png)
  - Giao diện `FrmXetNghiem` cập nhật (Janus `panel1` dưới `dgLoaiXN`) & `XFrmChonNhanVienCD03` (0% PII): ![E2E FrmXetNghiem CD03 Janus](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612240357-559_debug-image-laboratory-frmxetnghiem-cd03-va-chon-nv-final.png)
  - Case 2 (`Không đạt` + lý do từ chối, tự resolve Mã NV & bảo toàn `XML03`, 0% PII): ![E2E FrmXetNghiem Khong dat](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612240425-560_capture_agent-frmlaboratory-ywk7_1798086320064.png)
  - Phiếu kết quả CD-03 (`XRptPhieuXetNghiem_TT32_Design` Đầu trang & Cuối trang 3 chữ ký, 0% PII): ![E2E Phieu CD-03](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1149/202612240244-552_debug-image-laboratory-phieu-cd03-dau-va-cuoi-trang.png)
  - Case 2.1 (`btnLayMau` `stt == 0`) & Case 3.3 (`Prescription` `ShowKqXetNghiem` CD-03, 0% PII): ![E2E Case 2.1 va Prescription CD-03](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1149/debug-image-cd03-laymau-va-prescription-xemkq.png)
  - Case 3.2 Hồi quy `xn.sudungmauchuan = 8` (`MS: 22/BV-02`) vs `1` (`MS: 17/BV-02`, 0% PII): ![E2E Hoi quy mau 8 vs 1](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1149/debug-image-laboratory-sudungmauchuan-8-vs-1.png)
  - Case 2.4 Web EMR local (`http://localhost:8442` qua `chu-ky-so` `127.0.0.1:18440`) & Case 2.1 (`btnLayMau`, 0% PII): ![E2E Web EMR local va Lay mau](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1149/debug-image-emr-web-local-va-laymau-cd03.png)

## [v.3.26.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612230-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[DH.XML4750]`, `[DH.ReportCLS]` Hỗ trợ xem/in phiếu kết quả xét nghiệm nhóm khác tách riêng theo `maloai` khi `xn.phieukhac` là `2`, `3`, `5` và giữ nguyên chế độ mẫu gộp khi `xn.phieukhac` là `0`, `1`, `4`.
- 🐛: `[DH.XML4750]`, `[DH.ReportCLS]` Sửa lỗi không xem/in được phiếu kết quả xét nghiệm (ví dụ `maloai='MD'`) khi `xn.sudungmauchuan='0'` và `xn.phieukhac='3'` làm `FrmRptPhieuXN` lọc cứng `cls.maloai = 'KH'` rồi tự đóng im lặng.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1149
- 📗: Zero-DDL (không thay đổi cấu trúc CSDL).
- 📕: Vào `Laboratory` -> `Thực hiện xét nghiệm` -> chọn bệnh nhân -> bấm `Xem` (hoặc `Prescription` -> `Tra cứu lịch sử bệnh nhân` -> `Xem kết quả XN`) để mở đúng phiếu kết quả theo `maloai` (`RptPhieuMienDichA4` cho `MD` khi tách, hoặc 1 phiếu `PhieuXetNghiemKhac` duy nhất khi gộp). Tài liệu mô tả: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XETNGHIEM/Mo-ta-sua-loi-phieu-kq-xet-nghiem-maloai-khac.md
  - Đối chiếu E2E Trước/Sau (Case 1 & Case 2): ![E2E Before/After Case 1 & Case 2](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1149/202612230225-241_loi_1149_before_after_case1_case2.png)
  - Hồi quy Đa DB, Đa đối tượng & Đa phân hệ (Case 3 — 0% PII): ![E2E Regression Multi-DB Multi-Object](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1149/202612230355-258_loi_1149_regression_multi_db_object_module.png)

## [v.3.26.1222.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612221-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành lại `DH.Laboratory.exe` đồng bộ `OTH.Entity.v.1.26.1222.3`, `HosPre.DataAccess.v.1.26.1222.0`, `Hospital.v.3.26.1222.0`, `DH.XML4750.v.1.26.1222.0`, `XtraRPT.v.3.26.1222.1`, `Utilities.v.1.26.1222.0`, `Utilities.Executable.v.1.26.1222.1`: hoàn thiện ký số XtraReport XN TT32/ngoài TT32 & Sinh thiết (`ST_LAYMAU` `25/BV-02`, `ST_KQ`), đồng bộ Menu `#194` & `AutoSignOnSave` cho `FrmXetNghiem` và `FrmSinhThiet`.
- 🐛: Đóng gói lại sau khi sửa lỗi CI/CD build `XtraRPT.dll` đồng bộ cùng `OTH.Entity.dll` (`1.26.1222.3`); **Ghi chú 3 mẫu TT32 chưa bổ sung:** `18/BV-02`, `20/BV-02`, `26/BV-02`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/210
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/194
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/206
- 📗: Zero-DDL 100% (`current.coderun` `print_sign_unified_option`, `current.uuid_state`).
- 📕: Đối soát E2E Web EMR `/kho` (`23/23` phiếu CLS): ![e2e-kho-sinhthiet](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612220152-final_step_397.png)

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật phân hệ Xét nghiệm (`DH.Laboratory.exe`) đồng bộ `Utilities.v.1.26.1222.0`, `Utilities.Executable.v.1.26.1222.1`, `XtraRPT`, `DH.XML4750`, `OTH.Entity`, `HosPre.DataAccess`, `Hospital`: hoàn thiện ký số XtraReport XN TT32/ngoài TT32 & Sinh thiết (`ST_LAYMAU` `25/BV-02`, `ST_KQ`), đồng bộ Menu `#194` & `AutoSignOnSave` cho `FrmXetNghiem` và `FrmSinhThiet`.
- 🐛: Sửa lỗi `dmcls.chidinh IS NULL`, sửa phân nhánh `loaixn == "VS1"` / `NT/ND/CM/MD/ST` / XN chung, sửa `ResolveSinhThietManv` quy đổi `manv` cho ký số Sinh thiết, và sửa lỗi `FrmSinhThiet` tự đóng sau `btnLuu` khi `AutoSignOnSave = false`. **Ghi chú 3 mẫu TT32 chưa bổ sung:** `18/BV-02`, `20/BV-02`, `26/BV-02`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/210
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/194
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/206
- 📗: Zero-DDL 100% (`current.coderun` `print_sign_unified_option`, `current.uuid_state`).
- 📕: Đối soát E2E Web EMR `/kho` (`23/23` phiếu CLS, gồm 13 XN + 2 Sinh thiết `emr_phieu` `#268/#269` & `emr_trinhky` `#422/#423`): ![e2e-kho-sinhthiet](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612220152-final_step_397.png)

## [v.3.26.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1218.0` (hỗ trợ Viettel MySign theo đơn vị `#64647`, mở đồng bộ ký PDF cho VNPT SmartCA `loai = 3`, cache CTS tổ chức XML4750).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản cập nhật `YEUCAU#1111#64746`.
- ☑: [hdhiswork/YEUCAU#1111#64746](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1111#issuecomment-64746 (hdhiswork/YEUCAU#1111)) | [PR #696](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/696)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: [Tích hợp chữ ký số VNPT SmartCA & đa nhà cung cấp CKS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md).

## [v.3.26.1217.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1217.2` và `XtraRPT.v.3.26.1217.2` (chặn cứng trùng CTS ký XML BHXH `xml = 1`, bổ sung `ORDER BY` xác định, và thông báo tường minh khi ký PDF với tài khoản gắn cờ `xml = 1`).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản vá hậu kiểm toán `TOLAPTRINH#201#issuecomment-64681`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/201#issuecomment-64681 (hdhiswork/TOLAPTRINH#201)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-201-chan-trung-cts-xml-va-cboloai.md

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Dồn nhật ký **Đợt 2 (`TOLAPTRINH#205` — A8, A9, A12)** cho phân hệ Xét nghiệm (`DH.Laboratory.exe`, phụ thuộc `DH.XML4750`, `DH.ReportCLS`, `Utilities.Executable`): nâng cấp lấy mẫu (`FrmDanhSach`) đếm lùi RAM `0 query/s` tự lấy mẫu **0-click**, và lưu kết quả (`FrmXetNghiem`, `FrmDOM`, `FrmSinhThiet`, `FrmXetNghiemUngThuTeBaoTuCung`) gom `MAX(MocHopLeTiepTheo)` nhiều dịch vụ XN vào **1 popup duy nhất** với chế độ 1-click giờ cố định.
- 🐛: Triệt tiêu N+1 SQL trong vòng lặp `foreach` của `FrmXetNghiem` (chỉ 5 truy vấn cho 3 dịch vụ XN khi kiểm tra lưu).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/205 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/667
- 📗: Zero-DDL 100%; build Release `DH.Laboratory.exe` 0 lỗi. Xem đặc tả Đợt 2: [Mo-ta-tolaptrinh-205-cai-thien-ux-dem-lui-thoi-gian-toi-thieu-dot2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/Mo-ta-tolaptrinh-205-cai-thien-ux-dem-lui-thoi-gian-toi-thieu-dot2.md)
- 📕: Đã kiểm chứng E2E trên `DH.Laboratory.exe` thật tại PKĐK Phương Nam (`96148`) & nhóm KHÔNG HIỆN tại BV YHCT Cần Thơ (`92013`).
![A8 và A9 Xét nghiệm Trước vs Sau PKPN](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-205/202612170102-debug-image-laboratory-a8-a9-before-after-pkpn.png)
![Nhóm KHÔNG HIỆN BV YHCT Cần Thơ](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-205/202612170102-debug-image-laboratory-noshow-yhct.png)

## [v.3.26.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật phân hệ Xét nghiệm (`Laboratory.exe`) tích hợp `OTH.Entity v.1.26.1216.0`, `OTH.Adapter v.1.26.1216.0`, `OTH.XForms v.1.26.1216.0`, `XtraRPT v.3.26.1216.0` và `Utilities.Executable v.1.26.1216.0`: chuẩn hóa nhãn menu `"Ký số SoftDream"` → `"In - Ký số"` trên `FrmXetNghiem` và đồng bộ nền tảng In & Ký số Hợp nhất.
- 🐛: Khắc phục sót nhãn nhà cung cấp cũ trên menu nút ký số `FrmXetNghiem`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1122
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/194
- 📗: Zero-DDL 100% (không thay đổi cấu trúc CSDL).
- 📕: Thực hiện theo mô tả [NỀN TẢNG NÚT IN & KÝ SỐ HỢP NHẤT (ZERO-DDL) VÀ CHUẨN HÓA PHIẾU KẾT QUẢ CHỨC NĂNG HÔ HẤP TỰ THIẾT KẾ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-194-nen-tang-in-kyso-hop-nhat.md).

## [v.3.26.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp `DH.ChuKySo v.24.26.1213.1` & `XtraRPT v.3.26.1213.1` cho phân hệ Xét nghiệm (`Laboratory`), hỗ trợ ký số song song SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) với khung chữ ký 1:1 theo `XRLabel <<SIGN>>` (timeout `120s`).
- 🐛: Khắc phục lỗi hardcode `["loai"] = 0` trong luồng QT10 `kyTheoQuyTrinh` trên `XtraRPT` (đọc động `loai` từ `current.dmcts`), chuyển `MessageBox.Show` sang `XMsgBox` trên `DH.ChuKySo`, và đồng bộ bản vá `TOLAPTRINH#177` chống `read ECONNRESET` trên dịch vụ ký số.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104) | [hdhiswork/TOLAPTRINH#177](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/177) | [PR C# #575](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/575) | [PR NodeJS #11](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/11)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); dùng chung `cks.url = http://<server>:8440` và `current.dmcts` (`COALESCE(loai, 0)`). Thực hiện theo mô tả [Tích hợp chữ ký số Viettel MySign & tối ưu dịch vụ ký số chung](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1104-tich-hop-cks-viettel-mysign.md).
- 📕: Ký số Phiếu kết quả xét nghiệm qua `XFrmPdfSignVerification` ổn định với cả SoftDream và Viettel MySign.
![Ký số Phiếu KQXN thật bằng Viettel MySign trên XFrmPdfSignVerification](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-his-xfrmpdfsign-phieuthathis-viettel-live.png)

## [v.3.26.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32612130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp chữ ký số Viettel MySign (`loai = 1`) và hỗ trợ chạy song song đa nhà cung cấp (SoftDream `loai = 0` + Viettel MySign `loai = 1`) cho phân hệ Xét nghiệm (`Laboratory`, tích hợp `DH.ChuKySo v.24.26.1213.0` & `XtraRPT v.3.26.1213.0`).
- 🐛: Nâng timeout ký số lên `120s` và vẽ khung chữ ký Viettel 1:1 theo khung `XRLabel` `<<SIGN>>` trên phiếu kết quả xét nghiệm (không ảnh hưởng layout SoftDream cũ).
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104#issuecomment-60095 (hdhiswork/YEUCAU#1104)) | [PR C# #525](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/525) | [PR NodeJS #10](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/10)
- 📗: Không thay đổi cấu trúc CSDL; dùng chung `cks.url` và `current.dmcts` (`loai = 0` SoftDream, `loai = 1` Viettel MySign).
- 📕: Ký số Phiếu kết quả xét nghiệm qua `XFrmPdfSignVerification` với tài khoản Viettel MySign đã bật "Lưu phiên ký tự động".
  ![Ký số Phiếu KQXN thật bằng Viettel MySign trên XFrmPdfSignVerification](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-his-xfrmpdfsign-phieuthathis-viettel-live.png)

## [v.3.26.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung ánh xạ phieutruyenmau.ngay_xn vào mục "Hồi ... giờ ... ngày ... tháng ... năm ..." trên phiếu truyền máu khi xem/in từ FrmKetQuaTruyenMau.
- ☑: [hdhiswork/YEUCAU#1017](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1017)
- 📗: Utilities.Executable/Forms/Laboratory/FrmKetQuaTruyenMau.cs, DH.ReportCLS/KetQua/XN_Xtra/XtraPhieuTruyenMau_Design.Designer.cs
- 📕: Đồng bộ dữ liệu thời gian xét nghiệm trả kết quả lên mẫu in phiếu truyền máu.
- 🐛: Khắc phục 3 lỗi trên FrmKetQuaTruyenMau và trang in phiếu truyền máu: mở khóa nút tự thiết kế cho tài khoản admin khi fallback mẫu mặc định, bỏ mã nhân viên trước họ tên người làm xét nghiệm khi in, cân chỉnh đều dòng chấm nhận xét trên XtraPhieuTruyenMau_Design và khóa các control nhập liệu sau khi lưu kết quả.
- ☑: [hdhiswork/YEUCAU#1017](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1017)
- 📗: Utilities.Executable/Forms/Laboratory/FrmKetQuaTruyenMau.cs, DH.ReportCLS/KetQua/XN_Xtra/XtraPhieuTruyenMau_Design
- 📕: Đảm bảo quy trình trả kết quả, chỉnh sửa và xem/thiết kế phiếu truyền máu chuẩn xác.
- ✨: Bổ sung xác nhận thiết kế lại trang in phiếu truyền máu theo mẫu chuẩn ("Anh/Chị có muốn thiết kế lại trang in.?") cho tài khoản ClsDangNhap.Taikhoan có quyền admin và cơ chế fallback nạp mẫu mặc định khi chưa có thiết kế trong CSDL.
- 🐛: Khắc phục lỗi in phiếu truyền máu (Chưa có thiết kế trang in) khi tài khoản admin mở xem trước do nhầm lẫn tài khoản thực hiện; truyền đúng tài khoản đăng nhập từ FrmDanhSachMau sang FrmKetQuaTruyenMau.
- ☑: [hdhiswork/YEUCAU#1017](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1017)
- 📗: Sử dụng XtraRPT.XtraDesign.XRptDesignWithDefault cho quản trị viên thiết kế mẫu PhieuTruyenMau_Design và fallback nạp trực tiếp XtraPhieuTruyenMau_Design khi CSDL chưa có dữ liệu current.xtrareports.
- 📕: Kiểm tra quyền quản trị dựa trên tài khoản đăng nhập (ClsDangNhap.Taikhoan == "admin", QuyenAdmin, QuyenUserInAdminGroup) để hiển thị hộp thoại xác nhận thiết kế trang in.
- ✨: Tích hợp dữ liệu truyền máu LIS - HIS: mở rộng lấy y lệnh máu kho 'MU', hỗ trợ API Phần I và quản lý phiếu truyền máu tự thiết kế từ phân hệ Xét nghiệm.
- 🐛: Cập nhật đồng bộ các thư viện liên quan: DH.LIS, Utilities.Executable phục vụ trả kết quả và in phiếu truyền máu.
- ☑: [hdhiswork/YEUCAU#1017](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1017)
- 📗: Bổ sung bảng current.phieutruyenmau và liên kết trạng thái thực hiện với current.chidinhcls.
- 📕: Từ danh sách chỉ định máu (FrmDanhSachMau), kiểm tra ekip trực và mở FrmKetQuaTruyenMau xem, cập nhật kết quả và in phiếu truyền máu.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1017/debug-image-laboratory-frmdanhsachmau-nutphieutruyenmau.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1017/debug-image-laboratory-frmketquatruyenmau-nhaplieuphan1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1017/debug-image-laboratory-frmdanhsachmau-doimau-dathuchien.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1017/debug-image-laboratory-frmketquatruyenmau-xem-phieutruyenmau.jpg)

## [v.3.26.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mở rộng tham số hệ thống cks.ketquacls bổ sung giá trị 2 (tự động ký số khi lưu kết quả) trong diễn giải cấu hình hệ thống FrmMain2; tích hợp tự động ký số kết quả xét nghiệm từ FrmXetNghiem (Utilities.Executable) và HOSO.KqXetNghiem (DH.XML4750).
- 🐛: Khắc phục việc kỹ thuật viên xét nghiệm phải mở menu ngữ cảnh 'Ký số SoftDream' thủ công sau khi nhập và lưu kết quả xét nghiệm.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/990
- 📗: Cập nhật tài liệu đặc tả hệ thống [Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md).
- 📕: Cấu hình cks.ketquacls = 2 trên phân hệ Xét nghiệm tự động ký số kết quả xét nghiệm và giữ form mở để người dùng kiểm tra trước khi đóng.

## [v.3.26.1102.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32611020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [Utilities.Executable, Statistics -> Laboratory] Sửa lỗi chức năng lấy mẫu xét nghiệm cảnh báo sai các chỉ định cận lâm sàng có phát sinh chi phí chênh lệch nhưng đã thu tiền viện phí gộp (BV ĐK Số 10), đồng bộ ẩn nhóm trợ giúp Help khi DHHIS_BANQUYEN = 1.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1072
- 📗: Độc lập 100% CSDL PostgreSQL `an_so10_xn_29102026`.
- 📕: Bổ sung điều kiện kiểm tra `dathu = 0` khi lọc các dòng `chenhlech > 0 AND soctvpcl = ''` trong `CheckLayMau`, đảm bảo không phát sinh cảnh báo đóng tiền sai đối với bệnh nhân BHYT có chênh lệch đã thanh toán đầy đủ qua biên lai gộp `soctvp`.
- Thực hiện theo mô tả [Sửa lỗi Laboratory chức năng lấy mẫu CLS cảnh báo sai CLS đã thu tiền](../../Mo-ta-he-thong/XETNGHIEM/Mo-ta-sua-loi-laboratory-canh-bao-cls-da-thu-tien.md)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1072/debug-image-laboratory-frmdanhsach-laymau.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1072/debug-image-laboratory-frmmain-fullflow.png)
![](https://i.vgy.me/ji0OMu.png)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610090-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Laboratory khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ tiêu đề DH.HIS Laboratory trên tab Form Home và thanh trạng thái chứa logoDH
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1

## [v.3.26.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32610060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS Laboratory.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS Laboratory.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.0928.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609283-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609283-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609283-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung nút [Bỏ TV] trên danh sách bệnh nhân Xét nghiệm và Chẩn đoán hình ảnh; hỗ trợ nạp nhãn nút động từ cấu hình Monitor CLS (coderun monitor_cls_tv_option)
- 🐛: Sửa lỗi nút [Bỏ TV] bị ẩn do điều kiện cứng theo mã bệnh viện; sửa lỗi không chuyển trạng thái "Đang thực hiện" trên Monitor Tivi khi lấy mẫu/chẩn đoán; sửa lỗi trả kết quả 1 dịch vụ đã tự xóa bệnh nhân khỏi Tivi; sửa lỗi vỡ form trả kết quả CT Scanner (FrmChupCT) do lệch DPI
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd (trangthai, tong_cls, hoantat_cls), current.chidinhcls (dath), current.cauhinh_phong_cls
- 📕: 1. Tại FrmDanhSach (Lab & Diagnose): Luôn hiển thị nút [Bỏ TV] và nạp nhãn động từ cấu hình coderun; khi lấy mẫu đủ tất cả dịch vụ hoặc bấm Chẩn đoán/Gửi PACS tự động kích hoạt trạng thái "Đang thực hiện".
  2. Tại FrmXetNghiem, FrmChupCT, FrmXQuang, FrmSieuAmNoiSoi, FrmSieuAmTim*: Bổ sung kiểm tra đa dịch vụ CheckAndClearDanhSachKhiTraKQ khi lưu kết quả; chỉ xóa khỏi màn hình Tivi khi tất cả dịch vụ của bệnh nhân thuộc phòng đã có kết quả.
  3. Khôi phục AutoScaleDimensions chuẩn 6F, 13F cho FrmChupCT.Designer.cs, căn chỉnh lại toolbar và nút [Lưu].
  - Thực hiện theo mô tả [Cập nhật hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)
  ![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0928.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609282-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable & DH.BLLCLS, DH.DALCLS, HosPre.DataAccess] Bổ sung nút Bỏ TV trên giao diện Xét nghiệm và mở rộng hiển thị trên Chẩn đoán hình ảnh theo cauhinh_phong_cls; cập nhật trạng thái Đang thực hiện khi lấy mẫu đủ hoặc mở chẩn đoán/gửi PACS; kiểm tra hoàn tất toàn bộ dịch vụ của phòng trước khi xóa dòng trên Tivi
- 🐛: Khắc phục tình trạng mất dòng bệnh nhân trên Tivi khi mới trả 1 kết quả dù còn nhiều chỉ định tại phòng; bổ sung công cụ hủy Tivi khi bệnh nhân bỏ về
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd, current.chidinhcls
- 📕: Giao diện FrmDanhSach (XN & CĐHA), FrmXetNghiem, FrmSieuAmNoiSoi, FrmSieuAmTim, FrmSieuAmTim2, FrmSieuAmTim10, FrmSieuAmTim11; nạp text nút Bỏ TV động từ EMonitorClsOption (current.coderun code monitor_cls_tv_option)
- Thực hiện theo mô tả [Cập nhật việc hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)

![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0928.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609281-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Laboratory] Đồng bộ và build lại phân hệ Laboratory (DH.Laboratory.exe) nhận định chuẩn thứ tự số nguyên cố định của LoaiPhieuKySoEnum từ OTH.Entity và DH.XML4750 bản mới, khắc phục triệt để lỗi ký số EMR kết quả xét nghiệm bị lệch mã loại phiếu (fileDocTypeCode).
- 🐛: [Laboratory] Sửa lỗi phiếu kết quả xét nghiệm (Vi sinh, Nước tiểu, Huyết học, Sinh hóa...) khi ký số EMR bị gán nhầm mã phiếu tài liệu cấu hình (Vi sinh bị nhầm thành Nước tiểu EMR30003 do lệch enum index). Sau khi cập nhật, phiếu Vi sinh map chính xác mã cấu hình EMR_XN_VISINH = EMR30004.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/160
- 📗: CSDL emr_omon (TTYT KV Ô Môn) - bảng badt_dhs.signs, các key cấu hình EMR xét nghiệm trong file .env (EMR_XN_VISINH, EMR_XN_NUOCTIEU...).
- 📕: Vào Xét nghiệm -> Chọn bệnh nhân (MaBN: 2024041617, MaBA: 2025010898) -> Thực hiện xét nghiệm Vi sinh -> Bấm [BADT - Ký số EMR]: hệ thống ký số thành công và lưu vết vào badt_dhs.signs với đúng mã phiếu filedoctypecode = 'EMR30004'.
- Thực hiện theo mô tả [ĐỊNH CHUẨN THỨ TỰ LOAIPHIEUKYSOENUM KHẮC PHỤC SAI MÃ KÝ SỐ EMR](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/EMR/Mo-ta-Dinh-chuan-thu-tu-LoaiPhieuKySoEnum-khac-phuc-sai-ma-ky-so.md)
![](https://i.vgy.me/aNqAWt.png)

## [v.3.26.0928.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mẫu in phiếu trả kết quả xét nghiệm hỗ trợ bổ sung thông tin Đơn vị đo (`don_vi_do`, `dvt_donvido_dvt_dvt_emr`, `dvt_dvt_emr_donvido_dvt`) và Mã máy Bộ Y Tế (`mamay_byt`, `tenmay`) thông qua tầng in ấn `DH.XML4750`.
- 🐛: Khắc phục tình trạng phiếu xét nghiệm XtraReport chỉ hiển thị cột `dvt` mang chữ "Lần" và không có mã máy BYT khi đối soát kỹ thuật.
- ☑: [YEUCAU#937](https://i.dh-his.com/hdhiswork/YEUCAU/issues/937#issuecomment-44158 (hdhiswork/YEUCAU#937))
- 📗: Truy vấn SELECT từ `current.psmotaxn`, `current.dmcls`, và `current.dmmamay`.
- 📕: Form nhập kết quả `FrmXetNghiem` giữ nguyên không đổi, chỉ bổ sung dữ liệu ở tầng nạp DataTable in ấn XtraReport.

## [v.3.26.0911.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609110-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; nhận Resources/DH.ModuleClient.exe bản mới tự động qua syncModuleClientExe khi build DH.ModuleClientV2
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📕: Phân hệ luôn embed đúng bản DH.ModuleClient.exe mới nhất, thống nhất nguồn tải cập nhật remote/local
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.

## [v.3.26.0905.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609050-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.Laboratory & Statistics] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmLaboratory_Load` và tự động nạp `background_dh` qua `Utilities.Forms.FrmHome`, tự động đổi tiêu đề thành `DH.HIS Laboratory`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (expMain.Groups["help"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt05.workers.dev/i/01a06f05-279b-728d-ba2f-ef37c82d68cc)

## [v.3.26.0904.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609042-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Laboratory & Statistics] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmLaboratory_Load` và tự động nạp `background_dh` qua `Utilities.Forms.FrmHome`, tự động đổi tiêu đề thành `DH.HIS Laboratory`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (expMain.Groups["trogiup"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt13.workers.dev/i/01a06c7c-2ef8-72e3-ab1b-3fe98e5570c3)

## [v.3.26.0904.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609041-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory cải thiện tốc độ load danh sách bệnh nhân thực hiện xét nghiệm (BV Da liễu) #871

	+ Cập nhật: cải thiện tốc độ khi load danh sách bệnh nhận thực hiện xét nghiệm

		![](https://i.ibb.co/1JKKdQs7/Degbug-Laboratory-Duc-Zz3-M98-R.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/871

<<<<<<< HEAD

## [v.3.26.0904.0]()
- ✨: Yêu cầu - Laboratory cải thiện tốc độ load danh sách bệnh nhân thực hiện xét nghiệm (BV Da liễu) #871

	+ Cập nhật: cải thiện tốc độ khi load danh sách bệnh nhận thực hiện xét nghiệm

		![](https://i.ibb.co/1JKKdQs7/Degbug-Laboratory-Duc-Zz3-M98-R.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/871

=======

## [v.3.26.0903.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32609030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thực hiện theo mô tả [THAM_SO_HE_THONG
  /Hau-mota-them-thamso-cauhinh_phong_cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Hau-mota-them-thamso-cauhinh_phong_cls.md)
- ✨: Mở chức năng hiển thị hàng chờ Tivi Cận lâm sàng (optCLS) trên FrmMainV2 và FrmShow_OMon_CDHA, tự động khởi động FrmMainV2 khi bật tham số cauhinh_phong_cls = 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/903
  https://i.dh-his.com/hdhiswork/YEUCAU/issues/886
- 📗: Đọc dữ liệu hàng chờ gọi bệnh nhân từ current.pscls_lcd, nạp danh sách phòng từ current.cauhinhmay và current.dmphong_cls.
- 📕: Chạy Monitor.exe trên PC kết nối Tivi phòng CLS (Extend screen), chọn Cận lâm sàng -> Chọn phòng CLS -> Bấm [Hiển thị] để chiếu danh sách gọi bệnh nhân và video truyền thông.
  ![](https://images-worker.tlt36.workers.dev/i/01a06633-b4e8-7682-91b3-1965c27c14fa)
  ![](https://images-worker.tlt26.workers.dev/i/01a06630-e46b-788d-95bf-daa43345ddc0)
  ![](https://images-worker.tlt34.workers.dev/i/01a06638-20a8-7a50-a75c-cf82caa80003)
  ![](https://images-worker.tlt43.workers.dev/i/01a0663e-51a3-7023-a271-d9540ce0e432)
  ![](https://images-worker.tlt41.workers.dev/i/01a0663d-9378-7656-ae22-bcaa5f265be7)
  ![](https://images-worker.tlt44.workers.dev/i/01a06641-5b79-7e58-94ce-8fb5a6055414)

## [v.3.26.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Xét nghiệm chưa loại trừ ra CLS không thanh BHYT khi kiểm tra mã máy.
![](https://lh3.googleusercontent.com/pw/AP1GczNJNnUPPmalg2lQYgEjJYGXdrufiKzKy3A_sKwn5cjkwdAG2DHFmPA_jbF_Q5X5OEZjQmzwBVV9TJCV97xlaJosgeJ1jDdqkYP71Uq6i4btq-0-L2OE_qqBpEeeVoFAGW2hvQvSmOdlAw4OzyT-08hA=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/870#issuecomment-33162 (hdhiswork/YEUCAU#870)

## [v.3.26.0814.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register/Laboratory: Chưa hiển thị được CLS con với đối tượng người nước ngoài #966
![](https://i.vgy.me/vtEo7U.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/966

## [v.3.26.0813.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32608130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cảnh báo/chặn trùng mã máy thực hiện cận lâm sàng theo mô tả [THAM_SO_HE_THONG/Kiem-soat-trung-ma-may-thuc-hien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Kiem-soat-trung-ma-may-thuc-hien.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNr_n71RuIGsogh8_GvVbc_Fp9puVZLVfk4WyF0Nl8qpwNweAEsqyCYr742Y5SjAVFDa9mKopNYxR4IShC0qdO_eGqUdjP3LZa9y6-o8YUu4-KjRurDIAL8s9I77iQAlAuANED0vbLS8OTz1TG4kUG0=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/870#issuecomment-32585 (hdhiswork/YEUCAU#870)

## [v.3.26.0729.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory: Không in được kết quả XN có chữ ký số (PK Minh Quang) #945
![](https://i.vgy.me/Pbh284.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/945

## [v.3.26.0727.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607272-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607272-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607272-NasDHSolutions.json)</sup></sup></sub>
✨: Yêu cầu - Ẩn đi cột Tồn cuối tại form dự trù thuốc, VTYT #820
        - Laboratory:

		- Tham số: dutru.tonkho = 0

		Dự trù hóa chất:

		![](https://i.vgy.me/911jB3.png)

		Dự trù vật tư:

		![](https://i.vgy.me/5aY4p4.png)

		- Tham số: dutru.tonkho = 1

		Dự trù hóa chất:
		![](https://i.vgy.me/nuaTSu.png)

		Dự trù vật tư:
		![](https://i.vgy.me/pTlSio.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/820

## [v.3.26.0727.1]()
✨: Yêu cầu - Ẩn đi cột Tồn cuối tại form dự trù thuốc, VTYT #820
        - Laboratory:

		- Tham số: dutru.tonkho = 0

		Dự trù hóa chất:

		![](https://i.vgy.me/911jB3.png)

		Dự trù vật tư:

		![](https://i.vgy.me/5aY4p4.png)

		- Tham số: dutru.tonkho = 1

		Dự trù hóa chất:
		![](https://i.vgy.me/nuaTSu.png)

		Dự trù vật tư:
		![](https://i.vgy.me/pTlSio.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/820
<<<<<<< HEAD

## [v.3.26.0727.0]()
- ✨: Yêu cầu - Ẩn đi cột Tồn cuối tại form dự trù thuốc, VTYT #820
        - Laboratory:

		- Tham số: dutru.tonkho = 0

		Dự trù hóa chất:

		![](https://i.vgy.me/911jB3.png)

		Dự trù vật tư:

		![](https://i.vgy.me/5aY4p4.png)

		- Tham số: dutru.tonkho = 1

		Dự trù hóa chất:
		![](https://i.vgy.me/nuaTSu.png)

		Dự trù vật tư:
		![](https://i.vgy.me/pTlSio.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/820
=======

## [v.3.26.0723.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607232-NasDHSolutions.json)</sup></sup></sub>
- ✨:  cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨:  ***Bổ sung key theo Hợp đồng: `74167`.***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0723.1]()
- ✨:  cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨:  ***Bổ sung key theo Hợp đồng: `74167`.***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0723.0]()
- ✨:  cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨:  ***Bổ sung key theo Hợp đồng: `74167`.***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0714.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32607140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sử dụng UserControl `MaMayControl` cho phép chọn nhiều mã máy khi thực hiện xét nghiệm Sinh thiết/Tế bào tử cung/Đờm.
![](https://lh3.googleusercontent.com/pw/AP1GczMiqFvU956XSERYtSZKNeJtIvER8dVr7K84SiWdoCcnIUbbp4Eatuk3vSNKWokIultCHGGhBGvmIhl__o96QhOOx5ZRTJJXKwDwTLF4zVINqj4AO8iTyLxj_lLrrxPLiHqvBwMi6yQA86Lc06_ZJ24o=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNLiMEDGBn_B8CuDTZNJ_NUycKIx_SdiTQtKB8L_om7Bhd-Oh_KnnqViz3KUswi5N51FFp-1LnSCiLaA5I30UC_5_A9g6Wfjo9LI2OvqKD-E3ddY1T9SPELgo1MOYfS8j_PUxJcOpERR0woKr5BFXzC=w1653-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/706#issuecomment-30270

## [v.3.26.0707.1]()
- ✨: Yêu cầu - Ẩn đi cột Tồn cuối tại form dự trù thuốc, VTYT #820
        - Laboratory:

		- Tham số: dutru.tonkho = 0

		Dự trù hóa chất:

		![](https://i.vgy.me/911jB3.png)

		Dự trù vật tư:

		![](https://i.vgy.me/5aY4p4.png)

		- Tham số: dutru.tonkho = 1

		Dự trù hóa chất:
		![](https://i.vgy.me/nuaTSu.png)

		Dự trù vật tư:
		![](https://i.vgy.me/pTlSio.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/820
<<<<<<< HEAD

## [v.3.26.0707.0]()
- ✨: Yêu cầu - Ẩn đi cột Tồn cuối tại form dự trù thuốc, VTYT #820
        - Laboratory:

		- Tham số: dutru.tonkho = 0

		Dự trù hóa chất:

		![](https://i.vgy.me/911jB3.png)

		Dự trù vật tư:

		![](https://i.vgy.me/5aY4p4.png)

		- Tham số: dutru.tonkho = 1

		Dự trù hóa chất:
		![](https://i.vgy.me/nuaTSu.png)

		Dự trù vật tư:
		![](https://i.vgy.me/pTlSio.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/820
=======

## [v.3.26.0624.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606240-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cải tiến hàm `current.fn_check_sudung()` theo mô tả [Quan-tri-Admin/Danh-muc-Ma-may.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Danh-muc-Ma-may.md) áp dụng cho mã máy.
![](https://lh3.googleusercontent.com/pw/AP1GczPonavjg8MHiqTBuJKVFpdcv37LuYC-tIhgxvip1B2X1fUjN1epvmMvbz95xdtE2_JRG4-RtfWoR_Xm43XGGuFS5b4YY8x6JGcWs2Cov2cB3I6gFQ9uqgc_C-BQm7BPS2jszezHB68zSGHVxaMxc_v_=w1160-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29998

## [v.3.26.0618.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606181-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi load mã máy khi mở form nhập kết quả xét nghiệm
![](https://lh3.googleusercontent.com/pw/AP1GczNo-M1TflUO1oCOK6IAAAERTY4ll7aep3RWr3a5MLVQFLl70vf4aENB6AELFId4KZzzWNo5oBD3pTOjZ4v3iYMgWC6Wopcr_SuNwa91DfX-pGC825LlT3sBN-PtAuYryKqWp2fTJ6CsBt2zX1ZXesWP=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/893#issuecomment-29798
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29357

## [v.3.26.0618.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606180-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi không load được có xét nghiệm gửi nơi khác để trả kết quả khi tham số `xn.danhsachxn = 1`
![](https://lh3.googleusercontent.com/pw/AP1GczMB_jda8JOQViMyI60adMvKByDFXtUzYnX_PSFvLBU8aMv9ORedjtu1afpW1OeriD7GhtR67Rc5IGusKyclbnIz8JGvNsyjGOxZRiSshpSFABkqjedmz56Eg2Csv5bnsTGH8aEEl03hqZe25oO9KQwN=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/893#issuecomment-29641
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/555

## [v.3.26.0612.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32606120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Lấy danh mục mã máy theo mô tả [Quan-tri-Admin/Danh-muc-Ma-may.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Danh-muc-Ma-may.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOEFl61_bKyTdExnLjmYq1-3fq3LVIhIEGm_vOQU3eATB6a-V50kkzX1OooT7U7VnVTbJZRisSNowJcttmICx8qSLH2vhOFl3K4cjiwDMxS3AupF0zqMxXuPQPEAm-pQVyeI7Ezki3VSO_-SbYzDPnZ=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29357

## [v.3.26.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi:
	- Lỗi trả kết quả XN:
	![](https://lh3.googleusercontent.com/pw/AP1GczMMBRtUcpItym_96Mh9HGQoroxv2UVifcHQv5c_Z5luPnHgByZnNo-d0B59E-pkkj1yBkyAfNnXfLDQBzAxIJkCBq88W35StOwMSzxGNXpKgkzCTEoc0d2JTltg1k-zLwf2Ufa8VAvjITcXDFHs9UcR=w1654-h879-s-no-gm?authuser=0)
	- Các mẫu XN chuẩn riêng khi Tài khoản không có cấu hình ký số thì không hiện cảnh báo tài khoản nào không có cấu hình ký số và hiện trang in thường -> Có cảnh báo tài khoản nào mã+tên không có ký số, Hiện trang in ký số có chữ ký của những tài khoản có chữ ký số:
	![](https://lh3.googleusercontent.com/pw/AP1GczMEGrdwCP_tqodJIOtxJf32bNQjsn2SHZp7OTXkTTcHK6Pg0csOHPbbcws6Gth4lyzu0Fh-YQfn5_2ocvEhmaTyhXpdeGQkrF6IraKTmf6uP-IiQfUOJYAWw8Ck0pQn5-LHWvHcTAEbIx-j_sutqLwj=w1654-h879-s-no-gm?authuser=0)
	- Mẫu XN chung khi tài khoản không có chữ ký số thì có cảnh báo mã nhân viên không có chữ ký số và hiện trang in dang ký số -> Đề nghị thêm tên nhân viên sau mã nhân viên trên cảnh báo:
	![](https://lh3.googleusercontent.com/pw/AP1GczM0op5UdpUJbG2c_oIweHtZdHl-F1wFNJd70uibD6jBsIjm9frgl38YK4ua8SSDV8lCHF9g3PUXeK6wIs5uRiRYI7XDaGShYziYttX4Ow7qniRRfOrfV2MURU7N39SvC04NM-aZxjg6z1a7_nRIrBRK=w635-h150-s-no-gm?authuser=0)
	- Các Mẫu XN chuẩn riêng mất tiêu đề mẫu ở tất cả các mẫu:
	![](https://lh3.googleusercontent.com/pw/AP1GczOlIZi-nqdMImXf__FEzxUDiM8XMHfQbvpMNAXJEv6F8_4a-UHfu-Roxk1s94BA9Q0zsJfnDnPXY-pbcbxnLfumRbxVC6Z0zkOuhMpMkOUpBMQy54iG5H0W5h0Xzi7xOjD-8tNEaybUcROlq7xjM6vY=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/739#issuecomment-27888

## [v.3.26.0514.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605140-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi thao tác Lưu kết quả xét nghiệm.
![](https://lh3.googleusercontent.com/pw/AP1GczPV0qICjYNrD0bSuaL0YD5S6vet4HdLeDsrz7MA8odCypPKt7WV6gvoj8lbMe6SPccsaiFrRFthq-9l4M7SuRu_6E7iTHweRLaMXsu2YOmlLq_VoavF2fZDN8gEev6ZCWiUoolrZs2zbfmQcJ5i6BYc=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/767#issuecomment-27874

## [v.3.26.0513.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605131-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chặn khi lưu kết quả nếu không nhập mã máy thực hiện theo mô tả [Quan-tri-Admin/BO_SUNG_THONG_TIN_NHAP_MA_MAY_PTTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/BO_SUNG_THONG_TIN_NHAP_MA_MAY_PTTT.md)
![](https://lh3.googleusercontent.com/pw/AP1GczP_F1EdXKbBq2slVjF83WArMbyfLodYOYiZR3YCM0DWJTdK4owUhjVCoHJmpm74GqYifhmaVbPk1qR4qZfN-i0h5TNr4cT8RldaRsB-CoE2GMpUXA-Ge7T3V1N2zRfJhqo_zhF8FsnQwE9gPvgBvSb3=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/767#issuecomment-27664

## [v.3.26.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: 
	- Mẫu không chuẩn không in được chữ ký số bác sĩ đọc kết quả và Mẫu chuẩn tt32 không in được chữ ký số
	![](https://lh3.googleusercontent.com/pw/AP1GczPS-7VKIrBnOfBYCpAwpuljbvlgBGJNG_v_lB_G6xlG2-GCBxiLkc4goi6DYsToNzVacZykdtE6YDXnJi7duxsgXuiH2b6Rpm53ZNw7HrTatKQJvkZRp-RIXzQ_CUjIow9N2_okYNo5aAswGuFQBsVL=w1661-h879-s-no-gm?authuser=0)
	- Khi tài khoản chỉ định hoặc tài khoản đọc kết quả không có cấu hình chữ ký số thì phần mềm báo lỗi -> đề xuất hiện cảnh báo tài khoản chỉ đinh hoặc tài khoản đọc kết quả không có ký số và hiện trang in thiếu chữ ký số đó không hiện thông báo lỗi code:
	![](https://lh3.googleusercontent.com/pw/AP1GczNT1pHQjusRR_IHwm-PfQKuwLVS3Xto2-au2PvS90CEeA54vgLrBy9pvcY_9sY8gUvHaHj8YiHifZBkmohj6qsuhydWNxJKHoasWWKURyj0JqTu0SRnW859O8rbnkRRMrDHrymfRQFCfvfDZvlpnbCU=w1654-h879-s-no-gm?authuser=0)
	![](https://lh3.googleusercontent.com/pw/AP1GczOjlqNyrk0ODme-zQgkXPQbE3oswvbj73RzoTSFOjbzm6Cv406okPiv2_rC44KI_U_g6pNtQyrg4GCQGFumv2KIvfDQzAMGtypPzPpSE5YOWD6YrjyJj7tCP4Bixcse6Mg4us8i_LWVhdo8ZADGiF3g=w1668-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/739#issuecomment-27653

## [v.3.26.0508.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung kết quả CLS có thêm chữ ký số bác sĩ chỉ định khi hiển thị phiếu kết quả có ký số. Cập nhật thêm chức năng upload file PDF kết quả xét nghiệm.
	- Cấu hình mã nhân viên tại vùng chữ ký số của bác sĩ chỉ định: đưa para manv_chidinh vào vùng `<<SIGN:{{[Parameters.manv_chidinh]}}>>` như hình:
	![](https://lh3.googleusercontent.com/pw/AP1GczOYMQQ8k-YJW8OMBmsqu0SEb3v5n8Lcc1Awv3d1Ejbd4xmkWUKWaBlJJpFV253PZEac4vz8WyWq2nsoYrJQMT7Jwe_yi-HPEJy8LldiL_tdx2u_aYducfeTTS1-YkY3XWOzvxUK9Arc0NC4JQvVUipL=w1270-h879-s-no-gm?authuser=0)
	- Kết quả:
	![](https://lh3.googleusercontent.com/pw/AP1GczP6xDuSP-sS8A3b4bBXX-GPKDTIvSKDuKsWXwnfKD92Dkf30YCNXm_5XS0yeJe6xVpREYtVB6NQxfRQ9I6fd6V0rkkLv99lkRBNXow8tJmsP6I4zsPXWhKaz_Pq4YjiGijqzGr4BDeVEFrCfuc6OuSr=w661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/739#issuecomment-27369

## [v.3.26.0507.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605070-NasDHSolutions.json)</sup></sup></sub>


- ✨: Bổ sung kết quả CLS có thêm chữ ký số bác sĩ chỉ định khi hiển thị phiếu kết quả có ký số.
	- Cấu hình mã nhân viên tại vùng chữ ký số của bác sĩ chỉ định: đưa para manv_chidinh vào vùng `<<SIGN:{{[Parameters.manv_chidinh]}}>>` như hình:
	![](https://lh3.googleusercontent.com/pw/AP1GczOYMQQ8k-YJW8OMBmsqu0SEb3v5n8Lcc1Awv3d1Ejbd4xmkWUKWaBlJJpFV253PZEac4vz8WyWq2nsoYrJQMT7Jwe_yi-HPEJy8LldiL_tdx2u_aYducfeTTS1-YkY3XWOzvxUK9Arc0NC4JQvVUipL=w1270-h879-s-no-gm?authuser=0)
	- Kết quả:
	![](https://lh3.googleusercontent.com/pw/AP1GczP6xDuSP-sS8A3b4bBXX-GPKDTIvSKDuKsWXwnfKD92Dkf30YCNXm_5XS0yeJe6xVpREYtVB6NQxfRQ9I6fd6V0rkkLv99lkRBNXow8tJmsP6I4zsPXWhKaz_Pq4YjiGijqzGr4BDeVEFrCfuc6OuSr=w661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/739#issuecomment-27369

## [v.3.26.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32605050-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf lên hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- ☑: Nguyên nhân Token hết hạn, bổ sung hàm lấy token mới khi hết hạn.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604246-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604246-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604246-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604245-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604245-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604245-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604244-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604244-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604244-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604243-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604243-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604243-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604242-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604241-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604230-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32604090-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Fix lỗi Form giao diện chính hiển thị các nút bị che khuất.
![](https://lh3.googleusercontent.com/pw/AP1GczN3ovizx_4a7oRnj6DiS92W5pfHjPKIVj82znNOrsYu4p76o8-xLX78GaMugsiPjIXwk9NrUaDhxcDIDqSOJ4ZPYzWWXdSKgqkAzI0sGdsO85KS45tiLeYEzsmbRy9VeMOT1XybVukQhbfjqgxzdUJA=w1654-h879-s-no-gm?authuser=0)
Ngoài ra có thể sử dụng phím tắt F6 để ẩn/hiện cụm điều khiển gọi số.
![](https://lh3.googleusercontent.com/pw/AP1GczOota4WMBzg2ToMGWIaB7FtPHTQ0AmVj5A9JunGme9woxrGOrZqr1IVdTqkeUqCDbUX0NjN3Vm3pb1DjNangHy9FOuTBCL3t1TSWH_HHctC0tpoHLbYvOBVsjpl9KCEfaNs3hlKwXRsRkA2uWRlNK0d=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/810#issuecomment-25970

## [v.3.26.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603310-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory Sổ xét nghiệm ghi nhận sai BS đọc kết quả và tài khoản chỉ định
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/804

![](https://files.catbox.moe/13pbla.png)

## [v.3.26.0302.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603021-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory Thông tin tuổi và tên đối tượng bị mất khi chuyển CLS từ khám ngoại trú vào Bệnh án ngoại trú theo ngày
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/764

![](https://i.vgy.me/rZBpDN.png)

## [v.3.26.0302.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32603020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory Thông tin tuổi và tên đối tượng bị mất khi chuyển CLS từ khám ngoại trú vào Bệnh án ngoại trú theo ngày
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/764

![](https://i.vgy.me/rZBpDN.png)

## [v.3.26.0210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cải tiến tốc độ xuất báo cáo Sổ xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/670

![](https://i.vgy.me/D6j7UH.gif)
![](https://i.vgy.me/tVBqyz.gif)

## [v.3.26.0207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602070-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Không cảnh báo đóng tiền khi thực hiện cls không thanh bhyt.
![](https://lh3.googleusercontent.com/pw/AP1GczNfMal0vE0hITkFl4un3DVzsMPNhqk5Q2CQsd8joc6fnFhRskD615Gk8at1rsT3scAosuwbdi3HlqPuvv_r5hj2vbVJDfrYSVGLGPhc31pNsenGPQDGoT0Q1a39bM7XqNg2ftbIsS7vkaU0wMIdWKqM=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/738

## [v.3.26.0205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu phiếu kết quả tự thiết kế parameters dvtuoi, ngaysinh chưa load được nội dung.
![](https://lh3.googleusercontent.com/pw/AP1GczPw_8tNL23yAUeY4Wz2wIR0i7lrtn5Hjw5Y_JG913tsJK1SnFvE_MOBkKKwMJmueMs8DBuNXQYKX9X_Ga0QsoDNGKqplcwXciWfnOtNat0M7HQIrBBetP3jEpjTe7V7V_47c5vPetPov75rr1ZJ0JTK=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/732

## [v.3.26.0203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory Bổ sung cột lọc theo tài khoản chỉ định cận lâm sàng trên Sổ xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/670
- 📕: Lấy thêm thông tin tài khoản chỉ định để thể hiện lên lưới cho Sổ xét nghiệm
- 📕: Bổ sung điều kiện cải thiện tốc độ xuất báo cáo Sổ xét nghiệm ĐKTP CT

![](https://files.catbox.moe/6wrjbk.png)

## [v.3.26.0202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32602020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin bổ sung chức năng Ngưng sủ dụng chữ ký số và thêm nút Xóa Chữ ký số
- Cập nhật lại chức năng ký số, khi kiểm tra chứng thư số, chỉ kiểm tra chứng thư số có `current.dmcts.xoa = 0`
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuc-nang-ngung-su-dung-chu-ky-so.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/657

## [v.3.26.0114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601141-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi 
*. Cấu hình nước dịch: Nút đóng bị ẩn:
![](https://lh3.googleusercontent.com/pw/AP1GczOXUajh3Js-MZkErUcssa2gfTpqaoiRJojMCcutfCV6MF4wU0f1rFMToaXwIUJKzPy5Wd7ZU-xNxVQBJ1tIc2S0Y2ouFfUzu7l6WTDTDSXwBx7wzhcSZLNgVfJRPhIJ5fdzs1JJJv1yY2o49S9bOIN5=w1312-h872-s-no-gm?authuser=0)
*. Form thực hiện xét nghiệm sinh thiết: Khi lần đầu bấm vào form thực hiện sinh thiết thì có báo lỗi:
![](https://lh3.googleusercontent.com/pw/AP1GczOt3WK2RWX1iWv4qHf-MMgfEOYwQkV28Cv3tyyLmgewZXR8Ddurqj_ftD2oxaBWPWf8sf4MUpB6XDRkLeQJa-rFNMFQxKhedtQiQWUx5nnoix90c_fuvQLHad3G5Pax3zD2C2FwFN_alosm8_q3e8yX=w1231-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMaVVWpmPOvl53bcQhY7g9kikiqyKlkXoM_gcnQJ1KuBsJklgiVHZs1EulyLcON20SKJyBiJ3ERLGqi6DAVWIgyLmfJaEOXTmn2G4VhmRoewUfmG2fXmYFUJMywENG7T7E8Nztfi_P8UnlqGfErRhmb=w679-h879-s-no-gm?authuser=0)
*. Xuất điều về: Khi click vào nút Xuất điều về có lỗi:
![](https://lh3.googleusercontent.com/pw/AP1GczNh7zsPvGpGRa0lJJDWj3em0rfC7UACv2-XCO8HGrBIStzcwhbFXZw3V9euHuMKRflS0oHvGw2G6qQZ6gEsv3mEPyn9sTTq6k3JGRd6RzaBJazow_GrPxdvlpjL5clnN50gr3HeXXC_78lb0Rf3RrbC=w1293-h872-s-no-gm?authuser=0)
*. Định nghĩa danh mục: Có dư một dấu cách trong chữ nghĩ a: đây là font `Microsoft Sans Serif`, font mặc định của Windows nó hiển thị chữ `ĩ` hơi giãn tí, chứ `không phải dư dấu cách`.
*. Báo cáo: Sổ XN tế bào ngoại vi: Không có dữ liệu:
Nguyên nhân: do cấu hình mã xét nghiệm không đúng/không có trong danh mục: Nên sổ không load được dữ liệu.
![](https://lh3.googleusercontent.com/pw/AP1GczPLwRYsMecg6MyDeKaERTa1DyOFIr6F3YNDhWSRCTKbMUCCYog1zRpak-fEsoZnOCWsXBcvJTWwO_DZXHiUj2tEvNBPKzz7k1_UOhHi-ySD0bFbFkAprbu9pIMyCiKprmlHKykP5WnG67lkpMVhwcPy=w1509-h879-s-no-gm?authuser=0)
*. Lỗi khi đăng nhập (dữ liệu emr_dktp):
![](https://lh3.googleusercontent.com/pw/AP1GczMpDCIpCtqfjx8a-vWmylV5LKVz7kAEcAqEQ5lLOwsAuji5FmnSNGAyYEHPKRqcauZBO2iADQtvxSJ6Iaj0nG3c96WMCclUb2P-JuaCVgJaFzoCpRVqWkefBS5nUDYtnfJ0rraoT9GMPnGTvY1Kg-Xv=w1206-h872-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/101

## [v.3.26.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory : bệnh nhân đối tượng Thu phí đã đóng tiền nhưng khi bấm nút Lấy mẫu báo Bệnh nhân chưa đóng tiền
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/691
- 📕: Sai do cộng chi phí lại cho đối tượng thu phí hoặc KSK tại hàm FrmDanhSach.CheckLayMau

![](https://files.catbox.moe/bfp3bb.png)

## [v.3.26.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng cập nhật: `Không sử dụng SELECT *`
*. Các chức năng:
   + Các form Cấu hình xét nghiệm.
   + Form danh sách xét nghiệm: thực hiện, lấy mẫu, bỏ lấy mẫu.
   + Form thực hiện xét nghiệm.
   + Form thực hiện xét nghiệm sinh thiết.
   + Form thực hiện xét nghiệm tế bào tử cung.
   + Form thực hiện xét nghiệm Covid19.
   + Form thực hiện xét nghiệm đờm.
   + Các form tại menu quản lý kho xét nghiệm.

*. Báo cáo:
   + Sổ XN tế bào ngoại vi
   + Sổ XN Vi sinh
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/101

## [v.3.26.0106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601060-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28

- Sử dụng chức năng xem kết quả online và huỷ kết quả theo option bổ sung

![](https://i.vgy.me/rM52ld.png)

## [v.3.26.0103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32601030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Xuất Excel theo lưới bị ký tự lỗi của XML 
- ![](https://images-worker.tlt14.workers.dev/i/019b82f9-94fb-7cd7-8a81-ac47fcdc2e7a)
![](https://images-worker.tlt15.workers.dev/i/019b82f9-76eb-7aa6-a748-06a4bbb34173)

## [v.3.25.1218.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512181-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Gọi xoá pdf kết quả khi huỷ kết quả Xét nghiệm, bổ sung thông báo để xác nhận huỷ kết quả - Build lại lấy toàn bộ dll mới

![](https://i.vgy.me/WuphWy.png)

## [v.3.25.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512180-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Gọi xoá pdf kết quả khi huỷ kết quả CDHA, bổ sung thông báo để xác nhận huỷ kết quả rebuild

![](https://i.vgy.me/WuphWy.png)

## [v.3.25.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory nhập kết quả đối với cls không check thực hiện (BV Cái Răng)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/555

- 📗: Cập nhật cấu trúc thêm tham số theo mô tả [DANH_SACH_XET_NGHIEM_THUC_HIEN.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XETNGHIEM/DANH_SACH_XET_NGHIEM_THUC_HIEN.md)
- 📕: Chỉnh lại điều kiện khi lấy danh sách xét nghiệm lên Form danh sách dựa vào tham số xn.danhsachxn

![](https://files.catbox.moe/52gxdg.png)

![](https://files.catbox.moe/o86xf7.png)

![](https://files.catbox.moe/4idad2.png)

## [v.3.25.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512090-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Gọi xoá pdf kết quả khi huỷ kết quả CDHA, bổ sung thông báo để xác nhận huỷ kết quả

![](https://files.catbox.moe/nup1b1.png)

## [v.3.25.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory: BV Tam Nông: Không hủy được kết quả xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/650

![](https://files.catbox.moe/mj6woh.gif)

## [v.3.25.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512020-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Điều chỉnh sinh ra UUID bệnh nhân để gán vào QRCode xem kết quả CLS online không dựa vào ngaykcb

![](https://files.catbox.moe/5olho4.png)

## [v.3.25.1201.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512012-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512012-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512012-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Không hiển thị tên BS đọc KQ trên phiếu kết quả XN
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/645

![](https://files.catbox.moe/7ejqlu.png)

## [v.3.25.1201.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512011-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Không hiển thị tên BS đọc KQ trên phiếu kết quả XN
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/645

![](https://files.catbox.moe/7ejqlu.png)

## [v.3.25.1201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32512010-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Bổ sung QRCode xem kết quả CLS Online lên phiếu lấy mẫu

![](https://files.catbox.moe/l3s1uz.png)

---

- ✨: Yêu cầu - Laboratory Mẫu kết quả xét nghiệm tự thiết kế in theo tên chỉ số xét nghiệm (BV Thạnh Trị)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/584

- 📕: Bổ sung para tenchiso và tencls_uutien_tenchiso lên design mẫu kết quả Xét nghiệm

![](https://files.catbox.moe/qhqz9v.png)
![](https://files.catbox.moe/v0bbww.png)

## [v.3.25.1128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511281-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Build lại file cài đặt 

![](https://files.catbox.moe/yfljvo.png)


- 🐛: Lỗi - Laboratory: Form xét nghiệm chưa hiển thị nút BADT - Hủy ký số
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/643

![](https://files.catbox.moe/raynzs.png)

## [v.3.25.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511280-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Xử lý lại khi cấp QRCode xem kết quả online

![](https://files.catbox.moe/skvfg2.png)

## [v.3.25.1127.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511271-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Thay đổi xử lý metadata cho file PDF

## [v.3.25.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511270-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Tạo QRCode để quét xem kết quả xét nghiệm WEB

![](https://files.catbox.moe/y3n5n1.gif)
![](https://files.catbox.moe/0liub8.png)
![](https://files.catbox.moe/wr8zm4.png)

## [v.3.25.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511260-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28

- Thêm QRCode cho phiếu kết quả xét nghiệm để View kết quả web
- Lưu trữ file kết quả dạng pdf 

![](https://files.catbox.moe/b2p7jt.png)

## [v.3.25.1124.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511241-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory Bổ sung para đối với mẫu kết quả KSK Hợp đồng (BV Cái răng)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/577
- 📕: Bổ sung 4 para mới vào design phiếu kết quả Xét nghiệm

![](https://files.catbox.moe/3q0kei.png)

![](https://files.catbox.moe/vsg744.png)

## [v.3.25.1124.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory phục hồi lại một số chức năng cơ bản của thao tác như bản cũ trước đó (năm 2024)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/571

![](https://files.catbox.moe/f3kibe.png)

![](https://files.catbox.moe/sllhqt.gif)

## [v.3.25.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Điều chỉnh cột bang3.ngay_kq theo mô tả XML4750.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi kết quả xét nghiệm không lấy được ngày kết quả.
![](https://lh3.googleusercontent.com/pw/AP1GczMpGk5h7sSS6hopicouPtsW-qI0-74sKuTuu2sXOXJUAoSVaAAzYDCJy6RWyYjSMrvM7CLFaFCURjNzaHA70xXwHiH5own_BRRUVocZ16PckosXD9Q_BnjbDRoOlGvpLDdQYmPliIwRnUF9h-rnPmXx=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix phát sinh lỗi khi xem kết quả nếu tham số khác 8|9
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/626

![](https://files.catbox.moe/1rqxmq.png)

## [v.3.25.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không ký số được SoftDream
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/560

![](https://files.catbox.moe/cbz8p5.gif)

## [v.3.25.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Tài khoản không cấu hình ký số SoftDream vào xem kết quả xét nghiệm bác sĩ khác không view được kết quả
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/560

![](https://files.catbox.moe/ze9j2z.png)

![](https://files.catbox.moe/35a6sv.png)

![](https://files.catbox.moe/uje9gu.png)

## [v.3.25.1112.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511122-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không ký số được SoftDeam 
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/560

![](https://files.catbox.moe/vz6nhy.png)

- 🐛: Fix sai logic kiểm tra số phút tối thiểu gây ra lỗi vẫn lấy mẫu được khi tham số xn.canhbaovuotthoigian = 0
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/562

![](https://files.catbox.moe/pt9yr1.gif)

## [v.3.25.1112.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511121-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory: Thao tác Lấy mẫu bắt theo tham số xn.sophuttoithieu
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/562
- 📕: Bổ sung kiểm tra thêm số phút tối thiểu theo tham số bằng cách lấy ngày chỉ định lớn nhất của các xét nghiệm chọn lấy mẫu để kiểm tra với thời gian hiện tại của hệ thống.
- 📕: Khi không hợp lệ thì sẽ Chặn hoặc Cảnh báo theo tham số xn.canhbaovuotthoigian

![](https://files.catbox.moe/1ebewi.png)
![](https://files.catbox.moe/dr2wuv.png)

## [v.3.25.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Không copy ID khi click Lấy mẫu như bản cũ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/560

![](https://files.catbox.moe/a56zne.gif)

## [v.3.25.1111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory: Hiển thị màu danh sách bệnh nhân xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/559
- 📕: Bổ sung thêm thông tin dath để thay đổi trạng thái màu của danh sách bệnh nhân xét nghiệm trên Labor

![](https://files.catbox.moe/e31as0.png)

## [v.3.25.1107.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory: Giao diện hiển thị danh sách các chỉ định xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/556

![](https://files.catbox.moe/fjqmth.png)

## [v.3.25.1107.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory: Giao diện hiển thị danh sách các chỉ định xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/556
- 📕: Điều chỉnh giao diện danh sách xét nghiệm phù hợp với màn hình độ phân giải thấp

![](https://files.catbox.moe/54he1y.gif)

## [v.3.25.1105.2]()
- ✨: Rà soát cách kiểm soát hạn triển khai các phân hệ Diagnose, Laboratory

## [v.3.25.1105.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật key theo private code: `leddia_release` `ledlabo_release` `dieuphoilabo_release`

## [v.3.25.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32511050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật key theo private code
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-sidekick-2025-11-05-09h11p52.568.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-sidekick-2025-11-05-09h11p45.051.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-explorer-2025-11-05-09h11p36.230.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-explorer-2025-11-05-09h06p52.685.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-explorer-2025-11-05-09h06p22.830.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-explorer-2025-11-05-08h09p43.535.png)

## [v.3.25.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory: tham số xn.sudungmauchuan=8 Hỗ trợ phiếu kết quả gom tất cả các Xét nghiệm trên cùng một phiếu và nhóm theo loại cls
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/463

- 📗: Bổ sung cấu trúc theo mô tả
- 📗: Mô tả : [CAU_HINH_PHIEUYC_PHIEUKQ_THEO_MA_LOAI_CLS.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/CAU_HINH_PHIEUYC_PHIEUKQ_THEO_MA_LOAI_CLS.md)

![](https://files.catbox.moe/w5wgu7.png)

![](https://files.catbox.moe/tbec6b.png)

## [v.3.25.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh ngày kết quả trên các sổ kết quả khớp với ngày kết quả của xuất XML4750/XML3176.
![](https://lh3.googleusercontent.com/pw/AP1GczMvA6w08ZHlAvFlO55X9cCsnkEXgDVHe900SigD91zK0OgRGD8O3_u9eTtkQkHOckBmKhRD50XpXIWloYDM7uY-10t8vWBMlGGBA7gdE6wdMT0a8gYCTF6OvWUj6ciQaxkoHmiiO6OYyPWN01C1UZXc=w1573-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPG3LsHpnCJWI4mZJYH2ep6kK9KL2L-zCxExNg1LW6vqI4RztuHcdh6MatjcD-Il-9emx-z3YQ6UCxRuC8YJfxLT56s-9w3upAQB4778BN2ppzF8cE9lAMigtoevcpIJDAg4DhjwBHbV8dsr2b7jjZc=w1584-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/68

## [v.3.25.1023.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory không ký số được phiếu Kết quả xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/584

- Thể hiện ký số bằng Form Preview
![](https://files.catbox.moe/ae6f7r.png)

## [v.3.25.1022.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510222-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Laboratory Bảng kê xét nghiệm không hiển thị macls - tên cận lâm sàng, tên cls phụ (Ghi chú) - LOI - dh-issue- #583
- 🐛:  ***Chỉnh lỗi không tenclsphu lúc chỉ định trong phần bảng kê cls.*** 
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-22-14h07p15.962.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/583#issuecomment-17391

## [v.3.25.1022.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không ký số khi Xem kết quả xét nghiệm theo tham số xn.sudungmauchuan = 8 
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/584

![](https://files.catbox.moe/ei6gjf.png)

## [v.3.25.1022.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510220-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Laboratory Bảng kê xét nghiệm không hiển thị macls - tên cận lâm sàng, tên cls phụ (Ghi chú) - LOI - dh-issue- #583
- 🐛:  ***Chỉnh lỗi không in được bảng kê.*** 
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-22-11h09p40.466.png)
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-22-10h56p45.061.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/583#issuecomment-17391

## [v.3.25.1020.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không ký số mẫu kết quả miễn dịch
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

- Đã bổ sung ký số cho mã loại MD = OTH.Entity.Enum.LoaiPhieuKySoEnum.EMR_XN_MIENDICH
![](https://files.catbox.moe/fhabmp.png)

## [v.3.25.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory: Hiển thị sai tiêu đề loại xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/578

- Lấy đúng tên theo mã loại cho phiếu kết quả Xét nghiệm chung

![](https://files.catbox.moe/ep3l6j.gif)

## [v.3.25.1003.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510031-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không cho xem trước phiếu kết quả Cồn
- 🐛: Fix chỉ in kết quả các Xét nghiệm đang chọn
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

![](https://i.vgy.me/OuPoVt.gif)

## [v.3.25.1003.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32510030-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hiển thị sai giới tính tại form Chỉ số độ thanh thải cầu thận (GFR).
![](https://lh3.googleusercontent.com/pw/AP1GczOZNTneQomEWMM2OctQ9Z-STZGf5LvX7eceAjGpDWwP7VWxTaDJ4ggWzF6S57-65B50iGoCZarqOoE3duDu6-WAi6DAmES1UxATZ-r8s2GtK-o3Q4oQEu3ULVAqqqGJDe6z97g-fU52MJd6K0wlRFhG=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/540

## [v.3.25.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng ngưng sử dụng mã máy thực hiện cls (BV Thanh Bình)
- ✨: Khi load danh sách máy thực hiện CLS thêm điều kiện xoa = 0.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/448

## [v.3.25.0924.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509241-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Ô Môn: Báo cáo chi tiết lượt chỉ định theo XN báo CLS XN đờm chưa thực hiện không xem được kết quả #521
	- Cập nhật: fix còn hiển thị thông báo chưa có kết quả
		![](https://i.vgy.me/ZXogIw.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/521
<<<<<<< HEAD

## [v.3.25.0924.0]()
- 🐛: Lỗi - BV Ô Môn: Báo cáo chi tiết lượt chỉ định theo XN báo CLS XN đờm chưa thực hiện không xem được kết quả #521
	- Cập nhật: fix còn hiển thị thông báo chưa có kết quả
		![](https://i.vgy.me/ZXogIw.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/521

=======

## [v.3.25.0923.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory: Không load được kết quả XN từ LIS LabConn
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/531

![](https://i.vgy.me/siJtfm.gif)

## [v.3.25.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Ô Môn: Báo cáo chi tiết lượt chỉ định theo XN báo CLS XN đờm chưa thực hiện không xem được kết quả #521
	- Cập nhật:
		![](https://i.vgy.me/DeBifi.png)

	- 🐛: Lỗi - Laboratory: Không thực hiện được CLS miễn giảm 100% #515
	- Cập nhật:
		![](https://i.vgy.me/qfycfQ.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/521
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/515

## [v.3.25.0919.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509192-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509192-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509192-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- ✨: Fix lỗi - khi in ký số EMR thì lable ##{S1}##,##{S2}## đổi sang màu trắng nhưng khi in thường thì vẫn là màu đen
![](https://i.vgy.me/DFRtqy.gif)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0919.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509191-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix truyền sai request.UserCode khi gọi ký số tại HOSO.BADTKyso.KySoEMR gây ra lỗi khi huỷ ký số
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/27

![](https://i.vgy.me/tSvtAO.png)

## [v.3.25.0919.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không xem kết quả được với Xét nghiệm Vi sinh
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/27

![](https://i.vgy.me/S9GbXz.png)

## [v.3.25.0917.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509173-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509173-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509173-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thử nghiệm ký số kết quả Xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

![](https://i.vgy.me/qWfer2.png)

## [v.3.25.0917.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509172-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- ✨: Thêm thông báo khi không tìm thấy loại phiếu
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0917.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Labolatory: Bổ sung lại check lọc những BN đã XN. #441
	- Cập nhật: 
		- Chọn tất cả
		![](https://i.vgy.me/W6tcyW.png)

		- Có ít nhất 1 XN đã lấy mẫu
		![](https://i.vgy.me/rRqZap.png)

		- Có ít nhất 1 XN chưa thực hiện
		![](https://i.vgy.me/tQOfWO.png)

		- Tất cả các XN đã thực hiện
		![](https://i.vgy.me/bUm5FB.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/441
<<<<<<< HEAD

## [v.3.25.0917.0]()
- ✨: Yêu cầu - Labolatory: Bổ sung lại check lọc những BN đã XN. #441
	- Cập nhật: 
		- Chọn tất cả
		![](https://i.vgy.me/W6tcyW.png)

		- Có ít nhất 1 XN đã lấy mẫu
		![](https://i.vgy.me/rRqZap.png)

		- Có ít nhất 1 XN chưa thực hiện
		![](https://i.vgy.me/tQOfWO.png)

		- Tất cả các XN đã thực hiện
		![](https://i.vgy.me/bUm5FB.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/441
=======

## [v.3.25.0916.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix sai điều kiện ký số EMR gây ra lỗi không Preview được kết quả Xét nghiệm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Fix lỗi không Preview kết quả

![](https://i.vgy.me/TNJ0UT.png)

![](https://i.vgy.me/2URq7Z.png)

## [v.3.25.0915.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- 🐛: Fix lỗi khi in ký số EMR, phần lable đặt chữ ký chưa đổ sang màu trắng
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0915.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509151-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi sai điều kiện manv khi chỉ định CLS tự do gây ra lỗi không lấy mẫu được
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

![](https://i.vgy.me/I6sJzQ.png)

## [v.3.25.0915.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- 🐛: Fix lỗi ký số EMR - phát sinh lỗi khi update lại xmlreport
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0913.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS.
- ✨: Kiểm tra khi ký số EMR, nếu chưa có lable hiển thị chữ ký thì tự động thêm vào.
[Mô tả thực hiện](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-cap-nhat-chuc-nang-ky-so-BADT-EMR.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0913.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp ký số EMR đối với các phiếu Xét nghiệm
![](https://i.vgy.me/v4JJ0V.png)
![](https://i.vgy.me/IX77SI.png)
![](https://i.vgy.me/CdKiXE.png)
![](https://i.vgy.me/pvEtus.png)
![](https://i.vgy.me/Q86nsA.png)	
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0912.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509121-NasDHSolutions.json)</sup></sup></sub>
-- 🐛: Bấm làm mới dữ liệu, sau đó tìm Tên BN -> bấm enter thì lọc được tên BN nhưng không load được CLS đã được chỉ định, nếu trong ds tìm được có nhiều tên BN, thì chọn qua chọn lại thì mới thấy được CLS
	- Cập nhật:
		![](https://i.vgy.me/uFTvTG.png)
		![](https://i.vgy.me/xl6onZ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/484
<<<<<<< HEAD

## [v.3.25.0912.0]()
- 🐛: Bấm làm mới dữ liệu, sau đó tìm Tên BN -> bấm enter thì lọc được tên BN nhưng không load được CLS đã được chỉ định, nếu trong ds tìm được có nhiều tên BN, thì chọn qua chọn lại thì mới thấy được CLS
	- Cập nhật:
		![](https://i.vgy.me/uFTvTG.png)
		![](https://i.vgy.me/xl6onZ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/484
=======

## [v.3.25.0910.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509102-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509102-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509102-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Fix không show preview mẫu chung

![](https://i.vgy.me/QVGWiL.png)

- Các phiếu được tách ra theo thống nhất qui trình và mô tả

![](https://i.vgy.me/P49oUr.png)

- Test lại lấy mẫu các CLS được chỉ định thêm sau

![](https://i.vgy.me/OQfILS.gif)

## [v.3.25.0910.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509101-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Labolatory: Không cập nhật được trang thái lấy mẫu sau khi hủy lấy mẫu #484
	- Cập nhật:
		- Bỏ và lấy mẫu:
		![](https://i.vgy.me/gbsved.png)
		![](https://i.vgy.me/LTIBNq.png)

		- Chọn lại ngày thực hiện:
		![](https://i.vgy.me/o9C9lF.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/484
<<<<<<< HEAD

## [v.3.25.0910.0]()
- 🐛: Lỗi - Labolatory: Không cập nhật được trang thái lấy mẫu sau khi hủy lấy mẫu #484
	- Cập nhật:
		- Bỏ và lấy mẫu:
		![](https://i.vgy.me/gbsved.png)
		![](https://i.vgy.me/LTIBNq.png)

		- Chọn lại ngày thực hiện:
		![](https://i.vgy.me/o9C9lF.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/484
=======

## [v.3.25.0909.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509091-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Chỉnh lại design mẫu Nước dịch

![](https://i.vgy.me/9Gnf8K.png)

![](https://i.vgy.me/yos8qA.png)

## [v.3.25.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509090-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Kiểm lỗi không thực hiện được xét nghiệm đối với trường hợp Nội trú - cấp cứu nhưng vẫn cảnh báo đóng tiền. - TOLAPTRINH - dh-issue- #12
- ✨:  ***Chỉnh lỗi Xét nghiệm không cảnh báo chưa đóng tiền đối với Bệnh nhân ngoại trú BHYT có chỉ định BHYT không thanh và tham số `bhytthuchenhlech=1`.*** ![](https://live.staticflickr.com/65535/54775133431_8937d8a296_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/12

## [v.3.25.0908.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509081-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module liên quan hoàn thiện Chữ ký số theo cách mới
![](https://i.vgy.me/rpwi3W.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/436

## [v.3.25.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32509080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Kiểm lỗi không thực hiện được xét nghiệm đối với trường hợp Nội trú - cấp cứu nhưng vẫn cảnh báo đóng tiền. - TOLAPTRINH - dh-issue- #12
- ✨:  ***Chỉnh lỗi khi lấy mẫu lại bắt kiểm tra tiền CLS đối với trường hợp cấp cứu..*** ![](https://live.staticflickr.com/65535/54772522936_4e3621b842_b.jpg) ![](https://live.staticflickr.com/65535/54773257414_2e6a5f3c49_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/12

## [v.3.25.0829.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32 rebuild
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Sửa thiết kế kết quả XN thông tư 32

![](https://i.vgy.me/v94AFu.png)

![](https://i.vgy.me/10Varw.png)

![](https://i.vgy.me/pKrqOe.png)

![](https://i.vgy.me/9C1w2t.png)

![](https://i.vgy.me/aoMDZj.png)

![](https://i.vgy.me/FofCm5.png)

## [v.3.25.0828.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Sửa thiết kế kết quả XN thông tư 32

![](https://i.vgy.me/v94AFu.png)
![](https://i.vgy.me/10Varw.png)
![](https://i.vgy.me/pKrqOe.png)
![](https://i.vgy.me/9C1w2t.png)
![](https://i.vgy.me/aoMDZj.png)
![](https://i.vgy.me/FofCm5.png)

## [v.3.25.0826.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

-  Điều chỉnh hoàn thiện các trang in kết quả Xét nghiệm TT32

- Huyết học 

![](https://i.vgy.me/vRiv5l.png)

- Đông cầm máu

![](https://i.vgy.me/Q5YURt.png)

- Nước dịch

![](https://i.vgy.me/FpmyBK.png)

- Hoá sinh máu

![](https://i.vgy.me/t5a0ZH.png)

- Nước tiểu

![](https://i.vgy.me/Fiucft.png)

- Vi sinh

![](https://i.vgy.me/3W8kFS.png)

![](https://i.vgy.me/GtL9ay.png)

## [v.3.25.0825.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - LABORATORY - Mẫu trả kết quả Xét nghiệm Tiêu đề tên cơ quan chủ quản, Tên BV, SĐT không lấy theo Key #467
	
	- Cập nhật: fix lỗi phiếu xn
	![](https://i.vgy.me/XYYLkk.png)
	![](https://i.vgy.me/iLQ5tv.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/467

## [v.3.25.0822.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32508220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Fix thông báo sai giờ lấy mẫu
- Fix không hiển thị tên cán bộ XN và người thực hiện
- Trả kết quả nhiều loại CLS khi chỉnh kết quả thì các loại khác mất người thực hiện và người đọc kết quả => do 2 lý do trên
- Fix key còn hạn vẫn báo PHIÊN BẢN KHÔNG HỖ TRỢ
- Fix không in đậm khi kết quả có check bất thường
- Fix lấy sai ngày kết quả
- Fix gán giá trị sai tên người ký

![](https://i.vgy.me/3xPhms.png)

![](https://i.vgy.me/K7KvwE.png)

![](https://i.vgy.me/qPhyEp.png)

![](https://i.vgy.me/GiDj1Q.png)

![](https://i.vgy.me/H8QzC2.png)

![](https://i.vgy.me/rcToAw.png)

## [v.3.25.0731.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung Phiếu chỉ định và phiếu kết quả Sinh thiết, Tế bào tử cung tự thiết kế
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5
- 📕: Bắt theo tham số tại Form kết quả Sinh thiết, Tế bào tử cung chuyển sang mẫu tự thiết kế

[Clip Test](https://gofile.me/78TQg/n41bi6d1L)

## [v.3.25.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Cập nhật script thêm cột dmcls.inhieuchuan, dmcls.stthieuchuan, update tham số xn.sudungmauchuan theo Mô tả [Mau-Xet-Nghiem.md](https://i.dh-his.com/hdhiswork/YEUCAU/issues/60)
- Chuyển sang sử dụng HOSO.KqXetNghiem khi in phiếu kết quả Xét nghiệm cho các mẫu cũ và mẫu mới theo TT32

![](https://i.vgy.me/2vbZJB.png)
![](https://i.vgy.me/F9PEah.png)
![](https://i.vgy.me/9dFrDl.png)
![](https://i.vgy.me/jbx18f.png)

## [v.3.25.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Labor xem kết quả xét nghiệm BV Hồng Dân #412
	+ Nguyên nhân: tham số cks.url chưa cấu hình
	+ Fix lỗi tham số cks.url chưa cấu hình
	
	![](https://i.vgy.me/GOwz7c.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/412

## [v.3.25.0714.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32507140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi bị double nhiều dòng khi load danh sách XN lên Form
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/178

![](https://live.staticflickr.com/65535/54652243112_63118fac56_b.jpg)

## [v.3.25.0630.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506300-NasDHSolutions.json)</sup></sup></sub>

- ✨: Kết nối API với phần mềm xét nghiệm LIS-TPH, hiển thị phiếu kết quả từ phần mềm LIS lên phần mềm DHG.Hospital.
![](https://lh3.googleusercontent.com/pw/AP1GczOJl14tGuZqERcW9V8xfHvFMWoaoLej3a6rzS83t8rFOoxvVPRCbn5_DUzEQhCu1HNy1TBQyLLGkJHrAyYABaRQnnrCQqXyEhidZ9r9eQ-TKuATEUYikhqWonKQtqnrCBnLnGddCEzDg_bxTaSx7j0s=w1653-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoQj39PYbX83rVUtDjEvzMtLONSG7sHArS0G1CJIz8nls6B_EAlSEIAY0pKOZpH1S2AU3ZvV0OrPR9nlGl1r7GRRuKIM4iDlTSaCcPYdAeqUbY07q0d5S6zEmgUIeXFgczkqDBD6H6vZGRKrLLN0Uv=w576-h822-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOdhbe4zjjX5cr00AUmZXp03OERj3LletitMlsL7g6mM1x7gflmG3Jlek-LMrFORDgfD5rCrR1r59ultncWVYASyiCgheDRSijyy94JEmtu9f62mSI910i9IQuBlbKkM44ZWWEuwLetP41esjWtKkHl=w565-h814-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/332

## [v.3.25.0626.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Yêu cầu - Kết nối API với phần mềm xét nghiệm LIS, hiển thị phiếu kết quả từ phần mềm LIS lên phần mềm DHG.Hospital.
![](https://lh3.googleusercontent.com/pw/AP1GczOJl14tGuZqERcW9V8xfHvFMWoaoLej3a6rzS83t8rFOoxvVPRCbn5_DUzEQhCu1HNy1TBQyLLGkJHrAyYABaRQnnrCQqXyEhidZ9r9eQ-TKuATEUYikhqWonKQtqnrCBnLnGddCEzDg_bxTaSx7j0s=w1653-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/332

## [v.3.25.0613.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506131-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cột Triệu chứng sổ xét nghiệm PK Phương Nam.

## [v.3.25.0613.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ XN PK Phương Nam

## [v.3.25.0612.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tham số: cks.ketquacls: Sử dụng phiếu kết quả có chữ ký số bác sĩ (0: không sử dụng; 1: sử dụng).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0610.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506100-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung kiểm tra thời gian thực hiện y lệnh và thời gian trả kết quả xét nghiệm đờm khi thực hiện.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/302

## [v.3.25.0609.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506090-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung thêm trường Ngày thực hiện YL tại form nhập thông tin Xét nghiệm đờm.
![image](https://img.upanh.tv/2025/06/09/imagebdef0f82ec9117ff.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/302

## [v.3.25.0603.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32506030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Cập nhật thời gian chỉ định CLS chưa thực hiện
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/178

- Fix sai giá trị khi chỉnh giờ kết quả trên lưới
- Tách bảng màu cho danh sách xét nghiệm
![](https://live.staticflickr.com/65535/54564652476_e10016c0ee_b.jpg)

- Bổ sung DH-LIS

![](https://live.staticflickr.com/65535/54564994275_246abe6798_b.jpg)

## [v.3.25.0525.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32505250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32505250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32505250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Cập nhật thời gian chỉ định CLS chưa thực hiện
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/178

![](https://i.ibb.co/vbsJ7hK/t-Tm1y-Cp-N0l.png)

## [v.3.25.0424.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `Phiếu Xét nghiệm nồng độ cồn trong máu` chưa ký số được.
![](https://i.imgur.com/o7nrbXa.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0418.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504180-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ký số phiếu kết quả xét nghiệm.
![](https://i.imgur.com/J896tU6.png)
![](https://i.imgur.com/WjSJAS5.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0417.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504170-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ký số phiếu kết quả xét nghiệm.
![](https://i.imgur.com/J896tU6.png)
![](https://i.imgur.com/WjSJAS5.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0401.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32504010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Laboratory bổ sung chỉ số chiều cao, cân nặng trên form nhập kết quả
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/101

![](https://i.imgur.com/DIewB5h.png)

## [v.3.25.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503310-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Laboratory: Lỗi trùng giờ lấy mẫu cho 2 cận lâm sàng của 2 chỉ định khác nhau, (BV Phổi Đồng Tháp)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/180

![](https://i.imgur.com/nz7aeWh.gif)

## [v.3.25.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503180-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi lưu kết quả `Sinh thiết`.
![](https://i.imgur.com/UrsKTrI.png)
![](https://i.imgur.com/AIjeGn1.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/97

## [v.3.25.0311.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503111-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng ghi nhận dữ liệu phân luồng kết quả theo tham số `phanluong.ketqua`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/109

## [v.3.25.0311.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503110-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form [Giải phẫu bệnh Sinh thiết]: Bổ sung `ngày thực hiện` và `ngày kết quả`. Theo mô tả: [XETNGHIEM/Xet-nghiem-Giai-phau-benh-Sinh-Thiet.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XETNGHIEM/Xet-nghiem-Giai-phau-benh-Sinh-Thiet.md).
![](https://i.imgur.com/5aj22HW.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/97

## [v.3.25.0304.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32503040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiển thị thêm thông tin tên CLS phụ vào danh sách xét nghiệm chỉ định tại form danh sách bệnh nhân thực hiện xét nghiệm.
![](https://i.imgur.com/GGGvBf5.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/68

## [v.3.25.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện - Tích hợp vào hệ thống cấp key của HĐĐT - (dh-issue/YEUCAU/#18)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/18

## [v.3.25.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501100-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form `[Phân luồng]`: Sửa lỗi chưa ưu tiên phân vào phòng cấu hình cls có số BN ít nhất.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501090-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thay đổi cách xác định phòng sau khi quét mã vạch tại form `[Phân luồng]`.
![](https://i.imgur.com/jodURPL.png)
![](https://i.imgur.com/FCYRv1P.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32501040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình khu vực.
![](https://i.imgur.com/ajepLWe.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.24.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412300-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xem kết quả XN bệnh nhân tháng cũ.
![](https://i.imgur.com/lGhAgCv.png)
![](https://i.imgur.com/HFqi717.png)
- ☑: https://i.dh-his.com/test/LOI/issues/9

## [v.3.24.1228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412281-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng `[Phân luồng]` và `[Gọi bệnh]`.
![image](https://github.com/user-attachments/assets/e5712842-60b6-484d-92c4-b6330ad168a7)
![image](https://github.com/user-attachments/assets/0574c7f0-fd8d-4d8c-bf45-299989136d3c)
- ☑: https://github.com/dhhiswork/DuAn/issues/7
<<<<<<< HEAD

## [v.3.24.1228.0]()

- ✨: Bổ sung chức năng `[Phân luồng]` và `[Gọi bệnh]`.
![image](https://github.com/user-attachments/assets/e5712842-60b6-484d-92c4-b6330ad168a7)
![image](https://github.com/user-attachments/assets/0574c7f0-fd8d-4d8c-bf45-299989136d3c)
- ☑: https://github.com/dhhiswork/DuAn/issues/7
=======

## [v.3.24.1227.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1227.0]()
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412241-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chỉnh giờ lấy mẫu không được.
- ☑: https://github.com/dhhiswork/Loi/issues/108

## [v.3.24.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi in `Bảng kê xét nghiệm` khi dữ liệu chưa lấy mẫu.
![image](https://github.com/user-attachments/assets/08abcf3c-1896-4682-9984-1ab1f3d88364)
- ☑: https://github.com/dhhiswork/Loi/issues/109

## [v.3.24.1220.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412201-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1220.0]()
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1205.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412052-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412052-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412052-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription chỉnh sửa thông tin hồ sơ thanh toán BHYT đã in phiếu thanh toán và đã mở khóa ![](https://i.imgur.com/L5X1fbw.png) ![](https://i.imgur.com/Ctf36m3.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/4

## [v.3.24.1205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - mở khoá không xoá giờ kết thúc khám không cho thêm chi phí mới
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/4

- không hợp lệ > chặn
![](https://i.imgur.com/L5X1fbw.png)
- hợp lệ cho phép lưu
![](https://i.imgur.com/Ctf36m3.png)

## [v.3.24.1205.0]()
- ✨: Yêu cầu - mở khoá không xoá giờ kết thúc khám không cho thêm chi phí mới
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/4

![](https://i.imgur.com/5SmILCZ.png)

- Cho phép lưu khi thời gian trả kết quả không lớn hơn thời gian kết thúc khám
![](https://i.imgur.com/v5Ctg87.png)

## [v.3.24.1204.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412041-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Mẫu mặc định `Bảng kê xét nghiệm` chưa nhóm được CLS theo loại CLS.
![image](https://github.com/user-attachments/assets/05af59f1-5b29-4c89-b8e3-167ce836dc8b)
- ☑: https://github.com/dhhiswork/YeuCau/issues/24

## [v.3.24.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thiết kế lại `Bảng kê xét nghiệm` giống mẫu cũ. Thay đổi `ngaylaymau` lấy từ `chidinhcls.giolaymau`.
![image](https://github.com/user-attachments/assets/6b4e4d3e-45f5-43b8-bad9-6eafbc53445b)
- ☑: https://github.com/dhhiswork/YeuCau/issues/24

## [v.3.24.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412030-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xóa định mức hóa chất.
- ☑: https://github.com/dhhiswork/Loi/issues/61

## [v.3.24.1201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32412010-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi không lưu được kết quả xét nghiệm khi sử dụng tham số `xn.sophuttoithieu` và `xn.sophuttraketqua`.
- ☑: https://github.com/dhhiswork/Loi/issues/51

## [v.3.24.1130.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411300-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chuyển bảng kê xét nghiệm sang mẫu tự thiết kế. Lưu ý: tài khoản đăng nhập có quyền Admin phân hệ sẽ có thêm chức năng `Thiết kế trang in`.
![image](https://github.com/user-attachments/assets/0e7a0877-b925-49e3-91d9-744983d7ce6b)
![image](https://github.com/user-attachments/assets/9c6e0bb9-246b-42cf-a246-e5ac4475ff55)
- ☑: https://github.com/dhhiswork/YeuCau/issues/24

## [v.3.24.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411270-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form `Hủy kết quả`: Bổ sung chức năng chặn/cảnh báo khi người bệnh đã kết thúc hồ sơ theo tham số `thuchiencls_phieu01`.
![image](https://github.com/user-attachments/assets/5ca52512-e517-4eac-8e77-e3bdcde5fc58)
- ☑: https://github.com/dhhiswork/Loi/issues/45

## [v.3.24.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32411210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Danh sách xét nghiệm bị double bệnh nhân (BV Cái răng).
![image](https://github.com/user-attachments/assets/c5aaea34-a920-4784-a0c6-b7f06b0ea893)
- ☑: https://github.com/dhhiswork/Loi/issues/22

## [v.3.24.1030.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410301-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410301-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410301-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi khi xem kết quả xét nghiệm hiển thị nhiều lần (BV Phụ Sản). Nguyên nhân: TPH đổ kết quả với thời gian khác nhau của mỗi xét nghiệm (của cùng 1 lần chỉ định).
![image](https://github.com/user-attachments/assets/224bd01f-dfc2-415c-a18e-7b6ffa54f32b)
![image](https://github.com/user-attachments/assets/cc0eef73-7955-4650-b4eb-b61a3bb80b15)
![image](https://github.com/user-attachments/assets/a3fb413a-6c04-418a-b8f2-70892a18084f)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/20

## [v.3.24.1030.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410300-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410300-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410300-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi khi xem kết quả xét nghiệm hiển thị nhiều lần (BV Phụ Sản). Nguyên nhân: TPH đổ kết quả với thời gian khác nhau của mỗi xét nghiệm (của cùng 1 lần chỉ định).
![image](https://github.com/user-attachments/assets/224bd01f-dfc2-415c-a18e-7b6ffa54f32b)
![image](https://github.com/user-attachments/assets/cc0eef73-7955-4650-b4eb-b61a3bb80b15)
![image](https://github.com/user-attachments/assets/a3fb413a-6c04-418a-b8f2-70892a18084f)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/20

## [v.3.24.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410280-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410280-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHLaboratoryexe%2F32410280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tham số bắt lại thời gian lấy mẫu đến có kết quả của XN. Chi tiết: [Mô tả Kiểm tra thời gian kết quả xét nghiệm](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20Ki%E1%BB%83m%20tra%20th%E1%BB%9Di%20gian%20k%E1%BA%BFt%20qu%E1%BA%A3%20x%C3%A9t%20nghi%E1%BB%87m.md)
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/3

## [v.3.24.1022.0]()

- 🐛: Sửa lỗi: Không chỉnh được ngày giờ lấy mẫu khi chỉnh kết quả XN đã trả kết quả.
![image](https://github.com/user-attachments/assets/33874aed-e132-47ad-b231-c2e978c2c626)
- ☑: https://github.com/dh-hos/dhg.hospitallaboratory/issues/64

## [v.3.24.0915.0]()

- 🐛: Sửa lỗi: ràng buộc thời gian chỉ định xét nghiệm luôn nhỏ hơn thời gian lấy mẫu.
- 🐛: Sửa lỗi: không điều chỉnh được thời gian lấy mẫu đối với các ca xét nghiệm điều chỉnh.
- ☑: https://github.com/dh-hos/dhg.hospitallaboratory/issues/63

## [v.3.24.0906.0]()

- ✨: Kiểm tra [thời gian đọc kết quả xét nghiệm] >= [thời gian lấy mẫu].
- ✨: Cho phép điều chỉnh [thời gian lấy mẫu] tại form thực hiện xét nghiệm.
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/117

## [v.3.24.0729.0]()

- ✨: Bổ sung chức năng cấu hình người thực hiện. ![image](https://github.com/user-attachments/assets/5d26e4b7-6c1f-4b8f-b0c6-01e39b81f98a). 
- ✨: Bổ sung chức năng chọn người thực hiện tại các form trả kết quả. ![image](https://github.com/user-attachments/assets/42544f9f-dad6-47d8-b702-bf93e32b3967)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/540

## [v.3.24.0710.0]()

- 🐛: Sửa lỗi phiếu kết quả xét nghiệm in sai ngày thực hiện.
- ☑: https://github.com/dh-hos/dhg.hospitallaboratory/issues/61

## [v.3.24.0607.0]()

- ✨: Bổ sung chức năng Quầy điều phối lấy mẫu bệnh nhân cho Bệnh viện Nhi Đồng Cần Thơ (92003).
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/58

## [v.3.24.0606.0]()

- ✨: Fix lỗi mất logo
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/68

## [v.3.24.0516.2]()

- ✨: Test lần thứ 3