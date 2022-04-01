![screenshot](/uploads/71de1ae2903c438d429e30197f30daab/screenshot.gif)

## 组件QuerySelector
`QuerySelector.vue`
```vue
<template>
  <el-row type="flex">
    <div class="el-input-group__prepend" style="width: 80px">
      <el-select v-model="form.model" @change="modelOnChange">
        <el-option v-for="item in data" :key="item.$index" :label="item.label?$t(item.label):$t(item.value)" :value="item.value"></el-option>
      </el-select>
    </div>
    <el-col>
      <el-select v-if="modelType=='list'" v-model="form.modelValue" filterable multiple allow-create collapse-tags clearable @change="onChange">
        <el-option
          v-for="item in listOptions"
          :key="item.$index"
          :label="item.label?$t(item.label):item.value"
          :value="item.value">
        </el-option>
      </el-select>
      <el-select v-if="modelType=='page'" v-model="form.modelValue" filterable multiple allow-create collapse-tags clearable reserve-keyword remote :remote-method="remoteMethod" @change="onChange">
        <el-option
          v-for="item in pageOptions"
          :key="item.$index"
          :label="item.label?$t(item.label):item.value"
          :value="item.value">
        </el-option>
      </el-select>
      <el-input v-if="modelType!='list'&&modelType!='page'" v-model="form.modelValue" :type="modelType" :rows="1" clearable @change="onChange"></el-input>
    </el-col>
  </el-row>
</template>

<script>
export default {
  name: 'querySel',
  created(){
    if(this.data.length)
    this.form.model = this.data.length>this.index?this.data[this.index].value:this.data[0].value;
  },
  props: {
    index: {
      type: Number,
      default: 0
    },
    data: {
      type: Array,
      default: () => []
    }
  },
  computed:{
    modelType(){
      return this.data.find(el=>el.value==this.form.model).type
    },
    listOptions(){
      return this.data.find(el=>el.value==this.form.model).source
    }
  },
  data(){
    return {
      form:{
        model:"",
        modelValue: ""
      },
      pageOptions:[]
    }
  },
  methods:{
    modelOnChange(){
      this.form.modelValue='';
      this.pageOptions=[]
    },
    onChange(){
      let data = {index: this.index}
      data[this.form.model] = this.form.modelValue&&this.modelType=='number'?Number(this.form.modelValue):this.form.modelValue;
      this.$emit('change',data)
    },
    clear(){
      this.form.modelValue = "";
      this.onChange();
    },
    remoteMethod(qs){
      let model = this.data.find(el=>el.value==this.form.model)
      if (qs !== '') {
        let param = {}
        param[model.property.value] = qs
        this.$http.getPage(model.api, param ,1,30).then(res=>{
          this.pageOptions = this.$root.distinct(res.DATA.page.map(el=>{
            let it = {
              value: el[model.property.value]
            }
            if(model.property.label)
            it.label = el[model.property.label]
            return it
          }),'value')
        })
      } else {
        this.pageOptions = [];
      }
    }
  }
}
</script>
```

## 使用示例
`Supplier.vue`查询页面，使用5个`QuerySelector`组件

```vue
<template>
  <div class="Supplier">
    <el-form :inline="true" label-position="right" :model="form" class="form-bar">
      <el-form-item v-for="(item,idx) in queryList" :key="idx">
        <query-selector ref="qs" v-if="queryItems.length" :index="idx" :data="queryItems" @change="getQueryList"></query-selector>
      </el-form-item>
      <el-form-item>
        <el-row type="flex">
          <div class="el-input-group__prepend" style="width: 60px">
            <el-select v-model="form.dateType">
              <el-option :label="$t('createTime')" value="create"></el-option>
              <el-option :label="$t('updateTime')" value="update"></el-option>
            </el-select>
          </div>
          <el-col>
            <el-date-picker
              v-model="form.dateVal"
              type="daterange"
              :start-placeholder="$t('L10605')"
              :end-placeholder="$t('L10606')"
              value-format="yyyy-MM-dd HH:mm:ss"
              :default-time="['00:00:00', '23:59:59']"
            >
            </el-date-picker>
          </el-col>
        </el-row>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="search()">查询</el-button>
        <el-button type="primary" @click="reset">重置</el-button>
      </el-form-item>
    </el-form>
    <!--表格 -->
    <el-table
      stripe
      border
      height="300"
      :data="list"
      :loading="true"
      style="width: 100%">
      <el-table-column
        prop="id"
        label="序号"
        width="60">
      </el-table-column>
      <el-table-column
        prop="code"
        label="供应商代码"
        width="100">
      </el-table-column>
      <el-table-column
        prop="name"
        :show-overflow-tooltip="true"
        class-name="nowrap"
        label="供应商名称">
      </el-table-column>
      <el-table-column
        fixed="left"
        label="操作"
        width="50">
        <template slot-scope="scope">
          <el-tooltip effect="dark" content="删除" placement="top"><el-button @click="del(scope.row)" type="text" icon="el-icon-delete" size="medium"></el-button></el-tooltip>
        </template>
      </el-table-column>
    </el-table>
    <el-pagination style="text-align: center;" @size-change="handleSizeChange" @current-change="handleCurrentChange" :current-page="currentPage"
    :page-sizes="[10, 20, 30, 40, 50]" :page-size="pageSize" layout="total, sizes, prev, pager, next, jumper"
    :total="total">
    </el-pagination>
  </div>
  
</template>

<script>
import QuerySelector from '@/components/QuerySelector.vue';
const queryItems = [{
  "value":"supplier",
  "type": "page",
  "api": "bydBdSupplier",
  "property": {"label":"name","value":"code"}
},{
  "value":"manufacturer",
  "type": "list",
  "api": "bydBdManufacturer",
  "property": {"label":"name","value":"code"}
},{
  "value":"description",
  "type": "textarea"
},{
    value: "location",
    type: "page",
    api: "bydBdSupplier",
    property: { value: "location" }
},{
  "value":"boxQty",
  "type": "number"
},{
  "value":"dcControl",
  "type": "list",
  "source": [{"value":true},{"value":false,"label":"false"}]
}]
export default {
  name: 'Supplier',
  created(){
    this.getPage();
    // get source from api for list data
    let qItems = [];
    queryItems.forEach(async (el)=>{
      if(el.type=='list'&&el.api){
        el.source = (await this.$http.getList(el.api)).DATA.map((it) => {
          let item = {
            value: it[el.property.value]
          };
          if (el.property.label) item.label = it[el.property.label];
          return item;
        });
        el.source = this.$root.distinct(el.source,'value')
        qItems.push(el)
        if(qItems.length==queryItems.length)
        this.queryItems = qItems;
      }else{
        qItems.push(el)
        if(qItems.length==queryItems.length)
        this.queryItems = qItems;
      }
    })
  },
  components: {
    QuerySelector
  },
  mounted(){
    this.$nextTick(()=>{
      this.$root.resizeTable();
    })
  },
  data(){
    return{
      list:[],
      pageSize: 10,
      currentPage: 1,
      total: 0,
      form:{
        dateType: "create",
        dateVal: []
      },
      queryList:new Array(5),
      queryItems:[]
    }
  },
  methods:{
    search(){
      this.currentPage=1;
      this.getPage();
    },
    getPage(){
      var formParams={};
      this.queryList.forEach(el=>{
        for(let k in el){
          if(k!='index'&&(el[k].length||typeof el[k]=='number')){
            formParams[k] = el[k];
          }
        }
      })
      if (this.form.dateVal&&this.form.dateVal[0]) {
        formParams[`${this.form.dateType}TimeBegin`] = this.form.dateVal[0];
        formParams[`${this.form.dateType}TimeEnd`] = this.form.dateVal[1];
      }
      console.log(formParams)
      this.$http.getPage('bydBdSupplier',formParams,this.currentPage,this.pageSize).then(response=>{
        this.list = response.DATA.page;
        this.total = response.DATA.total;
      })
    },
    del(item){
      this.$confirm(`将永久删除此供应商, 是否继续?`, '提示', {
          confirmButtonText: '删除',
          cancelButtonText: '取消',
          type: 'warning'
        }).then(() => {
          this.$http.removeById('bydBdSupplier',item.id).then(()=>{
            this.currentPage=1;
            this.getPage();
          })
        })
    },
    handleSizeChange(val){
      this.pageSize = val;
      this.getPage();
    },
    handleCurrentChange(val){
      this.currentPage = val;
      this.getPage();
    },
    getQueryList(data){
      this.queryList[data.index] = data;
    },
    reset(){
      this.$refs.qs.forEach(el=>{
        el.clear();
      })
    }
  }
}
  </script>
```

## 使用说明
此组件有一些适用条件：
1. 固定列表数据必须先获取数据赋值`source`后再传入`data`;
2. 接口查询列表的字段可通过`property`配置传入`selector`（`api`字段只支持配置路径）;
3. 因为不同`QuerySelector`组件相互独立，不支持组合关联下拉列表；

组件重复数量配置
```js
data(){
    return{
      // ...
      queryList:new Array(5) // 设置显示数量，最好不要超过queryItems数组长度
      // ...
    }
  }
```

`data`查询框内容配置格式说明：示例参见`Supplier.vue`源码中的`queryItems`
```json
const queryItems = [{
  "value":"supplier",
  "type": "page",
  "api": "bydBdSupplier",
  "property": {"label":"name","value":"code"}
},{
  "value":"manufacturer",
  "type": "list",
  "api": "bydBdManufacturer",
  "property": {"label":"name","value":"code"}
},{
  "value":"description",
  "type": "textarea"
},{
    value: "location",
    type: "page",
    api: "bydBdSupplier",
    property: { value: "location" }
},{
  "value":"boxQty",
  "type": "number"
},{
  "value":"dcControl",
  "type": "list",
  "source": [{"value":true},{"value":false,"label":"false"}]
}]
```
1. `value`对应查询字段，`label`（可选）对应显示名称
2. `type` 枚举值：`page`,`list`,`text`,`number`,`textarea`
     `page`类型对应getPage接口查询的下拉列表，`list`类型对应getList接口查询或固定的下拉列表
     text,number,textarea表示用户自定义输入
3. `source`对应`type`=`list`类型的下拉列表,`property`对应下拉列表中显示值和选择值，`label`可选～
4. `api`对应getPage或getList接口中的路径