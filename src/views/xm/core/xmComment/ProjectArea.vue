<template> 
 			<xm-comment-area v-if="projectInfo?.id" :pbiz-id="projectInfo.id"   />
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
		 
	}

</script> 
