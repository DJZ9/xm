<template>
	
		 <xm-dynamics showType="table" v-if="xmCollect?.id" :collect-id="xmCollect.id"/>
	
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
		    ...mapState(useXmStore,['xmCollect']), 
		},  
	}
</script> 