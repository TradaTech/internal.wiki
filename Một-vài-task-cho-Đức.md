Có 1 vài task cho Đức. Làm theo thứ tự ưu tiên và cuốn chiếu từ trên xuống, đến hết thời gian mà chưa xong cái nào thì... thôi.

## Compile và thử RocksDB và Node version mới nhất

Mục đích: muốn dùng rocksDB version sync trong Icetea (vì dùng async để load state thì làm cho mọi việc trở nên phức tạp).

https://github.com/dberesford/rocksdb-node

Dù repo này bị bỏ rơi nhưng mà nó hỗ trợ sync, có thể dựa vào đó. Các package khác đều dựa trên Leveldown interface và là async.

Cách làm:
1. Fork thằng trên về tradatech repo
Anh đã fork luôn ở đây: https://github.com/TradaTech/rocksdb-node
2. Chạy thử với rocksdb __latest__ và Node 12 LTS
3. Nếu có bug thì fix

Chạy thử được là được, chưa cần tích hợp gì vào Icetea.

## Sửa sunseed

### Bỏ dùng Proxy
Proxy dẫn đến rất nhiều vấn đề rắc rối (đã thử fix nhưng thỉnh thoảng lại có vấn đề mới, nhiều edge cases). Nên muốn bỏ hẳn dùng Proxy cho đơn giản.

Giả sử có code như sau:
```js
@contract class HelloWorld {
   @state intValue = someInitialValue
}
```

Từ giờ, hãy transform thành như sau (về việc xử lý initial value hãy xem ở phần sau):
```js
const { path: __path } = require(';').stateUtil(this)
class HelloWorld {
  intValue = __path('intValue', someInitialValue)
}
```
Như vậy, không cần sinh ra getter và setter liên quan. Không sinh ra thêm code gì khác.

Từ version này không thể dùng trực tiếp các biến @state như biến thông thường. Vì như thế phải dùng Proxy phức tạp mà dev lại không ý thức được việc get/set giá trị là expensive operation (phải load từ state store, có thể là từ database) nên dev không cache lại giá trị khi cần.

Ví dụ code cũ:
```js
@contract class Old {
  @state simple: number = 0
  @state complex = {}
  @transaction doSomething() {
    const a = this.simple
    const b = this.simple // this loads from DB again, but dev don't pay attention
    this.simple = 3
    this.complex.a = { b: 1}

    // save the whole BIG object to state while only change a single prop
    this.complex.b = this.complex.a.b
  }
}
```

Từ giờ dev phải viết thành.
```js
@contract class Old {
  @state simple: number = 0
  @state complex = {}
  @transaction doSomething() {
    const a = this.simple.value()
    const b = a // dev understands that value() is expensive
    this.simple.value(3)
    this.complex.set('a', {b: 1}) // same as complex.set(['a', 'b'], 1)
    this.complex.set('b', this.complex.get(['a', 'b'])) // just pass the path
  }
}
```

Tên method get/set sẽ khiến dev ý thức hơn (lúc đầu còn định để load/save cho nó mạnh mẽ rõ ràng là expensive operation).

### Về cách xử lý initial value cho class field

```js
@state someState = constantOrNonconstant
nonState = dependOnStateOrNot
```

Đối với field có khai báo là `@state`, cần xác đinh là initial value là `constant` hay `non-constant`.
Đối với field không khai báo là `@state`, cần xác định initial value là `state-dependent` hay `state-independent`.

Chú ý: các khái niệm constant, non-constant, state-dependent, state-independent ở đây là áp dụng cho __initial value__ của field.

__Như thế nào là `non-constant`?__

Là initial value mà tại thời điểm `__on_deployed` có giá trị đó khác so với giá trị đó ở những lần gọi (view/pure/tx) sau đó. Ví dụ:
- Nó phụ thuộc vào 1 state
- Nó phụ thuộc vào blockchain (block, msg)

Trường hợp quá phức tạp không quyết định được có phải constant hay không thì chọn phương án an toàn: coi là non-constant. Ví dụ: 1 lời gọi hàm vẫn là contant nếu nó ko phụ thuộc vào block, msg và state (ví dụ hàm pure). Tuy nhiên, để đánh giá bằng babel thì (có thể) phức tạp, trừ khi nó được khai báo là `@pure`.

__Như thế nào là state-dependent?__

- `state-dependent`: phụ thuộc vào state
- `state-independent`: độc lập với state

```js
@state a = non-constant
b = a.set() // b is not a state, but it depends on state a, thus is state dependent.
c = 100 // c is clearly state-independent
```

Trường hợp như sau thì b vẫn ko phải là state-dependent.
```js
@state a = constant
b = a.set() // because a's initial value is a constant, the initial value of b is state-independent
c = 100 // c is clearly state-independent
```

Nếu việc phân biệt khó quá thì version hiện tại cứ coi như sau cho dễ code:
- initial value của 1 field là non-constant thì coi là state-dependent.
- còn nếu là contant thì coi là state-independent
- một hàm trực tiếp thì coi là state-independent (vì hàm nó không chạy ngay, nên bên trong hàm có state thì cũng ko phụ thuộc state đó).

Ví dụ:
```
@contract class X {
  @state a = non-contant
  b = () => { this.a.value(1) }
  c = function () { this.a.value(2) }
}
```

Cho dù bên trong các hàm b và c có access đến state, vì nó là function trực tiếp nên cũng coi là state-independent. Thực tế, đây là các viết tương tự method, chỉ khác là nếu dùng arrow function thì ko lo việc bind biến this.

Trường hợp ko phải là hàm trực tiếp mà là kết quả của biểu thức trả về hàm, do khó detect tại compile time, nên có thể coi là state-dependent.


1. Field không phải `@state`, initial value là state-independent.

```js
@contract class X {
  abc = state-independent
}
```
=> giữ nguyên không cần xử lý gì

Note: không được đưa vào __on_deploy vì như vậy nó chỉ được gán initial value khi deploy => sẽ không được gán ở các lần gọi hàm sau đó (sai).

2. Field là `@state`, giá trị là constant
```js
@contract class X {
  @state abc = 1
}
```
=> convert thành:
```js
@contract class X {
  @state abc = __path('abc', 1)
}
```
Note: không đưa set intial value vào trong __on_deploy vì giá trị là constant, như vậy tiết kiệm được 1 chút state.

3. Field là `@state`, giá trị là non-constant
```js
@contract class X {
  @state abc = non-constant
}
```
=> đưa phần `set` vào __on_deploy.
```js
@contract class X {
  abc = __path(non-constant)
  __on_deploy() {
     // Set default value
     this.abc.set(non-constant)
  }
}
```

4. Field không là `@state`, initial value là state-dependent
```js
@contract class X {
  @state abc = non-constant
  xyz = abc.get()
}
```

Transpile thành như sau:

```js
@contract class X {
  @state abc = __path('abc')
  xyz = msg.name === '__on_deploy' ? undefined : this.abc.get()
  __on_deploy() {
    this.abc.set(non-constant)
    this.xyz = this.abc.get()
  }
}
```

> Note: cần đảm bảo khi đưa vào __on_deploy thì thứ thự câu lệnh vẫn giữ như trong khai báo (bản hiện tại đang bị đảo ngược lại, dẫn đến field phụ thuộc nhau bị lỗi).

Chú ý: giá trị của field @state không thể là 1 trong các instanceOf ['Function', 'Promise', 'Symbol', 'WeakMap']. Nếu có thể check được thì cần báo lỗi ngay. Ít nhất là cần check cho trường hợp function, các thể loại khác khó thì thôi.

```js
@state a = function() {}
@state b = () => {} // block
@state b = () => value/expression
```

Các trường hợp @state trên cần báo lỗi ngay. Chú ý là nếu ko có @state thì lại không được báo lỗi.

Một số case khó hơn thì ko check được thì thôi. Ví dụ:
```js
const a = () => () => 1
@state b = a()
```

Trường hợp này state b cũng có giá trị là 1 function, nhưng việc check khó hơn, nên có thể ko check cũng được (sẽ báo lỗi tại runtime).

Note: hãy khai báo các tên như `__on_deployed`, `__on_received`, v.v. vào 1 file constant vì như hiện tại dễ bị sai chính tả.

## Xem lại cách xử lý module để tuân thủ CommonJS spec

Hiên tại đang xảy ra như sau: biến khai báo bên ngoài module cũng dùng được trong module. Điều này vi phạm tính cô lập của module.

Ví dụ:

```js
// a.js
const a = 1
require('b.js')()

// b.js
module.exports = () => {
  console.log(a) // this will print '1'
}
```

Cần làm:
- Hãy tìm hiểu xem Browserify đang làm thế nào, có bị tình huống như này không? Nếu nó ok, hãy làm giống nó (có thể clone/fork logic của nó sang cũng được)
- Cần chú ý là ko include 1 file 2 lần. Ví dụ `require('b.js')` 2 lần (có thể ở cùng file hoặc ở nhiều file khác nhau) thì trong bundle cũng chỉ include source 1 lần, nếu ko bundle size sẽ rất lớn và thừa (có lẽ Browserify cũng xử lý được việc này).

## Vài thay đổi khác cho sunseed

1. Dùng method `ondeploy` để chạy khi deploy. Như vậy, `constructor` nếu có vẫn giữ nguyên không tự đổi tên thành `__on_deployed`. Hiện tại, việc không có constructor khiến muốn thực hiện 1 số việc khi constructor (initialize, merge object ngoài vào class, v.v.) trở nên khó khăn (vì `__on_deployed` chỉ chạy 1 lần ko dùng được). Hiện tại đã thêm `onready` để dùng cho case này nhưng nếu cứ để nguyên `constructor` và `ondeploy` thì tiện và quen thuộc hơn (bỏ bắt chước Ethereum, đây có lẽ là điểm trừ của Ethereum ko cần bắt chước).

2. Việc check types đang tự check trong wrapper, nhưng trong helper/types đã có rồi hãy dùng nó để đơn giản hoá wrapper
