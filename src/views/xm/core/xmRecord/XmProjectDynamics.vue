<template> 
 			<xm-dynamics v-if="projectInfo?.id" :project-id="projectInfo.id"   />
</template>

<script> 

import { mapState } from 'pinia' 
import { useXmStore } from '@/store/modules/xm' 
 
	export default {
 		computed: { 
		    ...mapState(useXmStore,[
		      'projectInfo'
				]),
		},
		data() {
			return {
				 load:{ list: false, edit: false, del: false, add: false },//查询中... 
			}
		},//end data
		 
	}

</script> 
