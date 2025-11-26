===============================================
Air Quality Prediction and Pollution Analysis
===============================================


GIỚI THIỆU:
- Dự án này tập trung vào việc phân tích và dự đoán mức độ ô nhiễm không khí dựa trên dữ liệu khí tượng và phát thải, kết hợp với các kỹ thuật phân cụm và khai phá dữ liệu.


MỤC TIÊU CHÍNH:
- Dự đoán mức độ ô nhiễm không khí sử dụng các mô hình học sâu dựa trên dữ liệu khí tượng và lượng phát thải.
- Phân cụm để xác định các điểm nóng ô nhiễm (hotspots) trong không gian địa lý.
- Phát hiện các mẫu liên quan đến nguồn phát thải bằng kỹ thuật khai phá luật kết hợp (association rule mining).


DỮ LIỆU SỬ DỤNG:
- Air Quality Data in India (2015 - 2020): Bộ dữ liệu chứa dữ liệu chất lượng không khí và AQI (Chỉ số chất lượng không khí) theo giờ và theo ngày tại nhiều trạm khác nhau trên nhiều thành phố ở Ấn Độ.
- Nguồn dữ liệu: https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india


CẤU TRÚC DỰ ÁN:
final_project/
│── data/  		# dữ liệu ban đầu và dữ liệu sau khi xử lý
│── result/ 	# bản đồ phân cụm, tệp association_rules      
│── src/
│   ├── Preprocessing.ipynb       			# xử lý missing values
│   ├── EDA_and_Visualization.ipynb      	# EDA và trực quan hóa dữ liệu
│   ├── Prediction_AQI_Bucket.ipynb      	# mô hình phân lớp
│   ├── Prediction_AQI.ipynb 				# mô hình hồi quy
│   ├── Prediction_AQI_City.ipynb 			# mô hình hồi quy theo từng thành phố
│   ├── Clustering.ipynb 					# phân cụm
│   ├── Association_Rule.ipynb 			# khai phá luật liên kết
│── report/		# báo cáo dự án
│── readme.txt