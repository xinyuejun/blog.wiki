* 通过链接传递base64编码后的参数时要用encodeURIComponent编码，再用decodeURIComponent解码，因base64编码可能会出现等于号，链接会将等号转成%3D，这样直接base64解码会出错
* path-to-regexp
* karma 配合 webpack 可以测试 ES6 代码
* cookie设为httpOnly，js就获取不到
* Object.assign 是浅拷贝,以后使用要注意
* waka time 可以统计 coding time
* webpack自带uglifyjs压缩es6+会报错，解决单独使用uglifyjs-webpack-plugin去压缩；
* VScode 在线编辑器：https://stackblitz.com/
* [多页面打包](https://github.com/bailicangdu/vue2-elm https://github.com/bluefox1688/vue-cli-multi-page)
* [67 个节省开发者时间的实用工具、库与资源（前端向）](https://zhuanlan.zhihu.com/p/29388576?group_id=893178197385027584)\
* [寻找并删除Git记录中的大文件](http://harttle.com/2016/03/22/purge-large-files-in-gitrepo.html)(https://kyriejoshua.github.io/jo.github.io/2016/07/17/how-to-clear-huge-files-in-git/)