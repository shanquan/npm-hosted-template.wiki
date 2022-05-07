移动端协议`file:///`仅支持SPA模式开发，假如执行类似`this.$router.go(0)`或`window.location.href=...`或`location.reload()`会报`Application Error`的错误

处理方式：
1. 转换为`this.$router.push()`
2. 添加`if(!this.$root.isMobile())`判断，移动端不执行刷新
3. window.location.href=`${window.location.origin}${process.env.BASE_URL?process.env.BASE_URL:'/'}index.html`;
4. 移动端使用`index.html#/`可能兼容性更好;
