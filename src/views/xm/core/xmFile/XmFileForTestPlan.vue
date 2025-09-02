<template>
	
	<mdp-select-att v-if="testCasedb?.id" archive-type="0" crely-type="xm-product" :crely-id="testCasedb.productId" :bizId="testPlanId"  subOpType="mng"/>

</template>

<script> 
	
import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user';  
import { useXmStore } from '@/store/modules/xm';   

export default {  
	props:['testPlanId'],
	computed: {
			...mapState(useUserStore,[
				'userInfo','roles'
			]), 
			
			...mapState(useXmStore,['testCasedb']), 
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