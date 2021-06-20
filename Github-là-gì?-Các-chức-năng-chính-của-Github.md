
## Giới thiệu github là gì?

GitHub là một dịch vụ nổi tiếng cung cấp kho lưu trữ mã nguồn Git cho các dự án phần mềm. Github có đầy đủ những tính năng của Git, ngoài ra nó còn bổ sung những tính năng về social để các developer tương tác với nhau.

Vài thông tin về GIT:
* Là công cụ giúp quản lý source code tổ chức theo dạng dữ liệu phân tán.
* Giúp đồng bộ source code của team lên 1 server.
* Hỗ trợ các thao tác kiểm tra source code trong quá trình làm việc (diff, check modifications, show history, merge source, …)

GitHub có 2 phiên bản: miễn phí và trả phí. Với phiên bản có phí thường được các doanh nghiệp sử dụng để tăng khả năng quản lý team cũng như phân quyền bảo mật dự án. Còn lại thì phần lớn chúng ta đều sử dụng Github với tài khoản miễn phí để lưu trữ source code.

Github cung cấp các tính năng social networking như feeds, followers, và network graph để các developer học hỏi kinh nghiệm của nhau thông qua lịch sử commit. Nếu một comment để mô tả và giải thích một đoạn code. Thì với Github, commit message chính là phần mô tả hành động mà bạn thực hiện trên source code.

Github trở thành một yếu tố có sức ảnh hưởng lớn trong cộng động nguồn mở. Cùng với Linkedin, Github được coi là một sự thay thế cho CV của bạn. Các nhà tuyển dụng cũng rất hay tham khảo Github profile để hiểu về năng lực coding của ứng viên.

## Các chức năng chính trong github
### 1. GitHub Repository

> Trong GitHub, repository là kho lưu trữ, chứa toàn bộ dữ liệu thông tin, hình ảnh, video, bảng biểu… và các thay đổi trong quá trình thực hiện dự án. Có nhiều hình thức khác nhau để bạn tự tổ chức kho lưu trữ của mình, GitHub sẽ cho phép lập trình viên chọn một trong hai loại kho lưu trữ là Local Repository hoặc Remote Repository.

> Repository ở local là kho lưu trữ để chia sẻ giữa nhiều người và bố trí trên server chuyên dụng. Repository ở server là kho lưu trữ trên máy tính cá nhân, dành cho một người dùng.

> Để tạo một repository trên GitHub bạn làm như sau:

> * Đăng ký một tài khoản GitHub bằng cách click vào “Sign up for GitHub”.
> * Sau khi đăng ký và kích hoạt thành công. Bạn bắt đầu tạo mới một project với “Start a new project”.

![](https://wiki.matbao.net/wp-content/uploads/2019/09/github-la-gi-cach-su-dung-github-1.png)

> * Nhập tên Repositoty và nhấn nút “Create Repository”.

> * Theo mặc định thì repository để là public. Tức là ai cũng có thể xem được repo này. Muốn quản lý nội bộ thì chọn Private.

> * Bạn có thêm một README file để giới thiệu repo kèm với một file .gitignore. Github đã có sẵn template .gitignore cho bạn, cứ chọn một template phù hợp với mã nguồn dự án là được.

> * Khi đã có repository, bạn có thể clone, pull, push… source code của mình.

### 2. Issues

> Chức năng này sẽ cung cấp một giao diện giống như một tấm bảng dùng để quản lý và theo dõi tiến độ dự án trong Agile (Scrum/Kanban). Nếu đã từng sử dụng Zenhub hoặc Trello, bạn sẽ thấy Projects rất dễ dàng để bắt đầu và mỗi issue sẽ có thêm mục Project nhằm thể hiện đang ở cột nào của Project nào, như hình ở dưới là ticket đang ở cột "In Progress" trong project Big Query (Đáng buồn là chúng ta không thẻ edit trạng thái Project của issue trong này).

### 3. Pull Request
> Pull request có nghĩa là bạn thông báo với những người khác rằng bạn đã đẩy những thay đổi của Branch lên Repository tổng (master respository). Các cộng tác viên của repository này ẽ có chấp nhật hoặc từ chối pull request này. Khi nó được mở ra, bạn có thể thảo luận và xem lại công việc với những người cùng làm khác.

> Các bước để tạo một pull request trong GitHub là:

> 1. Chuyển tới repository và tìm menu branch
> 2. Trong branch menu, chọn branch chứa thay đổi của bạn
> 3. Nhấn vào nút New pull request bên cạnh menu branch
> 4. Thêm tiêu đề và mô tả vào pull request của bạn
> 5. Nhấn nút Create pull request

### 4. Wiki

> Bạn có thể lưu trữ tài liệu cho kho lưu trữ của mình trong wiki để những người khác có thể sử dụng và đóng góp cho dự án của bạn.

> Wiki có sẵn trong các kho công khai với GitHub Miễn phí và GitHub Miễn phí cho các tổ chức, và trong các kho công khai và riêng tư với GitHub Pro, GitHub Team, GitHub Enterprise Cloud và GitHub Enterprise Server. Để biết thêm thông tin, hãy xem "Sản phẩm của GitHub."

### 5. Project

> Các bảng dự án trên GitHub giúp bạn sắp xếp và sắp xếp thứ tự ưu tiên cho công việc của mình. Bạn có thể tạo bảng dự án cho công việc cụ thể, lộ trình toàn diện hoặc thậm chí phát hành danh sách kiểm tra. Với bảng dự án, bạn có thể linh hoạt tạo quy trình làm việc tùy chỉnh phù hợp với nhu cầu của mình.

> Bảng project được tạo thành từ các vấn đề, yêu cầu kéo và ghi chú được phân loại thành thẻ trong các cột bạn chọn. Bạn có thể kéo và thả hoặc sử dụng phím tắt để sắp xếp lại thứ tự các thẻ trong một cột, di chuyển thẻ từ cột này sang cột khác và thay đổi thứ tự của các cột.

> Bạn có thể tạo ghi chú trong các cột để làm lời nhắc nhiệm vụ, tham chiếu đến các vấn đề và lấy yêu cầu từ bất kỳ kho lưu trữ nào trên GitHub hoặc để thêm thông tin liên quan đến bảng dự án. Bạn có thể tạo thẻ tham chiếu cho bảng dự án khác bằng cách thêm liên kết vào ghi chú. Nếu ghi chú không đủ cho nhu cầu của bạn, bạn có thể chuyển nó thành một vấn đề. Để biết thêm thông tin về cách chuyển đổi ghi chú của ban dự án thành các vấn đề, hãy xem "Thêm ghi chú vào bảng dự án".

### 6. Mã Markdown

> Markdown là ngôn ngữ đánh dấu văn bản được tạo ra bởi John Gruber, sử dụng cú pháp khá đơn giản và dễ hiểu, dễ nhớ. Nếu nắm vững các cú pháp của Markdown bạn có thể trình bày bài viết của mình một cách mạch lạc, ấn tượng mà không mất nhiều thời gian. Bài viết dưới đây sẽ hướng dẫn để bạn có thể hiểu và sử dụng được ngay những cú pháp đó.

> Thanh công cũ Markdown trên github

![image](https://user-images.githubusercontent.com/82008946/122685854-38549180-d238-11eb-820f-39e9914b6fc2.png)

Done.

