<template> 
	<xm-task-box :key="xmCollect?.id" v-if="xmCollect?.id" :xmCollect="xmCollect"  queryScope="planTask"/>
</template> 
<script>
 
import { mapState } from 'pinia'
import { useXmStore } from '@/store/modules/xm' 

	export default { 
		computed: { 
			...mapState(useXmStore,[ 'xmCollect']),   
		},  
	}

</script> 