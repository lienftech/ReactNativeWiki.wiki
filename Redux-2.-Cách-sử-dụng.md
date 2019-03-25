# 1. Cài đặt và cấu trúc thư mục của React-native với Redux
Để tìm hiểu cách hoạt động của Redux, chúng ta sẽ tạo một ứng dụng đơn giản như thế này: 

![View ứng dụng](https://scontent.fhan3-2.fna.fbcdn.net/v/t1.15752-9/55674651_224894458381943_4137062780412887040_n.png?_nc_cat=107&_nc_oc=AQn9hROkwVZgJSJJly0MtF2h1P22Zq4FLzg889KN4qZlMSECdltIJPvU8BCh1VGztaA&_nc_ht=scontent.fhan3-2.fna&oh=ca80aac68f098d883d50f9394e25e8f4&oe=5D02AC9D)

Ứng dụng gồm 2 Button. Khi nhấn vào INCREASE, số sẽ tăng; nhấn vào DECREASE số sẽ giảm.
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

_reducers/index.js_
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

Và View của chúng ta:

![View ứng dụng](https://scontent.fhan3-2.fna.fbcdn.net/v/t1.15752-9/55674651_224894458381943_4137062780412887040_n.png?_nc_cat=107&_nc_oc=AQn9hROkwVZgJSJJly0MtF2h1P22Zq4FLzg889KN4qZlMSECdltIJPvU8BCh1VGztaA&_nc_ht=scontent.fhan3-2.fna&oh=ca80aac68f098d883d50f9394e25e8f4&oe=5D02AC9D)

Đầu tiên là phần hiển thị số, mình sẽ viết nó ra một component riêng, trong thư mục components

_components/Child.js_

```
import React, {Component} from 'react';
import {View, Text, StyleSheet} from 'react-native';
import {connect} from 'react-redux';

const mapStateToProps = state => ({
    counter: state.counter
});

class Child extends Component {
    constructor(props){
        super(props);
    }
    render() {
        return (
            <View>
                <Text style = {styles.text} >{this.props.counter.count}</Text>
            </View>
        )
    }
}

export default connect(mapStateToProps, null)(Child);

const styles =StyleSheet.create({
    text: {
        fontSize: 100,
        color: '#000'
    }
});
```

Ở Component này ta cần hiển thị dữ liệu ở trong store nên ta dùng _mapStateToProps_ để khai báo dữ liệu chúng ta muốn dùng, sau đó hàm sẽ lấy dữ liệu đó và chuyển thành props của Component cho chúng ta.
```
const mapStateToProps = state => ({
    counter: state.counter
});
```  
Ở đây counter sẽ đại diện cho biến counter ở trong Store, biến đại diện mà chúng ta khai báo ở trong _reducers/index.js_.

Sau khi dữ liệu đã chuyển thành props của Component rồi ta chỉ cần dùng _this.props.counter.count_ để hiển thị nó ra
```
<Text style = {styles.text} >{this.props.counter.count}</Text>
```
Bất cứ Component nào muốn lấy hoặc sửa đổi dữ liệu trong store khi **export** đều cần sử dụng hàm **conenct** truyền vào 2 tham số _mapStateToProps_ và _mapDispatchToProps_ ( Trong đó _mapStateToProps_ là hàm mình đã giải thích ở trên, còn khi muốn thay đổi dữ liệu trong store ta dùng _mapDispatchToProps_  để khai báo những **action** cần dùng). Ở Component này do mình không cần thay đổi dữ liệu nên tham số thứ 2 sẽ để _null_
```
export default connect(mapStateToProps, null)(Child);
```
Tiếp theo là Component render ra cái hình ở trên.

_src/Main.js_

```
import React, { Component } from 'react';
import { View } from 'react-native';
import Child from './components/Child';
import { counterIncrease, counterDecrease } from './actions';
import { connect } from 'react-redux';
import { Container, Header, Left, Button, Icon, Title, Body, Text } from 'native-base';

const mapDispatchToProps = {
  counterIncrease: counterIncrease,
  counterDecrease: counterDecrease,
};

class Main extends Component {
  constructor(props) {
    super(props);
  }
  handleIncrease = () => {
    this.props.counterIncrease();
  };

  handleDecrease = () => {
    this.props.counterDecrease();
  };

  render() {
    return (
      <Container>
        <Header>
          <Left>
            <Button transparent>
              <Icon name='menu' />
            </Button>
          </Left>
          <Body>
            <Title>Redux test</Title>
          </Body>
        </Header>
        <View style={{ justifyContent: "center", margin: 10, flex: 1 }}>
          <View style={{ alignItems: "center", flex: 1 }}>
            <Child />
          </View>
          <View style={{ flex: 1 }}>
            <Button danger bordered block style={{ marginBottom: 10 }} onPress={() => this.handleIncrease()}>
              <Text>Increase</Text>
            </Button>
            <Button primary bordered block onPress={() => this.handleDecrease()}>
              <Text>Decrease</Text>
            </Button>
          </View>
        </View>
      </Container>
    )
  }
}


export default connect(null, mapDispatchToProps)(Main);

```
Ở đây mình dùng NativeBase để tạo giao diện. Anh em tìm hiểu ở đây nhé
[NativeBase](https://nativebase.io/)
Trong Component này có 2 Button tăng và giảm, sẽ thay đổi trực tiếp dữ liệu trong **store** nên ta cần dùng hàm _mapDispatchToProps_ để khai báo và sử dụng các action tăng giảm chúng ta đã định nghĩa trong _actions/index.js_
```
const mapDispatchToProps = {
  counterIncrease: counterIncrease,
  counterDecrease: counterDecrease,
};
```
Sau khi khai báo xong, chúng ta sẽ tạo 2 hàm tương ứng và gán chúng vào các Button tương ứng
```
handleIncrease = () => {
    this.props.counterIncrease();
  };

  handleDecrease = () => {
    this.props.counterDecrease();
  };
```
```
<Button danger bordered block style={{ marginBottom: 10 }} onPress={() => this.handleIncrease()}>
   <Text>Increase</Text>
</Button>
<Button primary bordered block onPress={() => this.handleDecrease()}>
   <Text>Decrease</Text>
</Button>
```
Vậy là khi nhắn vào các Button này nó sẽ gọi các action tương ứng.

Cuối cùng chúng ta dùng hàm *connect* để export Component 
```
export default connect(null, mapDispatchToProps)(Main);
```
Do không cần hiển thị dữ liệu nên giá trị truyền vào đầu tiên ta để _null_

Còn 1 công việc cuối cùng, đưa Component Main vào trong App.js để run thôi ^^^

_App.js_
```
import React from 'react';
import { StyleSheet, View } from 'react-native';
import Main from './src/Main';
import { Provider } from 'react-redux';
import store from './src/store';

export default class App extends React.Component {
  render() {
    return (
      <Provider store={store}>
          <Main />
      </Provider>
    )
  }
}

const styles = StyleSheet.create({
  container: {
      flex: 1,
      backgroundColor: '#fff',
      alignItems: 'center',
      justifyContent: 'center',
  },
});
```
Công việc cuối cùng chúng ta phải làm là đặt toàn bộ Component _Main_ vào trong cặp thẻ **Provider**
```
<Provider store={store}>
    <Main />
</Provider>
```
Done! Chúc ae thành công nhé!