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
        "@open-wc/webpack-import-meta-loader": "^0.4.7",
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
        "@open-wc/webpack-import-meta-loader": "^0.4.7",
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
5. 支持路由和语言包自动加载的项目，vite和vue-cli支持的语法不同，需要进行兼容：

```js
// 自动合并routers下所有router.xx.js（公共）和views下所有router.xx.js（页面）
try{
    if(process.env.npm_lifecycle_script=='vite'){
        const files = import.meta.glob("./router.*.js",{eager:true});
        const viewFiles = import.meta.glob("@/views/**/router.*.js",{eager:true});
        for (const path in files) {
            const obj = files[path].default;
            if (obj){
                routers.push(...obj.router);
            }
        };
        for (const path in viewFiles) {
            const obj = viewFiles[path].default;
            if (obj){
                routers.push(...obj.router);
            }
        };
    }else{
        const files = require.context("./", false, /^\.\/router.*\.js$/);
        const viewFiles = require.context("@/views/", true, /router.*\.js$/);
        files.keys().forEach((file) => {
            const obj = files(file).default;
            if (obj){
                routers.push(...obj.router);
            }
        });
        viewFiles.keys().forEach((file) => {
            // console.log(file)
            const obj = viewFiles(file).default;
            if (obj){
                routers.push(...obj.router);
            }
        });
    }
}catch(e){}
```

6. `user-sys^1.0.6`后的版本同时支持vite和vue-cli自动加载，如果要在vue-cli项目中升级`user-sys^1.0.6`遇到`import.meta.glob`报错，需要在`vue.config.js`中配置：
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
