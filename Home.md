# Chào mừng đến với dự án hỗ trợ chuyển ngữ trò chơi
Mình đang cố phát triển một dự án hỗ trợ dịch nhanh một số tệp định dạng trong trò chơi
# Controller (điều khiển):
Lớp `class GuiMain(tk.Tk):` kết nối các đối tượng trong chương trình
# View (hiển thị):
Dùng tkinter trong python để hiển thị

Thư viện `View` trong thư mục `SupTransEnToVI\View` xử lý các vấn đề về hiển thị
- `class MenuBar`: Xử lý hiển thị menubar
- `class SearchFrame`: Xử lý hiển thị phần tìm kiếm
- `class TreeViewFrame`: Xử lý hiển thị danh sách kết quả tìm kiếm (treeview)
- `class ManualDataFrame`: Xử lý hiển thị dữ liệu nhập tay, chỉnh sửa dữ liệu trong cơ sở dữ liệu

Thư viện `Dialog` trong thư mục `SupTransEnToVI\View\Dialog` xử lý hiển thị hộp thoại giao tiếp
# Model (dữ liệu):
Hiện tại mình chỉ hỗ trợ kết nối với sqlite3

Thư viện `Db` trong thư mục `SupTransEnToVI\Model\Db` xử lý các vấn đề kết nối đến cơ sở dữ liệu

Thư viện `File` trong thư mục `SupTransEnToVI\Model\File` xử lý các vấn đề về đọc ghi tệp tin

`class TransEngToVie`: Xử lý vấn đề về dịch thuật
