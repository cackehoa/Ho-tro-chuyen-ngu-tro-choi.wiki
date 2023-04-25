# Chào mừng đến với dự án hỗ trợ chuyển ngữ trò chơi
Mình đang cố phát triển một dự án hỗ trợ dịch nhanh một số tệp định dạng trong trò chơi
# Sử dụng tkinter làm giao diện
Lớp `class GuiMain(tk.Tk):` kết nối các đối tượng trong chương trình

Thư viện `View` trong thư `SupTransEnToVI\View` xử lý các vấn đề về hiển thị
- `class MenuBar`: Xử lý hiển thị menubar
- `class SearchFrame`: Xử lý hiển thị phần tìm kiếm
- `class TreeViewFrame`: Xử lý hiển thị danh sách kết quả tìm kiếm (treeview)
- `class ManualDataFrame`: Xử lý hiển thị dữ liệu nhập tay, chỉnh sửa dữ liệu trong cơ sở dữ liệu

Thư viện `Dialog` trong thư mục `SupTransEnToVI\View\Dialog` xử lý hiển thị hộp thoại giao tiếp