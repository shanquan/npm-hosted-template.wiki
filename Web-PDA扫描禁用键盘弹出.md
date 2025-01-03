1、思路：

在输入框获得焦点触发focus事件时，给它加上readonly属性，输入框变为只读，虚拟键盘不弹出，短暂延时后移除readonly属性，此时光标还停留在输入框中，可以继续接收通过扫码读取的数据。
```html
<input @focus="stopKeyboard"></input>
stopKeyborad () {
  this.$refs.scanTextbox.setAttribute('readonly', 'readonly');
  setTimeout(() => {
    this.$refs.scanTextbox.removeAttribute('readonly');
  }, 200);
}
```
2、实现：

阻止pda进入页面时输入框自动聚焦导致虚拟键盘自动弹出，使用`v-scan`，源码见`src/plugins/directives.js`，代码示例：
```html
<el-input ref="pickingNum" v-scan></el-input>
```
**注意：输入框自动聚焦请使用focus()而非select()以防v-scan指令不生效**

参考链接：[移动端如何在前端阻止input框获得焦点时手机键盘的弹出](https://blog.csdn.net/DACBE/article/details/89343053)