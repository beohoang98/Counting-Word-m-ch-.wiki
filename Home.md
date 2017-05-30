Welcome to the Counting-Word-m-ch- wiki!
# Yêu cầu
Đây là đồ án học kỳ 2 của lớp 16CTT1.1 trường ĐH Khoa Học Tự nhiên TP.HCM.
[Xem đồ án](https://courses.fit.hcmus.edu.vn/pluginfile.php/63502/mod_resource/content/1/do.an.16ct22.pdf)
# Thành viên:
* Hoàng Dân An
* Nguyễn Phước An
# Ý tưởng và thuật toán
## Ý tưởng
1. ### đếm từ
* cắt input thành từng từ theo kí tự khoảng cách
* đếm
2. ### đếm từ đơn
* sử dụng các từ trên và đem so sánh từng từ có trong từ điển, nếu có thì từ đó có nghĩa, tức là từ đơn
3. ### đếm từ ghép
 * cắt các từ trong input
 * nối 2 từ liên tiếp nhau thành 1 từ
 * kiểm tra từ đó trong từ điển
4. ### đếm từ láy
 * do từ láy cũng là từ ghép nên ta sử dụng dữ liệu từ ghép sau khi tìm nó.
 * tách 2 từ đơn của từ ghép ra
 * tách mỗi từ đơn thành nguyên âm và phụ âm
 * kiểm tra sự giống nhau của phụ âm và nguyên âm
## Thuật toán
**1. Dữ liệu cần**
* Từ điển
* Danh sách nguyên âm (a, i, o,..)
* Danh sách phụ âm (b, c, p, ph, ...)
* Thứ tự từ điển ( {a â ă}, {b}, {c},..)

**2. Mô tả kết nối các dữ liệu**

