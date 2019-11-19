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