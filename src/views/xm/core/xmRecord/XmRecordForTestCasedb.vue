<template>
	
		 <xm-dynamics showType="table" v-if="testCasedb?.id" :product-id="testCasedb.productId"  :topId="testCasedb.id"/>
	
</template>

<script> 
	  
	import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user'; 
import { useXmStore } from '@/store/modules/xm';  

	export default {  
		computed: {
		    ...mapState(useUserStore,[
		      'userInfo','roles'
				]), 
				
		    ...mapState(useXmStore,['testCasedb']), 
		},  
	}
</script>

<style scoped />