<template>
				<xm-task-box v-if="xmCollect?.id"  :xm-collect="xmCollect" :params="{milestone:'1'}"  queryScope="planTask"/>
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
