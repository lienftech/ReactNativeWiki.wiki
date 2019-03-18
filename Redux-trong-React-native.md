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
    text: 'handsome',
    describe: 'very handsome'
  }, {
    text: 'Exercise',
    completed: false
  }],
  visibilityFilter: 'SHOW_COMPLETED'
}
```






