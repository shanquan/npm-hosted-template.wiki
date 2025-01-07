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

阻止pda进入页面时输入框自动聚焦导致虚拟键盘自动弹出，使用`v-scan`，指令源码：
```html
Vue.directive('scan', {
  inserted (el) {
    const ipt = el.querySelector('input')
    ipt.addEventListener('focus', () => {
      ipt.setAttribute('readonly','readonly')
      ipt.setAttribute('v-scan','')
      setTimeout(() => {
        ipt.removeAttribute('readonly');
        ipt.removeAttribute('v-scan')
      },200)
    })
    ipt.addEventListener('click',()=>{
      if(ipt.hasAttribute('v-scan')&&!el.classList.contains('el-select'))
      ipt.removeAttribute('readonly')
    })
  }
})
```
代码示例：
```html
<el-input ref="pickingNum" v-scan></el-input>
```
**注意：1、输入框自动聚焦请使用focus()而非select()以防v-scan指令不生效**

**2、带有filterable属性的el-select组件(示例：`WMS3.0`出库管理-特殊发料`/wmsSpecialNeedSendMaterials`)，因组件自身会改变readonly属性导致v-scan指令失效，需要通过`this.$root.closeKeyboard();`手动关闭虚拟键盘，并且只在运行打包好的apk时生效**

参考链接：[移动端如何在前端阻止input框获得焦点时手机键盘的弹出](https://blog.csdn.net/DACBE/article/details/89343053)