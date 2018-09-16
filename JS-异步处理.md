**异步处理背景**

函数嵌套过深，异常处理变得比较困难

### 解决方法

**Promise**
```
funcA(param)
    .then((res) => {
        return funcB(res)
    })
    .then((res) => {
        return funcC(res)
    })
    .then((res) => {
        return res
    })
```
**ES7 的 async/await**
1. async 表示这是一个async函数，await只能用在这个函数里面。
2. await 表示在这里等待promise返回结果了，再继续执行。
3. await 后面跟着的应该是一个promise对象

```
let sleep = (time) => {
    return new Promise((res, rej) => {
        setTimeout(() => {
            res()
        }, time)
    })
}
let handle = async () => {
    await sleep(2000)
}
handle()
```
*






