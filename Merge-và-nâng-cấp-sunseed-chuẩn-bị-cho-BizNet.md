`Task này expect xong trong tuần đầu tháng 12 để kịp cho release BizNet.`

Nội dung chủ yếu:
1. Tạo branch biznet từ master và tất cả các PR của master vào biznet
2. Sử dụng các hàm mới của stateUtil (define, defineAutoList, defineList) thay cho `path`
3. Sửa 1 số vấn đề trong source output ra
4. Sử dụng sunseed mới trong icetea (phần test code có 1 số chỗ dùng sunseed) và đảm bảo pass hết test cases
5. Tích hợp sunseed mới vào devtool và icetea studio

Cách làm bước 2:

### Hiện tại

Giả sử có code như sau:
```js
@contract class HelloWorld {
   @state intValue = someInitialValue
}
```
Sẽ transform thành như sau:
```js
const { path: __path } = require(';').stateUtil(this)
class HelloWorld {
  intValue = __path('intValue', someInitialValue)
}
```

### Muốn sửa

Cần phân biệt value là kiểu giá trị thông thường, list hay auto list cho thích hợp.

Option1: dùng các decorator khác nhau:

1. Nếu là `@state` thì sẽ hiểu là giá trị thông thường.
2. Nếu là `@list` thì hiểu là list
3. Nếu là `@autoList` thì hiểu là auto list

Option2: vẫn dùng decorator `@state`
1. Nếu là `@state` thì sẽ hiểu là giá trị thông thường.
2. Nếu là `@state(list=true)` thì hiểu là list
3. Nếu là `@state(list=true, auto=true)` thì hiểu là auto list

Cách này thống nhất được cách khai báo nhưng hơi dài dòng.

Option3: Dùng type
1. @state abc: int = 0
2. @state abc: List = [] // initial value is optional
3. @state autoAbc: AutoList = [] // initial value is optional

Chỉ khi chọn type là List hoặc AutoList thì sẽ hiểu là list và auto list. Chọn type khác thì đều là state thường.

Có lẽ nên prefer option3. Trong babel cũng hỗ trợ sẵn parse type rồi.
