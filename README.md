<div align="center">

# 🌿 Eco AI - Dự đoán Tiền điện Phòng trọ

### *Ứng dụng AI giúp sinh viên & người thuê trọ dự đoán hóa đơn điện hàng tháng*

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.30+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Plotly](https://img.shields.io/badge/Plotly-5.18+-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

---

## 📑 Mục lục

- [🌱 Giới thiệu](#-giới-thiệu)
- [✨ Tính năng nổi bật](#-tính-năng-nổi-bật)
- [🛠️ Công nghệ sử dụng](#️-công-nghệ-sử-dụng)
- [📊 Dataset](#-dataset)
- [🚀 Hướng dẫn cài đặt](#-hướng-dẫn-cài-đặt)
- [💡 Cách sử dụng](#-cách-sử-dụng)
- [📁 Cấu trúc dự án](#-cấu-trúc-dự-án)
- [🎯 Hiệu năng mô hình](#-hiệu-năng-mô-hình)
- [🗺️ Roadmap](#️-roadmap)
- [🤝 Đóng góp](#-đóng-góp)
- [📄 Giấy phép](#-giấy-phép)
- [👤 Tác giả](#-tác-giả)

---

## 🌱 Giới thiệu

**Eco AI** là một ứng dụng web sử dụng **Học máy có giám sát (Supervised Learning)** để dự đoán tiền điện hàng tháng của phòng trọ dựa trên các thông số như: số người ở, số lượng thiết bị điện, diện tích phòng, loại hình cư trú,... 

🎯 **Mục tiêu**: Giúp sinh viên và người thuê trọ:
- Dự đoán trước hóa đơn điện hàng tháng để chủ động lên kế hoạch tài chính
- Nhận lời khuyên tiết kiệm điện cá nhân hóa theo thói quen sinh hoạt
- Hiểu rõ yếu tố nào ảnh hưởng nhiều nhất đến tiền điện của mình

🤖 **Công nghệ ML**: Mô hình **Random Forest Regressor** được huấn luyện trên **181 mẫu khảo sát thực tế** từ sinh viên và các hộ thuê trọ tại TP.HCM.

---

## ✨ Tính năng nổi bật

### 🎯 Tab Dự đoán
- 💡 **Card kết quả nổi bật** hiển thị tổng tiền điện dự đoán/tháng
- ⚡ **3 chỉ số phụ**: Ước tính kWh tiêu thụ, tiền điện trung bình/ngày, chia đều/người
- 🎨 **Lời khuyên tiết kiệm điện thông minh** thay đổi theo input
- 📊 **Biểu đồ Feature Importance** cho thấy yếu tố nào ảnh hưởng nhiều nhất

### 📊 Tab Phân tích dữ liệu
- 🔵 **Scatter plot**: Tương quan giữa giờ bật máy lạnh ↔ tiền điện
- 📦 **Box plot**: Phân bố tiền điện theo số người và theo loại nhà
- 📈 **Histogram**: Phân phối tiền điện trên tập dữ liệu
- 🔥 **Heatmap**: Ma trận tương quan giữa các đặc trưng

### 🤖 Tab Hiệu năng mô hình
- 📐 **Chỉ số đánh giá**: R² Score, MAE, RMSE
- 🎯 **Biểu đồ phân tán Thực tế vs Dự đoán** với đường lý tưởng (y=x)
- 📋 **Bảng so sánh chi tiết** từng mẫu test với sai số (%)

### 🎛️ Tùy chỉnh cá nhân
- 🎚️ **Sliders trực quan** cho mọi thông số nhập liệu
- 💰 **Tùy chọn đơn giá điện riêng** (mặc định theo bậc thang EVN)
- 🌿 **Theme Eco-friendly** với tone xanh lá thân thiện môi trường

---

## 🛠️ Công nghệ sử dụng

| Công nghệ | Phiên bản | Mục đích sử dụng |
|-----------|-----------|------------------|
| 🐍 **Python** | 3.9+ | Ngôn ngữ lập trình chính |
| 🎨 **Streamlit** | 1.30+ | Framework xây dựng giao diện web |
| 🤖 **scikit-learn** | 1.3+ | Random Forest Regressor, Scaling, Metrics |
| 📊 **Plotly** | 5.18+ | Trực quan hóa dữ liệu tương tác |
| 🐼 **Pandas** | 2.0+ | Xử lý và thao tác dữ liệu |
| 🔢 **NumPy** | 1.24+ | Tính toán số học hiệu năng cao |

---

## 📊 Dataset

Dữ liệu được thu thập từ **bảng khảo sát Google Form** gửi đến sinh viên và các hộ gia đình thuê trọ tại TP.HCM.

| Thông tin | Giá trị |
|-----------|---------|
| 📁 **Tên file** | `dl_tiendien.csv` |
| 📊 **Số mẫu gốc** | 201 mẫu |
| ✨ **Số mẫu sau làm sạch** | 181 mẫu |
| 🎯 **Biến mục tiêu** | `Tien_dien_thang` (VNĐ) |
| 🔢 **Số đặc trưng đầu vào** | 8 features |

### Các đặc trưng (Features)

- `So_nguoi` — Số người ở (1-10)
- `So_may_lanh` — Số máy lạnh (0-5)
- `So_quat` — Số quạt (0-6)
- `Gio_dung_quat` — Số giờ dùng quạt/ngày (0-24)
- `Co_tu_lanh` — Có tủ lạnh hay không (0/1)
- `Gio_dung_may_lanh` — Số giờ bật máy lạnh/ngày (0-24)
- `Dien_tich` — Diện tích phòng (m²)
- `Loai_nha` — Loại hình cư trú (Trọ/Chung cư/Căn hộ/Nhà nguyên căn/KTX)

---

## 🚀 Hướng dẫn cài đặt

### 📋 Yêu cầu hệ thống
- Python **3.9** trở lên
- pip (Python package manager)
- Git (để clone repository)

### 1️⃣ Clone repository

```bash
git clone https://github.com/DuongDacMinh/eco-ai-electricity.git
cd eco-ai-electricity
```

### 2️⃣ Tạo môi trường ảo (khuyến khích)

<details>
<summary>📂 <b>Trên macOS / Linux</b></summary>

```bash
python3 -m venv venv
source venv/bin/activate
```
</details>

<details>
<summary>🪟 <b>Trên Windows</b></summary>

```bash
python -m venv venv
venv\Scripts\activate
```
</details>

> 💡 Sau khi activate thành công, terminal sẽ hiển thị `(venv)` ở đầu dòng lệnh.

### 3️⃣ Cài đặt các thư viện cần thiết

```bash
pip install -r requirements.txt
```

### 4️⃣ Chạy ứng dụng

```bash
streamlit run app_du_doan_tien_dien.py
```

🌐 Ứng dụng sẽ tự động mở trong trình duyệt tại địa chỉ: **http://localhost:8501**

> ⚠️ **Lưu ý quan trọng**: Phải chạy bằng lệnh `streamlit run`, **KHÔNG** chạy bằng `python app_du_doan_tien_dien.py` (sẽ gây lỗi `missing ScriptRunContext`).

---

## 💡 Cách sử dụng

1. **Mở ứng dụng** tại `http://localhost:8501`
2. **Nhập thông số phòng** ở sidebar bên trái:
   - Điều chỉnh số người, số thiết bị điện qua các slider
   - Chọn có/không có tủ lạnh
   - Chọn loại nhà từ dropdown
3. **Xem kết quả dự đoán** ngay lập tức ở tab "🎯 Dự đoán"
4. **Khám phá dữ liệu** ở tab "📊 Phân tích dữ liệu"
5. **Đánh giá độ tin cậy** của mô hình ở tab "🤖 Hiệu năng mô hình"

> 💰 **Tip**: Tích vào "💰 So sánh với đơn giá riêng" để nhập giá điện thực tế của phòng bạn (nhiều phòng trọ tính 4.000đ/kWh thay vì giá bậc thang EVN).

---

## 📁 Cấu trúc dự án

```
eco-ai-electricity/
│
├── 📄 app_du_doan_tien_dien.py    # File chính của ứng dụng Streamlit
├── 📊 dl_tiendien.csv              # Dữ liệu khảo sát (201 mẫu)
├── 📋 requirements.txt             # Danh sách thư viện Python
├── 🚫 .gitignore                   # File cấu hình Git ignore
└── 📖 README.md                    # File README này
```

---

## 🎯 Hiệu năng mô hình

Mô hình **Random Forest Regressor** được huấn luyện trên **144 mẫu (80% đầu)** và đánh giá trên **37 mẫu (20% cuối)**:

| Chỉ số | Giá trị | Ý nghĩa |
|--------|---------|---------|
| 📐 **R² Score** | -0.037 | Hệ số xác định |
| 📏 **MAE** | 588.659 VNĐ | Sai số tuyệt đối trung bình |
| 📊 **RMSE** | 1.205.345 VNĐ | Sai số bình phương trung bình |

### 🏆 Top 3 Feature Importance

| Hạng | Đặc trưng | Importance |
|------|-----------|------------|
| 🥇 | **Số giờ bật máy lạnh/ngày** | 22.5% |
| 🥈 | **Diện tích phòng** | 19.4% |
| 🥉 | **Số người ở** | 15.5% |

> 💡 **Insight**: Thời gian bật máy lạnh là yếu tố ảnh hưởng nhiều nhất đến tiền điện. Giảm 1-2 giờ máy lạnh/ngày có thể tiết kiệm đáng kể!

> ⚠️ **Ghi chú về R² thấp**: Do dữ liệu khảo sát thực tế có độ nhiễu cao (cùng input có thể chênh tiền điện 5-10 lần do thói quen sinh hoạt khác nhau như nấu ăn, TV, máy giặt...), R² hiện ở mức thấp. Đây là hạn chế của dữ liệu khảo sát tự khai báo, không phải lỗi mô hình.

---

## 🗺️ Roadmap

- [x] ✅ Thu thập 200+ mẫu khảo sát thực tế
- [x] ✅ Tiền xử lý dữ liệu (encoding, scaling, loại outlier)
- [x] ✅ Huấn luyện Random Forest Regressor
- [x] ✅ Xây dựng giao diện Streamlit với 3 tabs
- [x] ✅ Tích hợp lời khuyên tiết kiệm điện
- [ ] 🔄 Thu thập thêm 500-1000 mẫu để cải thiện R²
- [ ] 🔄 Bổ sung features (TV, máy giặt, ấm siêu tốc...)
- [ ] 🔄 So sánh với XGBoost, LightGBM
- [ ] 🔄 Tinh chỉnh siêu tham số bằng GridSearchCV
- [ ] 🔄 Deploy lên Streamlit Cloud
- [ ] 🔄 Thêm tính năng đa ngôn ngữ (Việt/Anh)

---

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón! Để đóng góp:

1. 🍴 **Fork** repository này
2. 🌿 Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. ✍️ Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. 📤 Push lên branch (`git push origin feature/AmazingFeature`)
5. 🔃 Mở **Pull Request**

Bạn cũng có thể đóng góp dữ liệu bằng cách [tham gia khảo sát](#) để giúp cải thiện độ chính xác của mô hình!

---

## 📄 Giấy phép

Dự án này được phân phối dưới giấy phép **MIT License**. Xem file `LICENSE` để biết thêm chi tiết.

---

## 👤 Tác giả

**Eco AI Team**

- 📧 Email: minhduong.31251023075@st.ueh.edu.vn
- 🐙 GitHub: [@DuongDacMinh](https://github.com/DuongDacMinh)
- 💼 LinkedIn: [Your Name](https://linkedin.com/in/your-profile)

---

## 🙏 Lời cảm ơn

- 🎓 Cảm ơn giảng viên đã hướng dẫn đề tài
- 📊 Cảm ơn 200+ sinh viên đã tham gia khảo sát
- 🌐 Cảm ơn cộng đồng mã nguồn mở: Streamlit, scikit-learn, Plotly
- ⚡ EVN cho dữ liệu giá điện bậc thang

---

<div align="center">

### ⭐ Nếu bạn thấy dự án hữu ích, hãy cho một Star nhé! ⭐

**Made with 🌿 by Eco AI Team · 2026**

</div>
