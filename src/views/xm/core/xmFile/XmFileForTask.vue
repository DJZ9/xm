<template>
	
		 <mdp-select-att v-if="taskId" archive-type="0" crely-type="xm-project" :crely-id="projectId" :bizId="taskId"  subOpType="mng"/>
	
</template>

<script> 
	  
	import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user';  
import { useXmStore } from '@/store/modules/xm';  

	export default {  
		props:["taskId","projectId"],
		computed: {
		    ...mapState(useUserStore,[
		      'userInfo','roles'
				]),  
		}, 
		watch:{
			 
		},
		data() {
			return {  
			}
		},//end data
		methods: {  
			
		},//end methods
		components: {   
			//在下面添加其它组件
		}, 
		activated(){ 
		},
		mounted() {   
		}
	}
</script>

<style scoped />