<template>
	
		 <xm-dynamics showType="table" v-if="xmIteration?.id" :product-id="xmIteration.productId" :pbizId="xmIteration.id"/>
	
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
				
		    ...mapState(useXmStore,['xmIteration']), 
		},  
	}
</script>

<style scoped />