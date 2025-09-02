<template> 
 			<xm-comment-area v-if="xmIteration?.id" :pbiz-id="xmIteration.productId" :biz-id="xmIteration.id"   />
</template>

<script> 

import { mapState } from 'pinia' 
import { useXmStore } from '@/store/modules/xm' 
 
	export default {
 		computed: { 
		    ...mapState(useXmStore,[
		      'xmIteration'
				]),
		},
		 
	}

</script> 
