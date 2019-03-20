# I. Khai báo cú pháp
Component và Purecomponent là 2 dạng component thường gặp. Cả 2 có đầy đủ các life cycle để ta có thể tạo ra các code logic xử lý đặc thù trước hoặc sau khi render. Component dạng này được khai báo với cú pháp như sau:

![demo_5](file:///C:/Users/sonle/OneDrive/Desktop/Screenshot_5.png)
## II.Component và PureComponent có một sự khác biệt
* Khi props hoặc state thay đổi, PureComponent sẽ làm một shallow comparison (so sánh nông) trên cảm props và state. Component trên mặt khác sẽ không so sánh props và state của hiện tại với tương lai. Như vậy, component sẽ re-render bởi mặc định bất cứ khi nào shouldComponentUpdate gọi.
* PURE COMPONENT là một trong những cách quan trọng nhất để tối ưu hóa các ứng dụng React. Việc sử dụng React Component giúp tăng hiệu suất đáng kể vì nó làm giảm số lượng hoạt động kết xuất trong ứng dụng.
PureComponenthoàn toàn giống như Component ngoại trừ việc nó xử lý shouldComponentUpdatephương thức cho bạn. Khi đạo cụ hoặc trạng thái thay đổi, PureComponentsẽ làm một so sánh nông trên cả đạo cụ và trạng thái. Component mặt khác sẽ không so sánh các props và state hiện tại với hộp tiếp theo. Do đó, thành phần sẽ kết xuất lại theo mặc định bất cứ khi nào shouldComponentUpdateđược gọi.

