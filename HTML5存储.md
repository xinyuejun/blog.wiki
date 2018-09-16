### sessionStorage 和 localStorage 注意点

sessionStorage 一般时 2.5M， localStorage 一般是 5M ，存储复杂对象时应该简化对象，最好用 try，catch 捕获错误

### Cookie 的问题

一是请求头带有存储信息，造成资源的浪费，二是只能储存4K的信息，三是造成主Domain污染，四是传输不安全。HTML5的出现极大缓解了这些问题。

### Application Cache

manifest 指定缓存文件

### IndexedDB

IndexedDB也可以称为索引数据库API,一种在浏览器中保存数据库的方式，它是用键值对来保存，而不是用表来保存，并且能实现高效收索。IndexedDB的主要逻辑是一组API（也就是一套方法，如果想使用其功能就调用它的方法），使我们更容易操作Javascript对象。

**索引数据库API一些 常见的概念**

* ObjectStore(对象存储)用于存储数据。
* KeyPath(键值)对象存储中每个JavaScript对象都有一个键值，用于唯一标识对象存储的单个记录。
* Index（索引）根据某一通用属性的值来组织对象，索引将返回一组键值，可用于获取原始对象存储的单个记录。
* Cursor(指针)表示一组值，索引定义时返回一组键值，对象存储定义时一组记录。
* KeyRange(键范围)
* Database(数据库)包含对象存储和索引
* Request(请求)
* Transaction(事物)管理操作的上下文以及维护数据库活动的完整性。
Transaction3种mode:
* IDBTransaction.READ_ONLY(只读)
* IDBTransaction.READ_WRITE(可读可写),              
* IDBTransaction.CHANGE(版本升级