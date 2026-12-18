# Báo cáo Quant V34 – dữ liệu phiên 2026-12-18

Xem trực tuyến: https://github.com/Juniorpaven/Quant-Agent-V32/blob/main/docs/BAO_CAO_MOI_NHAT.md | Cách đọc báo cáo: https://github.com/Juniorpaven/Quant-Agent-V32/blob/main/docs/CACH_DOC_BAO_CAO.md

## Tóm tắt nhanh

- **Việc cần làm hôm nay:** **Tạm dừng mua thêm E1VFVN30** (giữ tiền mặt, không bán phần đã có).
- **Thay đổi so với lần trước:** không có.
- **Cần chú ý:** 4 mã chậm công bố BCTC (mục 4); độ rộng thị trường yếu (13.3% mã trên MA200); biến động bình thường.
- Danh sách mã chất lượng (mục 3) chỉ để tham khảo, không phải khuyến nghị mua.

## 0. Thay đổi so với báo cáo trước

Không có thay đổi: tín hiệu MA200, danh sách đạt lọc và tình trạng BCTC giữ nguyên.

## 1. Tầng 3: luật thị trường

- VN-Index **1643.33**, MA200 **1769.18** (-7.11%), đã dưới MA200 61 phiên liên tiếp.
- **Hướng dẫn: VN-Index dưới MA200: tạm dừng mua thêm lõi (giữ tiền mặt), không bán. Mua lại khi VN-Index vượt MA200.**

Chỉ báo tham khảo (backtest cho thấy không cải thiện lợi suất so với luật MA200, không dùng để ra quyết định):

| Chỉ báo | Giá trị | Cách hiểu |
| --- | ---: | --- |
| Độ rộng: % mã trên MA200 (113 mã thanh khoản) | 13.3% | yếu |
| Độ rộng: % mã trên MA50 | 20.4% | yếu |
| Biến động 20 phiên (năm hóa) | 17.5% (gấp 1.0 lần trung vị 1 năm) | bình thường |
| Cách đỉnh 52 tuần | -14.8% | điều chỉnh vừa |
| Giá trị giao dịch thị trường (20 phiên) | gấp 0.89 lần trung vị 1 năm | bình thường |
| Mức kéo xa MA200 | -7.1% | không kéo xa |
| Mã đang chạy nóng (tăng ≥30% trong 3 tháng hoặc ≥100% trong 12 tháng) | 3.5% (4 mã) | ít |
| Phân kỳ độ rộng (chỉ số gần đỉnh 52 tuần nhưng dưới 40% mã trên MA50) | Không | chưa |
| **Thị trường hưng phấn** (giao dịch ≥1,5 lần và cao hơn MA200 ≥10%) | Không | chưa |

Hai dòng cuối (chạy nóng, hưng phấn) là chỉ báo kiểu đảo ngược: tin tốt dồn dập, giao dịch bùng nổ và giá chạy xa thường xuất hiện khi giá đã tăng nhiều. Backtest 2010–2026 **chưa thấy giá trị dự báo**: mã chạy nóng không tăng thấp hơn đáng kể sau 3, 6, 12 tháng (chênh −0,1; 0,0; −2,4 điểm, khoảng tin cậy chứa 0); cờ hưng phấn không dự báo lợi suất thấp và luật tạm dừng mua theo cờ này không cải thiện (−0,02 đến −0,11 điểm CAGR). Chỉ để tham khảo, không dùng để ra quyết định.

## 2. Tầng 1: lõi và phân bổ

- Lõi **100% E1VFVN30** (mua đều hằng tháng). Vệ tinh đã bỏ vì backtest không cải thiện (xem mục 6).
- VN-Index dưới MA200: tạm dừng mua thêm lõi (giữ tiền mặt), không bán. Mua lại khi VN-Index vượt MA200.
- Chưa có `data/vi_the.json` nên không có bảng vị thế và tỷ lệ tiền mặt (không có dữ liệu).

## 3. Tầng 2: danh sách chất lượng (chỉ theo dõi)

Có **18/113** mã thanh khoản qua các phép thử tự động (dòng tiền kinh doanh, phải thu và tồn kho, lãi bất thường, nợ vay, cổ tức tiền thật, BCTC không quá cũ; bán ròng nội bộ chỉ là cờ cảnh báo ⚠, không loại mã; ngân hàng có bộ riêng). Backtest dài hạn (2010–2026, 866 mã gồm cả mã đã hủy niêm yết) cho thấy lõi chọn mã **ngang** chuẩn mua đều có cổ tức, chưa có ý nghĩa thống kê: đây là danh sách theo dõi, không phải khuyến nghị mua. Chưa đánh giá: ý kiến kiểm toán thật, cầm cố/ký quỹ (không có nguồn dữ liệu).

| Mã | Ngành | Điểm | ROE TB (%) | Cổ tức tiền (năm/5) | Tăng 3 tháng | Tăng 12 tháng | Đà tăng | Phép thử đạt/đánh giá được |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| NT2 | Điện, nước & xăng dầu khí đốt | 0.84 | 14.4 | 5 | +14.2% | +3.9% | bình thường | 9/9 |
| MBB | Ngân hàng | 0.8 | 20.7 | 4 | -12.1% | -6.7% | bình thường | 6/6 |
| CTG | Ngân hàng | 0.7 | 21.6 | 2 | -4.8% | -12.8% | bình thường | 6/6 |
| ACB | Ngân hàng | 0.63 | 16.9 | 4 | -11.6% | -2.4% | bình thường | 6/6 |
| TCB | Ngân hàng | 0.61 | 15.0 | 3 | -6.0% | -3.3% | bình thường | 6/6 |
| SHB | Ngân hàng | 0.59 | 18.2 | 2 | -12.1% | -34.9% | bình thường | 6/6 |
| BID | Ngân hàng | 0.54 | 18.1 | 3 | -19.0% | -14.4% | bình thường | 6/6 |
| GAS | Điện, nước & xăng dầu khí đốt | 0.54 | 19.0 | 5 | -18.1% | +16.8% | bình thường | 9/9 |
| BVH | Bảo hiểm | 0.51 | 9.6 | 5 | -24.2% | +1.4% | bình thường | 8/8 |
| VNM ⚠ | Thực phẩm và đồ uống | 0.5 | 26.2 | 5 | -7.3% | -6.9% | bình thường | 8/9 |
| MWG | Bán lẻ | 0.49 | 13.4 | 5 | -2.1% | -8.2% | bình thường | 9/9 |
| ANV | Thực phẩm và đồ uống | 0.47 | 11.8 | 5 | +13.9% | -31.3% | bình thường | 9/9 |

## 4. Dữ liệu: BCTC mới và mã chậm công bố

- BCTC mới công bố trong 7 ngày: không có.
- Mã chậm công bố (quá hạn quý +45 ngày hoặc năm +90 ngày, đang niêm yết): BNA (kỳ cuối Q2/2026, cần Q3/2026), CAP (kỳ cuối Q2/2026, cần Q3/2026), ECI (kỳ cuối Q3/2025, cần Q3/2026), FID (kỳ cuối Q2/2026, cần Q3/2026). Chậm nộp BCTC là một dấu hiệu cảnh báo.
- Dữ liệu BCTC cập nhật lần cuối: 2026-12-18T09:10:39.054628+00:00.
- Giá: 166 mã tải mới từ Entrade, 0 mã dùng dữ liệu đã lưu; theo dõi 164 mã đang niêm yết.

## 5. Lời bình

Không có lời bình (không có khóa Gemini hoặc lỗi gọi mô hình).

## 6. Tình trạng các tầng

| Tầng | Trạng thái | Kết quả backtest |
| --- | --- | --- |
| 1. Lõi | Dùng: E1VFVN30 mua đều hằng tháng | Chuẩn so sánh |
| 2. Chọn mã | Chỉ theo dõi | Ngang chuẩn có cổ tức (2010→nay: +0,52 điểm %/năm, khoảng tin cậy [−3,4; +4,7]) |
| 3. Luật thị trường | Dùng: tạm dừng mua khi dưới MA200 | CAGR ngang chuẩn, giảm MDD ở đợt giảm lớn |
| 4. Vệ tinh Wyckoff | Đã bỏ | Không cải thiện, chi phí cao hơn |

_Công cụ nghiên cứu cá nhân, không phải tư vấn đầu tư._
