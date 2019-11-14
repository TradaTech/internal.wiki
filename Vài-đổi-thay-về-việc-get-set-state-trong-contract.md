## Hiện tại có vài hàm xử lý contract state
- `hasState(key)`
- `getState(key, defaultValue)`
- `setState(key, value)`
- `deleteState(key)`

Sample code:
```js
const locks = this.getState('locks', {})
const l = locks[msg.sender]
l.name = 'hello'
this.setState('locks', locks)
```
Nhược điểm của cách này là giả sử số lượng lock rất nhiều (hàng triệu) thì vẫn phải get toàn bộ ra, xong chỉ sửa __01 item__, rồi lại phải lưu toàn bộ lại. Việc này rất nặng nề và tốn nhiều gas.

## Thay đổi
1. Các `key` giờ có thể là `string` hoặc __mảng các string__ (path).
Ví dụ, đoạn code trên có thể viết lại:
```js
const path = ['locks', msg.sender]
const l = this.getState(path, {})
l.name = 'hello'
this.setState(path, l)
```
Hoặc thậm chí ngắn hơn như sau:
```js
this.setState(['locks', msg.sender, 'name'], 'hello')
```
2. `setState` value có thể nhận giá trị là 1 hàm:
```js
this.setState(['locks', msg.sender], lock => {
  lock = lock || {}
  lock.name = 'hello'
  lock.age = 17
  return lock
})
```
3. Thêm mới một số hàm
- `ensureState`: tương tự `getState` nhưng nếu chưa có thì tạo mới.
```js
console.log(this.ensureState('keyOrPath', valueIfNotExist))
```
- `invokeState`: tương tự `setState` nhưng dùng cho để gọi hàm thay vì gán giá trị. Chẳng hạn để `push` thêm giá trị vào array, ví dụ:
```js
// syntax: invokeState(pathOrKey, initialValue, funcName, funcParam)
this.invokeState(
  ['locks', msg.sender, 'memoArray'], // path
  [], // initialValue (if not exist)
  'push', // function to call, in this case: array.push
  { name: 'new item' } // function parameter passed to array.push
)
```
That will push new item to the end of `memoArray`.