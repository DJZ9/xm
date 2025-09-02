<template>
		<div class="padding"> 
			<procinst-mng ref="hisFlow" isAll="true" :biz-pid="projectInfo.id" />
		</div>
</template>

<script> 

	import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user'
import { useXmStore,useXmStore2 } from '@/store/modules/xm' 
import ProcinstMng from '@/views/mdp/workflow/hi/procinst/ProcinstListAll.vue';

	export default {
 		computed: {
		    ...mapState(useUserStore,[
		      'userInfo','roles'
				]),
		    ...mapState(useXmStore,[
		      'projectInfo'
				]),
		},
		data() {
			return {
				 load:{ list: false, edit: false, del: false, add: false },//查询中...
				/**end 自定义属性请在上面加 请加备注**/
				editFormVisible:true,
			}
		},//end data
		methods: { 
			/**end 自定义函数请在上面加**/
		},//end methods
		components: {
			//在下面添加其它组件
			ProcinstMng
		},
		mounted() {
		}
	}

</script> 
