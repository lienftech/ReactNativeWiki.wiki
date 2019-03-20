# I.Khái niệm
Higher-order component (HOC) là một kỹ thuật nâng cao trong React được sử dụng trong việc sử dụng lại các component.
HOCs không là một phần trong React API.Nó là một pattern xuất hiện từ những thành phần đặc tính của React. Thường được implement như một function, mà về cơ bản, là một class factory.Một higher-order component là một một function nhận vào một component như một đối số và trả về "phiên bản mở rộng" của component đó.
![demo_3](file:///C:/Users/sonle/OneDrive/Desktop/Screenshot_4.png)

## Sử dụng HOC
* Có 2 cách implement HoC thường thấy trong React: Props Proxy (PP) và Inheritance Inversion (II). Cả 2 cách cho phép các cách khác nhau để thao tác với WrappedComponent.

