### sessionStorage 和 localStorage 注意点

sessionStorage 一般时 2.5M， localStorage 一般是 5M ，存储复杂对象时应该简化对象，最好用 try，catch 捕获错误

### Cookie 的问题

一是请求头带有存储信息，造成资源的浪费，二是只能储存4K的信息，三是造成主Domain污染，四是传输不安全。HTML5的出现极大缓解了这些问题。

### Application Cache

manifest 指定缓存文件

### IndexedDB

IndexedDB也可以称为索引数据库API,一种在浏览器中保存数据库的方式，它是用键值对来保存，而不是用表来保存，并且能实现高效收索。IndexedDB的主要逻辑是一组API（也就是一套方法，如果想使用其功能就调用它的方法），使我们更容易操作Javascript对象。

**索引数据库API一些 常见的概念**

IndexedDB 几乎所有的操作都采用 command —> request —> result 的方式，且是异步调用，请求都有两种结果（成功 or 失败），减少阻塞的情况，调用结束直接返回。IndexedDB 是一种非关系数据库（NoSql），不同于关系数据库（常见的关系数据库有 MySql、Sql server）。一个网站可以有多个数据库，一个数据库可以有多个储存对象，但这些名称必须有唯一性。

* ObjectStore(对象存储)用于存储数据。
* KeyPath(键值)对象存储中每个JavaScript对象都有一个键值，用于唯一标识对象存储的单个记录。
* Index（索引）根据某一通用属性的值来组织对象，索引将返回一组键值，可用于获取原始对象存储的单个记录。
* Cursor(指针)表示一组值，索引定义时返回一组键值，对象存储定义时一组记录。
* KeyRange(键范围)
* Database(数据库)包含对象存储和索引
* Request(请求)
* Transaction(事物)管理操作的上下文以及维护数据库活动的完整性

**Transaction 3种 mode**

* IDBTransaction.READ_ONLY(只读)
* IDBTransaction.READ_WRITE(可读可写)         
* IDBTransaction.CHANGE(版本升级)

### 流程
* 由于 IndexedDB 是浏览器中的全局变量，不同浏览器提供不同的前缀名，一般在 IndexedDB 前加内核名，IE 中是 msIndexedDB，Chrome 中是 
 webkitIndexedDB，Firefox 是 mozIndexedDB。IndexedDB 2种状态 onerror（）在文档或图像加载过程中发生错误时被触发。在装载文档或图像的过程中如果发生了错误，就会调用该事件句柄。onsuccess( )成功回调函数内获取DB对象，可来操作数据库。
* 创建数据库，首先通过indexedDB.open()的方法打开数据库，通过异步调用，如果失败就把原因打印出来，成功后吧数据库储存到名为 myDB 的数据库中。关闭和删除数据库，关闭数据库用 close（）的方法，删除用 deletDatabase() 的方法。
* 创建存储空间，user对象是 Javascript 中常见的对象，creatObjectStore() 是创建储存空间的一个方法。 keyPath 是空间保存对象中的一个属性，所以id必须是全局唯一，这点就有点像关系数据库中的主键，数据库通过主键来检索。
* 保存对象，transaction（）方法是创建事务，调用 user 中的数据，方便调用。 objectStore（）方法通过传入储存空间的名称，从而能访问它下一级的内容。

html
```
<div class="add-contact">
    <h2>添加联系人</h2>
    <div class="add-contact-item">
      <div class="add-contact-left">手机号码</div>
      <input class="add-contact-right" id="mobile" type="text" />
    </div>
    <div class="add-contact-item">
      <div class="add-contact-left">备注</div>
      <input class="add-contact-right" id="name" type="text" />
    </div>
    <div class="add-contact-item">
      <div class="add-contact-left">城市</div>
      <input class="add-contact-right" id="city" type="text" />
    </div>
    <div id="submit">
      <button class="submit-btn">添加联系人</button>
    </div>
    <div class="table-content">
      <table class="table">
        <tr>
          <th>电话</th>
          <th>备注</th>
          <th>城市</th>
        </tr>
      </table>
    </div>
  </div>
  <div class="delete-contact">
    <div class="delete-contact-left">请输入联系人手机号码</div>
    <input class="delete-contact-right" type="text">
    <button id="delete-data">删除联系人</button>
  </div>
  <div class="delete-contacts">
    <button id="delete-database">删除数据库</button>
  </div>
```

##### js
```
// 1.兼容各个浏览器
window.indexedDB = window.indexedDB || window.mozIndexedDB || window.webkitIndexedDB || window.msIndexedDB;
let dbName = 'contacts'
// 打开数据库
let request = window.indexedDB.open(dbName)
// 打开数据库成功执行函数 请求成功遍历数据库
request.onsuccess = function(event) {
  let table = $('.table')
  let db = event.target.result
  // 创建事务
  let transaction = db.transaction(['contacts'], 'readwrite')
  // 创建储存对象
  let objectStore = transaction.objectStore('contacts')
  objectStore.openCursor().onsuccess = function(event) {
    // 建立游标
    let cursor = event.target.result
    // 遍历游标
    if(cursor) {
      // 加入html
      let item = '<tr><td>' + cursor.value.mobile + '</td><td>' + cursor.value.name + '</td><td>'+ cursor.value.city + '</td></tr>'
      table.append(item)
      cursor.continue()
    }
    console.log('遍历数据库成功')
  }
}



// 数据库结构发生改变了
request.onupgradeneeded = function(event) {
  console.log('数据库结构发生改变了')
  let db = event.target.result
  // 制定主健
  let objectStore = db.createObjectStore('contacts', {keyPath: 'mobile'})
  // 添加数据类型
  objectStore.createIndex('mobile', 'mobile', {unique:true})
  objectStore.createIndex('name', 'name', {unique:false})
  objectStore.createIndex('city', 'city', {unique:false})
}



// 添加数据
$("#submit").click(function() {
  let table = $('.table')
  console.log('添加数据了')
  // 打开数据库
  let request = window.indexedDB.open('contacts')
  // 打开数据库成功执行函数
  request.onsuccess = function(event) {
    let db = event.target.result
    // 获取输入的电话号码的值
    let mobile = $('#mobile').val()
    // 获取输入的备注的值
    let name = $('#name').val()
    // 获取输入的城市的值
    let city = $('#city').val()
    let contact = { 'mobile': mobile, 'name': name, 'city': city}
    let transaction = db.transaction(['contacts'], 'readwrite')
    let objectStore = transaction.objectStore('contacts')
    // 将新增信息插入数据库
    objectStore.add(contact)
    // 在页面显示出来
    let item = '<tr><td>' + mobile + '</td><td>' + name + '</td><td>'+ city + '</td></tr>'
    table.append(item)
  }  
})



// 删除数据库
$('#delete-database').click(function() {
  indexedDB.deleteDatabase(dbName)
})




// 删除数据
$('#delete-data').click(function() {
  // 获取要删数据的电话号码
  let mobile = $('.delete-contact-right').val()
  // 打开数据库
  let request = window.indexedDB.open('contacts')
  // 打开数据库成功执行函数
  request.onsuccess = function(event) {
    let db = event.target.result
    let transaction = db.transaction(['contacts'], 'readwrite')
    let objectStore = transaction.objectStore('contacts')
    objectStore.delete(mobile)
  }
})
```

