# KẾ HOẠCH: HỆ THỐNG LIÊN KẾT CHUẨN THIẾT KẾ CN/PGD VIB ↔ CÁC DỰ ÁN CON

> Phiên bản kế hoạch: 1.1 (rút gọn lộ trình còn 1 tuần, bổ sung MEP & liên kết DXF) · Cập nhật 08/12/2026 · Chủ trì: TRGA Design & Build
> Phạm vi: Layout, Facade 3D, 3D nội thất, Phòng Privilege, Studio… của các Chi nhánh / Phòng giao dịch (CN/PGD) VIB

---

## 1. Ý TƯỞNG CỐT LÕI — giải thích bằng ngôn ngữ công trường

Hãy hình dung hệ thống giống **quản lý bản vẽ gốc và phiếu thay đổi thiết kế** trên một dự án lớn:

| Trên công trường | Trong hệ thống này |
|---|---|
| Bộ bản vẽ gốc đã được CĐT phê duyệt | **CHUẨN MẸ**: Chuẩn thiết kế CN/PGD VIB + Catalogue VIB (có số phiên bản: v3.0, v3.1…) |
| Mỗi hạng mục thi công (cửa, trần, quầy…) có mã hiệu | Mỗi **Item** trong Catalogue có **Mã Item duy nhất** (VD: `FAC-SIGN-01`, `INT-QGD-02`) |
| Bản vẽ thi công từng tầng/từng khu tham chiếu bản vẽ gốc | Mỗi **DỰ ÁN CON** (Facade CN Hoàn Kiếm, 3D NT PGD Cầu Giấy…) khai báo: *"tôi đang dùng Chuẩn v3.0, gồm các Item A, B, C"* |
| Phiếu thay đổi thiết kế (Change Order) | **PHIẾU THAY ĐỔI CHUẨN** (PTĐ) khi TPU đổi Catalogue |
| Kiểm tra xem thay đổi ảnh hưởng hạng mục nào | Hệ thống **tự dò** dự án nào đang dùng Item bị đổi → danh sách bị ảnh hưởng |
| Trình CĐT duyệt bản sửa đổi, lưu hồ sơ | Trình duyệt, báo cáo, **lưu đám mây riêng của anh** |

**Nguyên tắc vàng:** *Chuẩn mẹ là nguồn sự thật duy nhất.* Dự án con không bao giờ tự "chép" thông số Item vào hồ sơ của mình — chỉ **trỏ tới Mã Item + Phiên bản**. Khi chuẩn đổi, chỉ cần sửa 1 chỗ, mọi nơi trỏ tới đều biết mình đã lệch.

```
                  TPU / VIB phát hành thay đổi
                              │
                              ▼
   ┌──────────────────── CHUẨN MẸ (v3.0 → v3.1) ────────────────────┐
   │  Quy tắc thiết kế CN/PGD │ Catalogue Items │ Thư viện 3D/Prompt │
   └──────────────┬────────────────────────────────────┬────────────┘
                  │  liên kết bằng MÃ ITEM + PHIÊN BẢN  │
     ┌────────────┼────────────┬───────────────┬──────┴──────┐
     ▼            ▼            ▼               ▼             ▼
  Layout     Facade 3D    3D Nội thất     Privilege       Studio
 (CN A,B…)   (CN A,B…)    (CN A,B…)       (CN A…)        (CN C…)
     │            │            │               │             │
     └────────────┴──── Bảng điều khiển ───────┴─────────────┘
          Thông báo → Cảnh báo → Cập nhật → Áp dụng → Trình duyệt → Báo cáo → Lưu trữ
```

---

## 2. MỤC TIÊU ĐO ĐƯỢC

1. **100% dự án con** có khai báo phiên bản chuẩn đang dùng và danh sách Item (BOM thiết kế).
2. Khi có thay đổi Catalogue: trong **≤ 24 giờ** có báo cáo ảnh hưởng (dự án nào, hạng mục nào, mức độ).
3. **0 hồ sơ trình duyệt** dùng Item đã bị TPU loại bỏ mà không có phê duyệt miễn trừ.
4. Mọi thay đổi có **dấu vết** (ai, khi nào, vì sao, phiên bản nào) — đáp ứng ISO 9001 điều 7.5 (thông tin dạng văn bản) và 8.3.6 (kiểm soát thay đổi thiết kế).
5. Toàn bộ dữ liệu nằm trong **kho đám mây riêng của anh** (Google Drive cá nhân + repo GitHub riêng tư).

---

## 3. KIẾN TRÚC HỆ THỐNG — 5 LỚP

### Lớp 1 — SỔ CHUẨN (Master Register)
Số hóa toàn bộ Chuẩn CN/PGD và Catalogue thành bảng dữ liệu có cấu trúc (bắt đầu bằng Google Sheets — anh mở, sửa được ngay, không cần biết code).

| Tab | Nội dung chính |
|---|---|
| `PHIEN_BAN` | Số phiên bản, ngày hiệu lực, người ban hành (TPU), file gốc PDF/Excel, tóm tắt thay đổi |
| `ITEMS` | Mã Item, tên, nhóm (Facade / Nội thất / Privilege / Studio / Biển hiệu / Đèn / Nội thất rời…), kích thước, vật liệu, màu (mã RAL/Pantone), NCC, đơn giá tham khảo, ảnh, file 3D, trạng thái (Hiệu lực / Thay thế bởi… / Ngừng dùng), áp dụng từ phiên bản – đến phiên bản |
| `QUY_TAC` | Quy tắc layout & thiết kế: diện tích tối thiểu khu giao dịch, khoảng cách quầy, chiều cao biển, tỷ lệ logo, vị trí ATM… mỗi quy tắc có mã `QT-xx` |
| `THU_VIEN` | Liên kết Item → file SketchUp component / Blender asset / prompt render / ảnh mẫu |
| `QUY_TAC_3D` | Quy tắc dựng model 3D: đơn vị mm, điểm gốc/điểm chèn (trùng điểm chèn block CAD), hướng mặt trước, đặt tên tag/layer, mức chi tiết theo nhóm, tên vật liệu theo mã màu chuẩn, dung lượng file tối đa |
| `MA_DXF` | Bảng ghép ký hiệu trên Layout DXF ↔ Mã Item: tên block = Mã Item, thuộc tính `MA_ITEM`; số F01, F02… chỉ để hiển thị chú thích |
| `NHAT_KY` | Nhật ký mọi thay đổi trên Sổ chuẩn (không xóa, chỉ thêm dòng) |

### Lớp 2 — SỔ DỰ ÁN & LIÊN KẾT
| Tab | Nội dung chính |
|---|---|
| `DU_AN` | Mã dự án (VD `VIB-HN-CG-FAC`), tên CN/PGD, loại hạng mục (Layout/Facade/3D NT/Privilege/Studio), **giai đoạn** (Ý tưởng / Đang thiết kế / Chờ duyệt / Đã duyệt / Đang thi công / Hoàn công), **phiên bản chuẩn đang dùng**, thư mục Drive, người phụ trách |
| `BOM` | Mỗi dòng: Mã dự án + Mã Item + số lượng/vị trí + phiên bản Item đã dùng |
| `TINH_TRANG` | Tình trạng đồng bộ của từng dự án (xem mục 5) |

> Dự án con **liên kết** với chuẩn qua bảng `BOM`. Đây chính là "sợi dây" để hệ thống dò ảnh hưởng.

### Lớp 3 — THƯ VIỆN TÀI NGUYÊN LIÊN KẾT (3D, render, bản vẽ)
Mục tiêu: khi Item đổi, file 3D trong dự án con **tự nhận bản mới** hoặc chỉ cần 1 thao tác.

- **SketchUp**: mỗi Item là 1 file component riêng, **đặt tên đúng Mã Item** (`INT-QGD-02.skp`) trong thư mục thư viện chuẩn trên Drive. Trong model dự án, component giữ nguyên tên → khi chuẩn đổi, dùng lệnh *Reload* (nạp lại component từ file) để thay đồng loạt. Có thể viết sẵn 1 plugin nhỏ "Reload tất cả component VIB" chạy 1 nút.
- **Blender (Privilege)**: bộ `VIB_Privilege_kit` dùng chế độ **Link** (liên kết) thay vì **Append** (chép vào) → sửa file kit gốc là mọi scene cập nhật khi mở lại.
- **Facade / render AI**: mỗi Item facade có **mô tả chuẩn + ảnh mẫu + đoạn prompt chuẩn** lưu trong `THU_VIEN`. App TRGA Render Studio (repo này) đọc prompt từ thư viện thay vì gõ tay → khi chuẩn đổi, prompt đổi theo; ảnh cũ được đánh dấu "cần render lại".
- **CAD Layout**: block CAD đặt tên theo Mã Item; dùng bảng thuộc tính (attribute) chứa Mã Item để trích xuất BOM tự động.

### Lớp 4 — QUY TRÌNH THAY ĐỔI (xem chi tiết mục 4)
Phiếu thay đổi chuẩn → phân tích ảnh hưởng → thông báo → cập nhật → trình duyệt → báo cáo → lưu trữ.

### Lớp 5 — BẢNG ĐIỀU KHIỂN & TỰ ĐỘNG HÓA
- **Bảng điều khiển** (trang web riêng tư, mở trên điện thoại/máy tính): số dự án đồng bộ / lệch chuẩn, phiếu thay đổi đang mở, việc cần làm, hạn trình duyệt.
- **Tác vụ định kỳ của Claude** (scheduled task): mỗi tuần (hoặc mỗi khi có file Catalogue mới trên Drive) tự:
  1. so sánh Catalogue mới với Sổ chuẩn → liệt kê Item thêm/sửa/bỏ;
  2. dò `BOM` → danh sách dự án bị ảnh hưởng;
  3. soạn báo cáo ảnh hưởng + gửi thông báo cho anh (điện thoại/email);
  4. lưu báo cáo vào Drive thư mục `05_BAO_CAO`.
- **Google Calendar**: tự đặt lịch hạn cập nhật/trình duyệt cho từng dự án bị ảnh hưởng.

---

## 4. QUY TRÌNH KHI TPU THAY ĐỔI CATALOGUE (7 bước)

| # | Bước | Ai làm | Công cụ | Kết quả |
|---|---|---|---|---|
| 1 | **Tiếp nhận** – TPU gửi Catalogue mới / thông báo thay đổi | Anh hoặc thư ký dự án | Bỏ file vào Drive `01_CHUAN_GOC/_INBOX` | File gốc được lưu, không sửa |
| 2 | **Lập Phiếu thay đổi chuẩn (PTĐ-2026-001…)** – liệt kê Item thêm / sửa / bỏ, quy tắc đổi | Claude soạn nháp, anh kiểm | Claude đọc PDF/Excel, so với Sổ chuẩn | PTĐ + đề xuất phiên bản mới (v3.0 → v3.1) |
| 3 | **Phân loại mức độ** | Anh duyệt | Theo bảng ở dưới | Mỗi thay đổi có nhãn A/B/C |
| 4 | **Phân tích ảnh hưởng & Cảnh báo** | Tự động | Dò `BOM` | Danh sách dự án + Item + việc cần làm; thông báo đẩy |
| 5 | **Cập nhật & Áp dụng** – thay component, reload model, render lại, sửa layout | KTS phụ trách từng dự án | SketchUp / Blender / TRGA Render / CAD | File dự án lên phiên bản mới, có ảnh trước–sau |
| 6 | **Trình duyệt** – gửi TPU/VIB bản so sánh trước–sau | Anh | Bản PDF tự sinh từ mẫu | Phê duyệt / yêu cầu sửa / miễn trừ |
| 7 | **Báo cáo & Lưu trữ** – đóng PTĐ, cập nhật nhật ký | Tự động + anh ký | Drive + GitHub riêng | Hồ sơ đầy đủ, truy vết được |

**Phân loại mức độ thay đổi:**

| Mức | Ý nghĩa | Ví dụ | Áp dụng cho |
|---|---|---|---|
| **A – Bắt buộc ngay** | Sai nhận diện thương hiệu, an toàn, pháp lý | Đổi màu/logo, Item bị cấm, đổi quy định PCCC | Mọi dự án chưa hoàn công (đang thi công → xét phương án xử lý tại công trường) |
| **B – Áp dụng cho dự án chưa trình duyệt** | Cải tiến thiết kế, đổi NCC, đổi kích thước | Quầy giao dịch mới, đèn mới | Dự án ở giai đoạn Ý tưởng / Đang thiết kế |
| **C – Khuyến nghị / dự án mới** | Tối ưu chi phí, bổ sung lựa chọn | Thêm mẫu ghế tùy chọn | Chỉ dự án mở sau ngày hiệu lực |

**Quy tắc theo giai đoạn dự án** (tránh "đập đi làm lại" vô lý):
- *Ý tưởng / Đang thiết kế* → cập nhật theo A + B.
- *Chờ duyệt / Đã duyệt* → A bắt buộc; B hỏi ý kiến TPU.
- *Đang thi công* → chỉ A, kèm phương án xử lý & chi phí phát sinh.
- *Hoàn công* → không đổi; chỉ ghi nhận để lần cải tạo sau.
- Mọi ngoại lệ → **Phiếu miễn trừ** có chữ ký/phê duyệt, lưu kèm dự án.

---

## 5. TRẠNG THÁI ĐỒNG BỘ CỦA MỖI DỰ ÁN (như đèn tín hiệu)

| Trạng thái | Màu | Nghĩa |
|---|---|---|
| Đồng bộ | 🟢 | Dùng đúng phiên bản chuẩn mới nhất |
| Lệch chuẩn – chờ cập nhật | 🔴 | Có Item bị đổi/bỏ trong PTĐ chưa xử lý |
| Đang cập nhật | 🟡 | KTS đang sửa |
| Chờ duyệt | 🔵 | Đã gửi TPU/VIB |
| Miễn trừ | ⚪ | Được phép giữ phiên bản cũ (có phiếu) |

---

## 6. CẤU TRÚC LƯU TRỮ ĐÁM MÂY RIÊNG CỦA ANH

**Google Drive cá nhân** (chỉ anh có quyền, chia sẻ từng thư mục khi cần):
```
TRGA_VIB_CHUAN/
├── 00_DIEU_KHIEN/          Sổ chuẩn (Sheets), Sổ dự án, bảng điều khiển
├── 01_CHUAN_GOC/           File gốc TPU theo phiên bản (chỉ đọc)
│   ├── _INBOX/             Nơi thả file Catalogue mới
│   ├── v3.0/
│   └── v3.1/
├── 02_THU_VIEN/            Component SketchUp, kit Blender, block CAD, prompt, ảnh mẫu
│   ├── SKP/  BLEND/  CAD/  PROMPT/  ANH_MAU/
├── 03_PHIEU_THAY_DOI/      PTĐ-2026-001…, phiếu miễn trừ
├── 04_DU_AN/
│   └── VIB-HN-CG/          1 thư mục / 1 CN-PGD
│       ├── LAYOUT/  FACADE/  NOI_THAT/  PRIVILEGE/  STUDIO/
│       └── TRINH_DUYET/    Bản trình duyệt theo lần (L01, L02…)
└── 05_BAO_CAO/             Báo cáo ảnh hưởng, báo cáo tháng
```
**GitHub riêng tư** (repo này): lưu phần "não" — bảng dữ liệu dạng văn bản, mẫu báo cáo, ứng dụng bảng điều khiển, lịch sử phiên bản tự động (như sổ nhật ký công trường không tẩy xóa được).

> Lưu ý bảo mật: Catalogue và chuẩn VIB là tài liệu của khách hàng → để chế độ riêng tư, không đăng công khai, chia sẻ theo từng người.

---

## 7. LỘ TRÌNH THỰC HIỆN — RÚT GỌN 1 TUẦN (09/12 → 15/12/2026)

**Cách làm:** giống thi công cuốn chiếu (fast-track): làm song song nhiều phần, Claude làm phần số hóa, viết công cụ và soạn mẫu, anh duyệt cuốn chiếu mỗi chiều. Không đợi xong bước trước mới làm bước sau.

**Điều kiện để kịp 1 tuần:**
1. Anh gửi đủ đầu vào **ngay trong Ngày 1**: Catalogue VIB hiện hành, Chuẩn CN/PGD, danh sách dự án đang chạy, bảng mã Item anh đang đánh, 1–2 file Layout DXF mẫu và vài file model SKP đã dựng.
2. Anh dành **khoảng 1–2 giờ mỗi ngày** để duyệt (chốt mã, duyệt dữ liệu, góp ý công cụ).
3. Chốt **quy tắc mã Item ở Ngày 1** và không đổi nữa. Đây là "tim cột" của cả hệ thống.

| Ngày | Việc chính | Claude làm | Anh làm | Kết quả cuối ngày |
|---|---|---|---|---|
| **1 – T4 09/12** | Chốt nền & dựng khung | Tạo cây thư mục Drive `TRGA_VIB_CHUAN/`; tạo Sổ chuẩn trên Google Sheets (các tab ITEMS, QUY_TAC, QUY_TAC_3D, MA_DXF, THU_VIEN, DU_AN, BOM, PHIEU_THAY_DOI, NHAT_KY); đề xuất bảng mã đầy đủ có nhóm MEP | Gửi đầu vào; duyệt và **chốt quy tắc mã** | Khung hệ thống + quy tắc mã đã chốt |
| **2 – T5 10/12** | Số hóa Chuẩn mẹ | Đọc Catalogue + Chuẩn → điền ITEMS, QUY_TAC; soạn **Quy tắc dựng model 3D v1** (đơn vị, điểm chèn, hướng, tag/layer, mức chi tiết, vật liệu, dung lượng) | Duyệt theo nhóm Item; sửa quy tắc 3D theo kinh nghiệm dựng | Sổ chuẩn v3.0 (bản nháp đã duyệt) |
| **3 – T6 11/12** | Nối dây Layout DXF | Viết công cụ đọc DXF: lấy block/thuộc tính `MA_ITEM` → tự lập BOM; báo cáo khớp/lệch (ký hiệu chưa có mã, mã chưa có model, mã sai quy tắc); nhập Sổ dự án | Kiểm báo cáo lệch trên DXF mẫu; chỉnh block nếu cần | BOM tự động từ Layout + danh sách dự án |
| **4 – T7 12/12** | Thư viện liên kết 3D | Ghép các model anh đã dựng vào THU_VIEN theo mã; viết plugin SketchUp **"Nạp lại component VIB"** 1 nút; app TRGA Render lấy prompt/ảnh mẫu từ thư viện | Thử plugin trên 1 model dự án thật | Đổi file gốc → model dự án cập nhật bằng 1 thao tác |
| **5 – CN 13/12** | Quy trình thay đổi | Công cụ **so sánh 2 phiên bản Catalogue** → Item thêm/sửa/bỏ → dò BOM → báo cáo ảnh hưởng; mẫu Phiếu thay đổi, Phiếu miễn trừ, Bản trình duyệt trước–sau | Duyệt mẫu biểu, phân loại A/B/C | Bộ mẫu + công cụ phân tích ảnh hưởng |
| **6 – T2 14/12** | Bảng điều khiển & tự động | Trang web riêng tư: đèn tín hiệu từng dự án, phiếu đang mở, hạn xử lý; tác vụ định kỳ hằng tuần quét `_INBOX`; đặt lịch Google Calendar; thông báo | Dùng thử trên điện thoại/máy tính, góp ý | Bảng điều khiển chạy với dữ liệu thật |
| **7 – T3 15/12** | Diễn tập & bàn giao | Giả lập TPU đổi 3 Item → chạy trọn vòng Thông báo → Cảnh báo → Cập nhật → Áp dụng → Trình duyệt → Báo cáo → Lưu trữ trên 2–3 dự án (1 Facade, 1 3D NT, 1 Privilege); sửa lỗi; soạn nháp **thủ tục ISO "Kiểm soát thay đổi chuẩn thiết kế VIB"** | Chạy diễn tập cùng Claude; nghiệm thu | Hệ thống vận hành + hướng dẫn sử dụng 1 trang |

### Những gì KHÔNG gói gọn trong 1 tuần (nói thẳng để anh chủ động)
| Hạng mục | Vì sao | Cách xử lý |
|---|---|---|
| Dựng lại **100% model** Fitout / Fur / MEP | Khối lượng tay, phụ thuộc số Item (có thể hàng trăm) | Hệ thống chạy ngay với Item đã có model; Item chưa có model mang trạng thái **"Chưa có 3D"** và hiện trên bảng điều khiển như danh sách việc còn lại |
| Số hóa Catalogue nếu là **ảnh scan/PDF không chọn được chữ** và rất dày | Cần đọc ảnh, kiểm từng dòng | Ưu tiên nhóm Item đang dùng trong các dự án hiện tại trước, phần còn lại làm tiếp tuần sau |
| Lập BOM cho dự án **cũ không có block chuẩn** trên DXF | Phải gán mã lại trên bản vẽ cũ | Chỉ nối dây dự án đang chạy; dự án cũ gán mã khi có việc cải tạo |
| TPU/VIB **phê duyệt** thủ tục và hệ mã | Ngoài tầm kiểm soát của TRGA | Hệ thống vẫn vận hành nội bộ; trình TPU song song |

### Sau tuần 1 (vận hành thường xuyên, không còn là "dự án")
- Mỗi tuần: tác vụ định kỳ tự quét, báo cáo; anh chỉ duyệt.
- Tiếp tục bổ sung model còn thiếu; tỷ lệ "Có 3D" hiện trên bảng điều khiển.
- Khi cần: bóc khối lượng & dự toán từ BOM × đơn giá; cổng xem chỉ đọc cho TPU/VIB.

---

## 8. PHÂN VAI GIỮA ANH VÀ CLAUDE

| Việc | Anh | Claude |
|---|---|---|
| Quyết định chuẩn, phân loại mức độ, ký duyệt | ✔ Quyết định | Đề xuất |
| Đọc Catalogue, so sánh phiên bản, soạn PTĐ | Kiểm tra | ✔ Làm |
| Dò ảnh hưởng, báo cáo, thông báo, đặt lịch | Nhận & xem | ✔ Tự động |
| Sửa model 3D, render lại | KTS thực hiện | Hỗ trợ (SketchUp, Blender, render AI, bản trình duyệt) |
| Trình duyệt với TPU/VIB | ✔ Làm | Soạn hồ sơ |
| Lưu trữ, nhật ký | Kiểm tra định kỳ | ✔ Tự động |

---

## 9. RỦI RO & CÁCH XỬ LÝ — nhìn từ nhiều góc

| Góc nhìn | Rủi ro | Cách xử lý |
|---|---|---|
| **Kỹ thuật** | "Cập nhật ngay lập tức" 100% tự động là không thực tế với file 3D và ảnh render — render AI cần người kiểm tra | Tự động **phát hiện + cảnh báo + chuẩn bị**, còn bước áp dụng có người duyệt (bán tự động). Đây cũng là yêu cầu của ISO: thay đổi thiết kế phải được xem xét trước khi áp dụng |
| **Dữ liệu đầu vào** | Catalogue TPU gửi dạng PDF/ảnh, không có mã Item thống nhất | Ngày 1–2 tự đặt mã nội bộ, giữ cột "mã TPU" song song; đề xuất TPU dùng chung bộ mã |
| **Con người** | KTS quen chép thông số thay vì dùng thư viện chuẩn | Quy định: hồ sơ trình duyệt phải có BOM theo Mã Item mới được gửi; kiểm tra tự động trước khi trình |
| **Thương mại** | Thay đổi bắt buộc khi đang thi công → phát sinh chi phí, tranh chấp | Báo cáo ảnh hưởng kèm ước tính chi phí; Phiếu thay đổi có xác nhận của VIB trước khi làm |
| **Bảo mật** | Lộ tài liệu thương hiệu của khách hàng | Drive riêng, repo riêng tư, chia sẻ theo người; không dùng link công khai |
| **Phụ thuộc công cụ** | Phụ thuộc 1 phần mềm/1 người | Dữ liệu gốc ở dạng bảng mở (Sheets/CSV), ai cũng đọc được; quy trình viết thành thủ tục ISO |

---

## 10. NHỮNG GÌ CÓ THỂ BẮT ĐẦU NGAY TRONG CLAUDE

Các công cụ đã kết nối trong phiên làm việc này: **Google Drive, Google Calendar, SketchUp (Trimble), Canva**, cùng các kỹ năng sẵn có `vib-facade-redesign`, `vib-branch-3d`, `vib-privilege-room`, `tpu-excel-form`, `nano-banana-render`, và tác vụ định kỳ.

**3 việc làm ngay hôm nay (Ngày 1):**
1. Anh gửi (hoặc để trên Drive) **Catalogue VIB bản hiện hành** + **Chuẩn CN/PGD** → Claude số hóa thành Sổ chuẩn v3.0 theo mẫu trong `templates/`.
2. Anh gửi **danh sách dự án đang chạy** (tên CN/PGD, hạng mục, giai đoạn) → Claude lập Sổ dự án.
3. Claude tạo **cây thư mục Drive** `TRGA_VIB_CHUAN/` như mục 6.

**Câu hỏi cần anh chốt:**
- Catalogue TPU gửi dạng gì (PDF, Excel, file 3D kèm theo)? Có mã Item sẵn chưa?
- Bao nhiêu dự án đang chạy song song, bao nhiêu KTS cùng dùng?
- Bảng điều khiển: anh muốn xem trên Google Sheets (đơn giản) hay trang web riêng (đẹp, có thông báo điện thoại)?
- Ai phía TPU/VIB là người duyệt cuối cho từng mức A/B/C?

---

## PHỤ LỤC — Mẫu dữ liệu
Xem thư mục `templates/` trong repo:
- `SO_CHUAN_ITEMS.csv` — mẫu tab ITEMS
- `SO_CHUAN_QUY_TAC.csv` — mẫu tab QUY_TAC
- `SO_DU_AN.csv` — mẫu tab DU_AN
- `BOM_DU_AN.csv` — mẫu liên kết dự án ↔ Item
- `PHIEU_THAY_DOI.csv` — mẫu sổ Phiếu thay đổi chuẩn
- `MA_DXF.csv` — mẫu bảng ghép ký hiệu Layout DXF ↔ Mã Item

**Quy tắc đặt Mã Item đề xuất:** `[NHÓM]-[LOẠI]-[SỐ]` (+ hậu tố phiên bản khi cần phân biệt)
- NHÓM: `FAC` mặt tiền · `SGN` biển hiệu · `INT` nội thất cố định (Fitout) · `FUR` đồ rời · `LGT` đèn · `PRV` Privilege · `STD` Studio · `MAT` vật liệu hoàn thiện
- NHÓM MEP: `MEP-ELE` điện · `MEP-HVA` điều hòa, thông gió · `MEP-FPS` PCCC · `MEP-SEC` camera, an ninh, báo động · `MEP-ICT` mạng, IT (đèn giữ nhóm `LGT` vì vừa là MEP vừa là nhận diện thương hiệu)
- Nếu anh đã có hệ mã riêng thì dùng hệ của anh; bảng này chỉ là đề xuất.
- VD: `SGN-MAIN-01` biển chính mặt tiền, `INT-QGD-02` quầy giao dịch loại 2, `MAT-WALL-03` sơn tường màu chuẩn 03.
