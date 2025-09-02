<template>
				<xm-task-box   :sel-project="projectInfo" :params="{milestone:'1'}"  queryScope="planTask"/>
</template>

<script>
import { mapState } from 'pinia'
import { useXmStore } from '@/store/modules/xm' 

	export default { 
		computed: { 
			...mapState(useXmStore,[ 'projectInfo']),   
		},  
	}

</script> 
