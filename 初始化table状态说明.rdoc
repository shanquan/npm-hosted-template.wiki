1.给需要初始化的标签或者组件加上key值，key取一个变量:
<customsize-table :tableData="list"
            :allRow="allRow"
            :key="randomKey"
            :auth="auth"
            :currentPage="currentPage"
            :pageSize="pageSize"
            :needOrderNum="needOrderNum"
            :needSelection="needSelection">
2.初始化key值，可以初始化为一个随机数:
 data() {
          return {
              randomKey: Math.random()
         }
                 }
3.更改key值，重置组件：
          refreshTable() {
            this.randomKey = Math.random();
          },