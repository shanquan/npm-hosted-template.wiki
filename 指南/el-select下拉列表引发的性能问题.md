下拉列表是页面中比较容易产生性能问题的点，以ElementUI中的`el-select`为例进行说明（其他框架同理），有以下三种实现方式：

1. 最简单，页面加载时调接口获取所有数据直接加载，适合**数据量不超过200条**
```html
<el-select v-model="form.shoporder" @visible-change="shoporderVisibleChange" :loading="shoporderLoading" clearable filterable>
    <el-option
    v-for="shoporder in shoporderList"
    :key="shoporder.id"
    :label="shoporder.shoporder"
    :value="shoporder.shoporder">
    </el-option>
</el-select>
```
```js
//... 默认值：true
shoporderLoading: true
//...
this.$http.getList("mesShoporder", {}).then((res) => {
  this.shoporderList = res.DATA;
  this.shoporderLoading = false;
});
//...
shoporderVisibleChange(flag) {
      // 打开下拉框，如果值清空则重新检索数据源
      if (flag&&!this.form.shoporder) {
        this.shoporderLoading = true;
        this.$http.getList("mesShoporder", {}).then((res) => {
          this.shoporderList = res.DATA;
          this.shoporderLoading = false;
        });
      }
}
```

2. 当**数据量在1千~2万之间**时，页面生成大量dom，会影响性能。所以缓存列表数据，需要增加条件筛选，每次仅显示30条左右。代码示例如下：
```html
<el-select filterable :filter-method="filterMethod" @visible-change="shoporderVisibleChange" v-model="checkListDefines.shoporders" multiple clearable :placeholder="$t('pleaseSelect')">
  <el-option
    v-for="item in filterList"
    :key="item.id"
    :label="item.shoporder"
    :value="item.shoporder">
  </el-option>
</el-select>
```
```js
this.$http.getList("mesShoporder", {}).then(res=>{
  this.shoporderList = res.DATA
  // 获取数据后缓存，默认只显示前30条
  this.filterList = this.shoporderList.slice(0,30)
  // PS：编辑页面中，当下拉框的显示值与绑定值不同时，需要在列表中添加已选的值。以物料组为例：（全局搜`this.$http.getList("mesMatGroups"`）
  // this.listMatGroupsFilter = this.listMatGroups.filter((el,idx)=>{
  //        return idx<30 || el.id == this.form.matGroupName
  //      })
})
// 添加过滤器，输入查询字符串后，进行匹配并显示匹配结果
filterMethod(qs){
  this.filterList = qs ? this.shoporderList.filter(el=>{return 
  el.shoporder.indexOf(qs)>-1}).slice(0,30):this.shoporderList.slice(0,30)
  // PS：编辑页面中，当下拉框的显示值与绑定值不同时，需要在列表中添加已选的值。以物料组为例：
  // this.listMatGroupsFilter = qs ? this.listMatGroups.filter(el=>{return el.name.indexOf(qs)>-1}).slice(0,30) : this.listMatGroups.filter((el,idx)=>{
  //        return idx<30 || el.id == this.form.matGroupName
  //  });
}
// 打开下拉框，如果值清空则重新检索数据源
shoporderVisibleChange(flag){
  if(flag&&!this.form.shoporder){
    this.filterMethod()
  }
}
```

3. 当**数据量>10万**时，建议通过接口查询列表，不在页面缓存列表，通过输入字符每次调getPage接口查询匹配列表（对接口的调用次数会有所增加）
```html
<el-select filterable remote :remote-method="remoteMethod" @visible-change="shoporderVisibleChange" v-model="checkListDefines.shoporders" multiple clearable :placeholder="$t('pleaseSelect')">
  <el-option
    v-for="item in shoporderList"
    :key="item.id"
    :label="item.shoporder"
    :value="item.shoporder">
  </el-option>
</el-select>
```
```js
remoteMethod(qs) {
  let param = {}
  if(qs){
    param.shoporder = qs
  }
  this.$http.getPage("mesShoporder",param,1,30).then(res=>{
    this.shoporderList = res.DATA.page
  })
}
// 打开下拉框，如果值清空则重新检索数据源
shoporderVisibleChange(flag){
  if(flag&&!this.form.shoporder){
    this.remoteMethod()
  }
}
```

### pitfall
如遇到输入字符被自动清空的情况，需检查`:key`值存在且唯一。例如`getDistinctMatNo`接口返回数据的id均为null,以下代码会引发此类问题：
```html
<el-select filterable clearable :filter-method="matsFilterMethod" v-model="editForm.rawMatNo" :disabled="form.usedFlag=='Y'&&editForm.id!=''"
:placeholder="$t('pleaseSelect')" @change="setVersion">
   <!-- matNo.id为null且存在重复，改为matNo.matNo后正常 -->      
  <el-option v-for="matNo in matsFilter" :key="matNo.id" :label="matNo.matNo" :value="matNo.matNo"></el-option>
</el-select>
```