# 1. Cài đặt và cấu trúc thư mục của React-native với Redux
Trong project của bạn chạy: npm i -s react-redux redux (i: install, -s: --save) để cài đặt redux.
Sau khi install xong, bạn tạo cấu trúc thư mục như sau

![Cấu tạo thư mục redux](https://i.imgur.com/D0YyMzr.png)

Trong đó **actions**, **reducers**, **store**, là ba thành phần cốt lõi của redux. 

**action** định nghĩa các hành động làm thay đổi **state**, **reducers** là nhiệm vụ định nghĩa và thay đổi **state** tướng ứng với từng **action**. Còn **store** sẽ gói tất cả các reducers. Bắt tay vào làm thôi!
Chúng ta sẽ làm ứng dụng tăng giảm giá trị đơn giản.
Bắt đầu từ actions.

_actions/type.js_ 
```
export const INCREASE = 'increase';
export const DECREASE = 'decrease';
```
Ở đây chúng ta định nghĩa các action, ở đây có 2 action là tăng và giảm

_actions/index.js_
```
import { INCREASE, DECREASE } from './type';

export const counterIncrease = () => ({ type: INCREASE });
export const counterDecrease = () => ({ type: DECREASE });
```

Trong file index ta tạo 2 hàm tương ứng với 2 actions để khi gọi hàm đó action tương ứng sẽ được thực hiện. 1 file định nghĩa action, 1 file định nghĩa hàm được chạy tương ứng với action

Tiếp theo là reducers định nghĩa state thay dổi thế nào tương ứng với mỗi action

_reducers/counterRuducers.js_
```
import { INCREASE, DECREASE } from '../actions/type';

const initialState = {
   count : 0
  };

export default (state = initialState, action) => {
    switch (action.type) {
        case INCREASE:
            return {count : state.count+1}

        case DECREASE:
            return {count : state.count+1}

        default:
            return state;
    }
}
``` 
Đầu tiên ta import file định nghĩa các actions vào (_type.js_) sau đó khai báo 1 Object **initialState** trong đó chứa 1 giá trị **count** bằng 0. Chắc bạn còn nhớ nguyên lý của **reducer** 
```
(oldState, action) => newState
```
Ở đây ta cũng đưa vào `(state = initialState, action)` sau đó ta dùng cặp lệnh `switch case` nếu `case INCREASE` ta sẽ tăng biến *count* thêm 1, còn `case DECREASE` ta sẽ giảm biến *count* đi 1.

Sau khi tạo reducer ta cần khai báo chúng, gói chúng lại, để khi cần lấy dữ liệu nào ra ta sẽ gọi reducer tương ứng với cái đó.

_reducers/index,js_
```
import { combineReducers } from 'redux';
import counterReducers from './counterReducer';

export default combineReducers({
    counter: counterReducers
});
```
Ta dùng hàm *combineReducers* từ thư viện *redux* để gói tất cả các reducers lại, biến truyền vào là một Object, ở trong đó ta sẽ khai báo các reducers mà ta đã tạo.

Cuối cùng là store, công việc rất đơn giản, tạo store từ các reducers

_store/index.js_
```
import { createStore } from 'redux';
import reducers from '../reducers'
const store = createStore(
    reducers
);

export default store;
```
Xong!... phần redux, giờ chúng ta đến phần View :D 

