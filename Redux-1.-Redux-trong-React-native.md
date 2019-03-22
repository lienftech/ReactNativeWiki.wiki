![Tại sao cần dùng Redux](https://cdn-images-1.medium.com/max/800/1*XHMeHrC4tdwTSHWRalm_lQ.png)
 # Tại sao cần dùng Redux
React-native là một công cụ mạnh mẽ, giúp chúng ta giúp chúng ta dễ dàng quản lý và render View một cách dễ dàng. Nhưng nó lại bắt gặp một vấn đề lớn, đó là việc **quản lý dữ liệu**. Vấn đề này tỉ lệ thuận với độ lớn của dự án.
Khi dự án ngày càng lớn tức là chúng ta phải quản lí nhiều dữ liệu, nhiều state hơn.

Dữ liệu ở đây có thể là dữ liệu trả về từ server sau đó được lưu lại, hay có thể là dữ liệu được sinh ra trong quá trình vận hành ứng dụng mà chưa được đẩy lên server, cùng với đó là những UIState (active Routes, selected tabs, spinners, điều khiển phân trang) cũng sẽ ngày càng trở nên phức tạp. Chúng ta cần phải quản lí tất cả những dữ liệu đó trong khi khả năng của react-native rất giới hạn.
## 1. Quản lý dữ liệu trong react-native
Giả sử chúng ta có 1 ứng dụng mà các node như trong hình là tượng trưng cho một single page application được mô hình tree-node.
![Truyền dữ liệu trong React-native](https://cdn-images-1.medium.com/max/800/1*6Z045wEavIIcRgIkHYlhJA.png)

Khi muốn truyền dữ liệu, ta phải truyền qua lại lần lượt từng node một. Khi ứng dụng còn nhỏ ta hoàn toàn có thể làm điều này được, nhưng khi nó lớn dần lên thì việc quản lý dữ liệu như vậy rất khó khăn và tốn công sức.

Một vướng mắc đến từ khả năng **xử lý bất đồng bộ** của JavaScript (có thể hiểu nôm na **xử lí đồng bộ** là những dòng code sẽ chạy lần lượt từ đầu đến cuối. Ngược lại, **xử lí bất đồng bộ** là những xử lí mà đoạn code ở dưới có thể tiếp tục chạy mặc dù đoạn code ở trên chưa được xử lí hết và trả về kết quả) việc này dẫn tới một khó khăn chúng ta cần có một luồng xử lý rất khoa học và rõ ràng, nếu không muốn dữ liệu chưa xử lý xong mà View đã hiển thị rồi. Với một dự án lớn thì việc này vô cùng phức tạp. **Đó là lý do Flux và sau đó là Redux ra đời.**
## 2. Quản lý dữ liệu thông qua Redux
Và đây là giải pháp Redux đưa ra
![Quản lí dữ liệu thông qua Redux](https://cdn-images-1.medium.com/max/800/1*rIqP1BGb4jY2UK4qwDUBKQ.png)

Dữ liệu sẽ được lưu hết ở Store, cần thì lấy ra, muốn truyền dữ liệu ta chỉ cần conect với Store update data rồi truyền. So easy
##3. Nguyên lý hoạt động của Redux
### a.Khái niệm cốt lõi
Trong Redux, tất cả state sẽ được lưu trữ dưới dạng object thuần, như đây
```
{
  VuLongVu: [{
    value: 'handsome',
    describe: 'very handsome'
  }, {
    properties: 'Really very handsome',
    handsome: 'Unbelievable!'
  }],
  Others: 'Can't handsome like Vu'
}
```
Không có phương thức **setter** tránh sự thay đổi tùy tiện gây khó khăn cho việc debug. Ta chỉ có thể thay đổi thông qua dispatch(action).
### b. 3 nguyên tắc của Redux
- **Single source of truth**: State của toàn bộ ứng dụng được lưu trong trong 1 store duy nhất là 1 Object mô hình tree.
- **State is read-only**: Chỉ có 1 cách duy nhất để thay đổi state đó là dispatch một action (là 1 object mô tả những gì xảy ra)
- **Changes are made with pure functions**: Để chỉ rõ state tree được thay đổi bởi 1 action bạn phải viết pure reducers 
### c. Nguyên lý vận hành
![Nguyên lý vận hành redux](https://itexpertvn.com/wp-content/uploads/2019/01/redux-architecture.png)

**Action**: là một Object thuần mang 2 thuộc tính
```
{
  type: "KIEU_ACTION",
  payload: //tham số
}
```
**Reducers**: Reducer nhận vào 2 tham số: 1 state cũ và action được gửi lên sau đó trả về một state mới, ko làm thay đổi state cũ.
```
(previousState, action) => newState
```
**Store**: Store là 1 object lưu trữ state của toàn bộ ứng dụng có 3 phương thức sau:

- **getState()**: Giúp lấy ra state hiện tại
- **dispatch(action)**: Thực hiện gọi 1 action
- **subscrible(listener)**:Nó có vai trò cực quan trọng, luôn luôn lắng nghe xem có thay đổi gì ko rồi ngay lập tức cập nhật ra View


