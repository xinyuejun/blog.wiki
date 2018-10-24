vue 不支持 ie8 及更低的版本

### 检测对象变化的注意事项

受 JavaScript 的限制， vue 不能检测到对象属性的添加和删除， 可以通过 Vue.set(object, key, value) 方法将响应属性添加到对象上

向对象添加属性，可用用 Object.assign() 或 _.extend() 方法来添加属性，但添加到对象上的新属性不会触发更新，你可以创建一个新的对象，包含原对象的属性和新的属性 Object.assign({}, { a: 1 })

**Vue.set(object, key, value) 用于添加单个属性， Object.assign() 用于添加多个属性**

### 原理
```
let obj = {}
Object.defineProperty(obj, 'msg', {
    set (newVal, oldVal) {}
    get (newVal, oldVal) {}
})
```

**异步更新 dom**
数据更新后调用 Vue.nextTick(callback) 会等 dom 更新后执行操作

### 生命周期
* beforeCreate 在初始化后 data observer 和 event/watcher 事件之前调用，无法获取 data 中的数据和 methods 中的方法
* created 可以调用 data 中的数据和 methods 里面的方法
* beforeMounted 挂载之前调用
* mounted vue 实例已经挂载到页面中，可以获取 el 中 dom 元素
* beforeUpdated
* updated
* beforeDestroy
* destroyed

### 模块化
* AMD    requirejs
* CommonJS    nodejs


### 实现 Observer
![observer](https://segmentfault.com/img/bVBQYu)

1.实现 Observer 利用 Object.defineProperty()
```
let data = { a = 1 }
observe(data)

function observe(data) {
  if( !data || typeof data !== 'object') {
    return
  }
  Object.keys(data).forEach((key) => {
    defineReactive(data, key, data[key];
  })
}

function defineReactive(data, key, val) {
  var dep = new Dep()
  observe(val)
  Object.defineProperty(data, key, {
    enumerable: true,
    configurable: false,
    get () {
      return val
    },
    set (newVal) {
      val = newVal
      dep.notify()
    }
}

function Dep() {
  this.subs = [];
}

Dep.prototype = {
  addSub (sub) {
    this.subs.push(sub)
  },
  notify () {
    this.subs.sorEach((sub) => {
      sub.update();
    })
  }
}







```









