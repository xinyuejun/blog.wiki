### js 如何控制权限
背景：js 中没有二进制单位，只能如何通过二进制来表示权限问题
```
{
    // 增加
    add: true, 
    // 删除
    delete: true, 
    // 修改
    update: true, 
    // 查看
    read: true
}
```
```
function formatAuth (str) {
    let binaryArr = []
    let authStr = str
    let options = {
        // 增加
        add: false, 
        // 删除
        delete: false, 
        // 修改
        update: false, 
        // 查看
        read: false
    }
    if (authNum.length !== 4 && typeof authNum !== 'string') {
        return  
    }
    // 转换成二进制
    binaryArr = authStr.split("")
    if (binaryArr[0] === "1") {
        options.read = true
    }
    if (binaryArr[1] === "1") {
        options.updata = true
    }
    if (binaryArr[2] === "1") {
        options.delete = true
    }
    if (binaryArr[3] === "1") {
        options.add = true
    }
    return opt
}
```