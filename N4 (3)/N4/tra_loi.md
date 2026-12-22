Là phần tử <p class="site-name">Nha khoa Răng Xinh</p> .Vì phần đầu trang có `header { position: sticky; z-index: 10 }`, nên lớp phủ không có thứ tự cao hơn không thể che phần tử đầu trang theo yêu cầu.
Nếu bỏ position khỏi .dialog, nút "Đóng" sẽ không cố định ở hộp vì .close-link có position: absolute theo phần tử cha gần nhất là .overlay .
