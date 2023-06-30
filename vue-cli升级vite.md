### package.json(vue-cli only)
```json
{
"scripts": {
        "serve": "vue-cli-service serve",
        "build": "vue-cli-service build"
},
"devDependencies": {
        "@vue/cli-plugin-babel": "~4.5.18",
        "@vue/cli-plugin-eslint": "~4.5.18",
        "@vue/cli-service": "~4.5.18",
        "babel-eslint": "^10.1.0",
        "eslint": "^6.7.2",
        "eslint-plugin-vue": "^6.2.2"
}
}
```

### package.json(vite only)
```json
{
"scripts": {
        "dev": "vite",
        "v:build": "vite build",
        "preview": "vite preview",
},
"devDependencies": {
        "@originjs/vite-plugin-require-context": "^1.0.9",
        "@vitejs/plugin-legacy": "^4.0.4",
        "vite": "^4.3.9",
        "vite-plugin-html": "^3.2.0",
        "vite-plugin-vue2": "^2.0.3",
        "vue-template-compiler": "~2.7.14"
}
}
```


### package.json(vite & vue-cli)
```json
{
"scripts": {
        "dev": "vite",
        "v:build": "vite build",
        "preview": "vite preview",
        "serve": "vue-cli-service serve",
        "build": "vue-cli-service build"
},
"devDependencies": {
        "@vue/cli-plugin-babel": "~4.5.18",
        "@vue/cli-plugin-eslint": "~4.5.18",
        "@vue/cli-service": "~4.5.18",
        "babel-eslint": "^10.1.0",
        "babel-plugin-component": "^1.1.1",
        "eslint": "^6.7.2",
        "eslint-plugin-vue": "^6.2.2",
        "@originjs/vite-plugin-require-context": "^1.0.9",
        "@vitejs/plugin-legacy": "^4.0.4",
        "vite": "^4.3.9",
        "vite-plugin-html": "^3.2.0",
        "vite-plugin-vue2": "^2.0.3",
        "vue-template-compiler": "~2.7.14"
}
}
```

### 注意事项
1. vite对node版本要求：`^14.18.0 || >=16.0.0`
2. vite构建需在`public/index.html`中添加`<script type="module" src="/src/main.js"></script>`
3. `vite.config.js`中需添加`process.env.BASE_URL = "/admin"`, vue-cli中会自动添加
4. 仅vite构建时（未安装@vue/cli-plugin-babel），`babel.config.js`，`presets`配置为`@babel/env`，不支持`@vue/app`
5. 支持路由和语言包自动加载的项目，vite和vue-cli支持的语法不同，`@originjs/vite-plugin-require-context`插件支持兼容；
6. `commonJS`支持（`Qs`及`@riophae/vue-treeselect`）需要安装配置`@originjs/vite-plugin-commonjs`；
```js
import { viteCommonjs } from '@originjs/vite-plugin-commonjs'
//...
return defineConfig({
plugins: [
            viteCommonjs(),
//...
],
//...
optimizeDeps:{
            exclude:['el-input-ex'], //`el-input-ex`的`vue`扩展问题
            include:['@riophae/vue-treeselect']
        },
})
```
7. `node_modules`中的包默认被排除在预构建之外，比如`el-input-ex`的`vue`扩展问题以及`user-sys`包的`require-context`未能处理，待解决；
x. `user-sys^1.0.6`后的版本同时支持vite和vue-cli自动加载，如果要在vue-cli项目中升级`user-sys^1.0.6`遇到`import.meta.glob`报错，需要在`vue.config.js`中配置：
```js
configureWebpack: {
        module: {
            rules:[{
                test: /router.*.js|zh-CN.*.js/,
                loader: require.resolve('@open-wc/webpack-import-meta-loader'),
            }],
        }
    },
```

### REF
- [Vite介绍和原理解析](https://juejin.cn/post/6992200385561624607)
- [vue-cli 老项目 vite 迁移记录](https://juejin.cn/post/7010571160060428318)
