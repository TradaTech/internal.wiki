Có 1 vài task cho Đức làm từ thứ 4 (20/11/2019) đến hết tuần. Làm theo thứ tự ưu tiên và cuốn chiếu từ trên xuống, đến hết thời gian mà chưa xong cái nào thì... thôi.

## Compile và thử RocksDB và Node version mới nhất

Múc đích: muốn dùng rocksDB version sync trong Icetea (vì dùng async để load state thì làm cho mọi việc trở nên phức tạp).

https://github.com/dberesford/rocksdb-node

Dù repo này bị bỏ rơi nhưng mà nó hỗ trợ sync, có thể dựa vào đó. Các package khác đều dựa trên Leveldown interface và là async.

Cách làm:
1. Fork thằng trên về tradatech repo
Anh đã fork luôn ở đây: https://github.com/TradaTech/rocksdb-node
2. Chạy thử với rocksdb và Node 12 LTS
3. Nếu có bug thì fix

Chạy thử được là được, chưa cần tích hợp gì vào Icetea.

## Sửa sunseed

### Bỏ dùng Proxy
Proxy dẫn đến rất nhiều vấn đề rắc rối (đã thử fix nhưng thỉnh thoảng lại có vấn đề mới, nhiều edge cases). Nên muốn bỏ hẳn dùng Proxy cho đơn giản.

Cách code mới sẽ như sau:
```js
@contract class HelloWorld {
   @state intValue: number = 0
   @view getIntValue(): number {
     return intValue.get()
   }
   @transaction setIntValue(value: number) {
     return intValue.set(value)
   }
}
```

Code được sinh ra như sau:
```js
const { path: __path } = require(';').stateUtil(this)
class HelloWorld {
  intValue = __path('intValue', 0)
  @view getIntValue(): number {
     return intValue.get()
   }
   @transaction setIntValue(value: number) {
     return intValue.set(value)
   }
}
```
Như vậy, không cần set ra getter và setter liên quan. Muốn thay đổi value thì phải gọi `set()`. Việc gọi `get()` chỉ lấy được bản copy, nếu sửa mà không gọi `set()` thì sẽ không được lưu lại.

### Về cách xử lý initial value cho class field

```js
abc = xyz
```

Cần xác đinh là xyz là `constant` hay `non-constant`.

Như thế nào là constant?
Là giá trị mà tại thời điểm __on_deploy nó khác so với ở những lần gọi (view/pure/tx) sau đó. Ví dụ:
- Nó phụ thuộc vào 1 state
- Nó phụ thuộc vào blockchain (block, msg)

Trường hợp quá phức tạp không quyết định được có phải constant hay không thì chọn phương án an toàn: coi là non-constant. Ví dụ: 1 lời gọi hàm vẫn là contant nếu nó ko phụ thuộc vào block, msg và state (ví dụ hàm pure). Tuy nhiên, để đánh giá bằng babel thì (có thể) phức tạp, trừ khi nó được khai báo là `@pure`.

1. Field không phải `@state`, initial value là constant

```js
@contract class X {
  abc = constant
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

4. Field không là `@state`, initial value là non-constant
```js
@contract class X {
  @state abc = non-constant
  xyz = abc.get()
}
```

Sửa thành như sau:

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

