给需要初始化的标签或者组件加上key值，key取一个变量
<customsize-table
            :tableData="list"
            :allRow="allRow"
            :key="randomKey"
            :auth="auth"
            :currentPage="currentPage"
            :pageSize="pageSize"
            :needOrderNum="needOrderNum"
            :needSelection="needSelection"
    >
初始化randomKey：
 data() {
          return {
              randomKey: Math.random()
         }
                 }
          //table刷新
          refreshTable() {
            this.randomKey = Math.random();
          },