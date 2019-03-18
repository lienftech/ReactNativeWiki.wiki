**# 1.Component.**

-props là một dữ liệu immutable. Các component nhận props từ component cha. Bạn không được thay đổi giá trị của props trong các component này mà chỉ được phép đọc giá trị ra thôi. Trong React thì dữ liệu sẽ đi theo một chiều, có nghĩa là từ component cha => các component con.

-state là dữ liệu nội bộ của một Component, trong khi props là dữ liệu được truyền cho Component. Chính vì vậy chúng ta hoàn toàn có thể thay đổi state, và coi nó là một kiểu dữ liệu mutable.

**## 2. Component lifecycle**



**Mounting:**
# constructor(props)

Hàm khởi tạo này là hàm đầu tiên được gọi khi một Component được tạo ra.

#  componentWillMount()

Khi hàm này được gọi đến thì component của chúng ta đã được khởi tạo thông qua constructor rồi. Thường thì trong hàm này chúng ta ko nên thay đổi state hãy khởi tạo state trong constructor.
render()
Hàm này trả về các React element (thường thì tạo bằng JSX). Tại đây thì nó sẽ phân tích state và props của Component này để vẽ lên DOM. 

# componentDidMount()

Hàm này được gọi sau khi component đã được khởi tạo và vẽ lên DOM

**Updating**

# componentWillReceiveProps(nextProps)

Hàm này sẽ được gọi đến khi một component (đã qua giai đoạn mounting) nhận được props mới. 

# shouldComponentUpdate()

Hàm này khá đặc biệt bởi nó quyết định việc các hàm khác của vòng đời có được chạy hay không. Mặc định nó sẽ trả về true, và nếu trả về false thì những hàm như componentWillUpdate, render, componentDidUpdate sẽ không được gọi. 

# componentWillUpdate(nextProps, nextState)
# render()

Chúng ta chỉ nhìn thấy thay đổi trong DOM khi hàm này được gọi trong một component. Như đã nói ở trên, một trong những cách để hàm này được gọi đó là sử dụng setState. Render trong giai đoạn này chỉ đc gọi khi shouldComponentUpdate() trả về true, và nếu state hoặc props thay đổi.

# componentDidUpdate(prevProps, prevState)

Hàm này được gọi ngay khi DOM được update. Có thể truy cập state và props cũ tại đây, và có thể thực hiện so sánh với state và props hiện tại 

**Unmounting**

# componentWillUnmount()

Hàm này sẽ được gọi mỗi khi một component bị xoá khỏi DOM. 
