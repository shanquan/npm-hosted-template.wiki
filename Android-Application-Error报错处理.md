移动端协议`file:///`仅支持SPA模式开发，假如执行类似`this.$router.go(0)`或`window.location.href=...`会报`Application Error`的错误

处理方式：转换为`this.$router.push()`或添加`if(!this.$root.isMobile())`判断。