<template>
   
      <el-menu
        :default-active="infotype"
        mode="horizontal"
        @select="setInfotype"
        class="menus" 
        background-color="rgb(48, 65, 86)"
        text-color="rgb(191, 203, 217)"
        active-text-color="#409eff"
        :router="true"
      >
        
      <el-menu-item :index="'/xm/test/view/overview?casedbId='+testCasedb.id">
        <template #title> 
          
          <div class="flex items-center"
            style="max-width:30em;font-weight: 600; font-size: 24px; color: #E6A23C"  
            :title="testCasedb.name"
          >  
              &nbsp;<el-avatar   style="background-color:#E6A23C;width:50px;min-width: 50px;border: 2px solid silver;"><icon icon="fa:bug" size="24" color="red" style="margin-right:0px;"/></el-avatar> 
              &nbsp;<el-text size="large" truncated type="warning"><div style="font-weight: 600; font-size: 20px; color: #E6A23C" >{{ testCasedb.name}}</div></el-text> 
            
          </div> 
        </template>
        </el-menu-item>
        <el-menu-item :index="'/xm/test/view/case?casedbId='+testCasedb.id">
          <template #title><icon icon="fa-solid:fan"/>用例管理</template>
        </el-menu-item> 
				<el-menu-item :index="'/xm/test/view/flow?casedbId='+testCasedb.id">
					 <template #title><icon icon="fa-solid:american-sign-language-interpreting"/>用例评审</template> 
				</el-menu-item> 
        <el-menu-item :index="'/xm/test/view/plan?casedbId='+testCasedb.id">
          <template #title><icon icon="fa:fire"/>测试计划</template>
        </el-menu-item> 
        <el-menu-item :index="'/xm/pro/test/view/rpt?casedbId='+testCasedb.id">
          <template #title><icon icon="fa:bar-chart"/>统计分析</template>
        </el-menu-item>
 
        <el-menu-item :index="'/xm/test/view/group?casedbId='+testCasedb.id">
          <template #title><icon icon="fa:sitemap"/>团队</template>
        </el-menu-item>  
        
        <el-sub-menu index="zhishi">
          <template #title><icon icon="fa:book"/>知识</template>
          <el-menu-item :index="'/xm/test/view/file?casedbId='+testCasedb.id">
            <template #title><icon icon="ep:document"/>文档</template>
          </el-menu-item>
          <el-menu-item :index="'/xm/test/view/record?casedbId='+testCasedb.id">
            <template #title><icon icon="ep:edit"/>日志</template>
          </el-menu-item>
        </el-sub-menu>

        
        <el-sub-menu index="shezhi">
          <template #title><icon icon="ep:setting"/>设置</template>
          <el-menu-item :index="'/xm/test/view/detail?casedbId='+testCasedb.id">
            <template #title><icon icon="ep:document"/>用例库详情</template>
          </el-menu-item>
          
          <el-menu-item :index="'/xm/test/view/env?casedbId='+testCasedb.id">
            <template #title><icon icon="ep:setting"/>环境变量</template>
          </el-menu-item> 
        </el-sub-menu>
        <el-menu-item :index="'/'">
          <template #title><icon icon="fa:home"/></template>
        </el-menu-item>
        <el-menu-item>
           <Screenfull class="custom-hover" color="var(--top-header-text-color)"/> 
        </el-menu-item>
 
      </el-menu> 
  
</template>

<script> 
 
 
import { Screenfull } from '@/layout/components/Screenfull'
import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user'
import { useXmStore } from '@/store/modules/xm'

export default {
  props: ["visible"],
  computed: {
    ...mapState(useUserStore,["userInfo", "roles"]),
    ...mapState(useXmStore,['testCasedb']),
  },
  watch: {
    $route:{
      handler(newVal,oldValu){ 
        this.infotype=newVal.fullPath 
      },
      deep:true,
      immediate:true,
    }
  },
  data() {
    return { 
      infotype:'',  
    };
  }, //end data
  methods: {    
    setInfotype(infotype) {  
        this.infotype = infotype;  
    },   
     
  }, //end methods
  components: {
    Screenfull
    //在下面添加其它组件
  }, 
  mounted() {   
    this.infotype=this.$route.fullPath
  },
};
</script>

<style rel="stylesheet/scss" lang="scss" scoped>
.menus {
  .el-menu-item {  
    padding-left: 10px !important; 
    padding-right: 10px !important; 
  }
}
.menus {
  .el-sub-menu{ 
    width:110px; 
  }
}
/* 超过宽度则用...代替 */
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.step-btn{
	margin-left:0px;margin-bottom: 5px;
}
</style>
