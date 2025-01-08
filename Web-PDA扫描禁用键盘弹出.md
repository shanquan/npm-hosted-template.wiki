1、思路：

在输入框获得焦点触发focus事件时，给它加上`inputmode`属性`none`，输入框变为只读，虚拟键盘不弹出，此时光标还停留在输入框中，可以继续接收通过扫码读取的数据。

如果用户想要手动使用虚拟键盘输入，点击输入框会先触发`focus`再触发`click`事件，在click事件中移除inputmode属性，此时虚拟键盘正常弹出。

参考链接：[inputmode](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Global_attributes/inputmode)

**2、实现：**

阻止pda进入页面时输入框自动聚焦导致虚拟键盘自动弹出，使用`v-scan`，指令源码：
```js
/**
       * 扫描输入，禁用键盘inputmode(指令实现)
       * @usage: <el-input v-scan />
       * 如果代码focus输入框，触发focus不会触发click，不弹出虚拟键盘
       * 如果手动点击输入框，先触发focus再触发click，弹出虚拟键盘(前提)
       */
Vue.directive('scan', {
  inserted (el) {
    const ipt = el.querySelector('input')
    ipt.setAttribute('v-scan','')
    ipt.addEventListener('focus', () => {
      ipt.setAttribute('inputmode','none')
    })
    ipt.addEventListener('click',()=>{
      ipt.removeAttribute('inputmode')
    })
  }
})
```
代码示例：
```html
<el-input ref="pickingNum" v-scan></el-input>
```
有些项目PDA使用angularJS进行开发，下面是对应的指令源码：
```js
angular.module('mes.controllers', [])
.controller(......)
......
.directive('ngscan', function() { // 解决PDA扫描键盘弹出问题
        return {
            restrict: 'A',
            restrict: 'A', // 只匹配属性名称
            priority: 1, // 优先级为 1
            terminal: false, // 不停止运行其他优先级更低的 Directive
            replace: false, // 不替换应用了 Directive 的元素
            scope: false, // 使用父级作用域
            link: function(scope, element, attrs) {
                var isClick = false; // 预防手动点击的时候click事件比focus事件先触发
                element.on('focus', function(event) {
                    if(isClick) {
                        isClick = false;
                        return;
                    }
                    let ipt = event.target;
                    ipt.setAttribute('v-scan','')
                    ipt.setAttribute('inputmode','none')
                    setTimeout(()=>{
                        ipt.removeAttribute('inputmode');
                    }, 200)
                });
                element.on('click', function(event) {
                    isClick = true;
                    event.target.removeAttribute('inputmode')
                })
                // 当作用域被销毁时，移除事件监听器
                scope.$on('$destroy', function() {
                    element.off('focus');
                });
            }
        }
    })
```
代码示例：
```html
<input ngscan type="text" id="{{item.id}}" ng-model="data[item.model]" ng-keypress="onKeyPress(event)">
```
**注意：**
**1、输入框自动聚焦请使用focus()而非select()以防v-scan指令不生效**

**~~2、带有filterable属性的el-select组件(示例：`WMS3.0`出库管理-特殊发料`/wmsSpecialNeedSendMaterials`)，因组件自身会改变readonly属性导致v-scan指令失效，需要通过`this.$root.closeKeyboard();`手动关闭虚拟键盘，并且只在运行打包好的apk时生效~~**

**2、将readonly属性改为inputmode后el-select和el-input组件均可支持指令，无需进行手动关闭**

如遇浏览器版本较低，`inputmode`无效不支持的情况，优先升级安装`Chrome`浏览器，如无法升级，可以使用`readonly`版本`v-scan`指令：

```js
//在输入框获得焦点触发focus事件时，给它加上readonly属性，输入框变为只读，虚拟键盘不弹出。
//短暂延时后移除readonly属性，此时光标还停留在输入框中，可以继续接收通过扫码读取的数据。
Vue.directive('scan', {
        inserted (el) {
          const ipt = el.querySelector('input')
          ipt.setAttribute('v-scan','')
          ipt.addEventListener('focus', () => {
              ipt.setAttribute('readonly','readonly')
              setTimeout(() => {
                ipt.removeAttribute('readonly');
              },200)
          })
          ipt.addEventListener('click',()=>{
            ipt.removeAttribute('readonly')
          })
        }
      })
```

```html
<input @focus="stopKeyboard"></input>
stopKeyborad () {
  this.$refs.scanTextbox.setAttribute('readonly', 'readonly');
  setTimeout(() => {
    this.$refs.scanTextbox.removeAttribute('readonly');
  }, 200);
}
```
参考链接：[移动端如何在前端阻止input框获得焦点时手机键盘的弹出](https://blog.csdn.net/DACBE/article/details/89343053)

3、[历史研究过程(无结果)](http://10.12.5.188:10023/appdev/mes3/-/wikis/PDA开发说明#已关闭pda-js开发中焦点移动问题-可使用v-scan指令通过inputmode设置实现禁用键盘)


