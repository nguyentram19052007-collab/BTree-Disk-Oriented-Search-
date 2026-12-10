BÁO CÁO TIẾN ĐỘ TUẦN 1 — ĐỒ ÁN CUỐI KỲ

Học phần: Cấu trúc dữ liệu và giải thuật (Data Structures and Algorithms – DSA) 
Mã lớp học phần: DASA240179E_01FIE
Giảng viên hướng dẫn (GVHD): ThS. Huỳnh Xuân Phụng
Đề tài: B-Tree for Disk-Oriented Search
Repository: https://github.com/nguyentram19052007-collab/BTree-Disk-Oriented-Search-
Trạng thái: Hoàn thành giai đoạn tìm hiểu và lập kế hoạch.

1. Giới thiệu đề tài

Dự án tập trung xây dựng cấu trúc dữ liệu B-Tree nhằm tối ưu các thao tác tìm kiếm và quản lý dữ liệu trên bộ nhớ ngoài (Disk-Oriented Search).

B-Tree là cây tìm kiếm nhiều nhánh, trong đó mỗi Node có thể chứa nhiều khóa và nhiều con trỏ đến các Node con. Cấu trúc này giúp giảm chiều cao cây, từ đó hạn chế số lần truy cập ổ đĩa khi xử lý dữ liệu lớn.

Các thành phần chính của B-Tree bao gồm:

BTree: Quản lý toàn bộ cây và các thao tác Insert, Search, Delete.

BTreeNode: Đại diện cho một Node trong cây.

Keys: Danh sách khóa được sắp xếp tăng dần.

Children: Danh sách con trỏ đến các Node con.

IsLeaf: Xác định Node có phải Node lá hay không.

Mục tiêu của đề tài là vận dụng kiến thức DSA để xây dựng B-Tree, duy trì tính cân bằng và đánh giá hiệu quả tìm kiếm thông qua số lần truy cập Disk Block.

2. Các nội dung đã thực hiện trong tuần 1

2.1. Phân tích bài toán và lựa chọn cấu trúc dữ liệu

Lựa chọn B-Tree vì cấu trúc này cho phép lưu nhiều khóa trong một Node, duy trì cây cân bằng và giảm số lần truy cập bộ nhớ ngoài so với các cấu trúc cây tìm kiếm thông thường.

Với B-Tree Order 4:

Mỗi Node có tối đa 4 con.

Mỗi Node có tối đa 3 khóa.

Các khóa trong Node được sắp xếp tăng dần.

Tất cả Node lá nằm cùng một mức.

2.2. Mô phỏng hoạt động bằng tay (Hand Simulation)

Sử dụng B-Tree Order 4 với dãy dữ liệu: 10, 20, 5, 6, 12, 30, 7, 17.

Thực hiện các thao tác:

Chèn 10, 20, 5: Root đạt tối đa 3 khóa.

Chèn 6: Tách Root, đưa khóa 10 lên làm Root mới.

Chèn 12, 30, 7: Tiếp tục bổ sung khóa vào các Node phù hợp.

Chèn 17: Tách Node con phải, đưa khóa 20 lên Node cha.

Xóa 30: Thực hiện Redistribution để khôi phục tính chất B-Tree.

Kết quả sau khi chèn: Root [10, 20], các Node con [5, 6, 7], [12, 17], [30].

Kết quả sau khi xóa 30: Root [10, 17], các Node con [5, 6, 7], [12], [20].

2.3. Lập kế hoạch kiểm thử (Test Plan)

Xác định các trường hợp cần kiểm tra:

Insert: Chèn dữ liệu tăng dần, giảm dần và gây Split.

Search: Tìm khóa tồn tại và không tồn tại.

Delete: Xóa khóa tại Node lá, Node trong và kiểm tra Redistribution, Merge.

Edge Cases: Cây rỗng, một phần tử, dữ liệu trùng lặp.

Randomized Testing: Ít nhất 10.000 thao tác mỗi lần chạy thử, kiểm tra các tính chất của cây sau mỗi thao tác.

Performance Testing: Thử nghiệm với 100.000 đến 1.000.000 phần tử và so sánh nhiều giá trị Order m.
