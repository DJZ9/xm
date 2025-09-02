<template> 
 			<xm-comment-area v-if="testCasedb?.id" :pbiz-id="testCasedb.productId" :biz-id="testCasedb.id"   />
</template>

<script> 

import { mapState } from 'pinia' 
import { useXmStore } from '@/store/modules/xm' 
 
	export default {
 		computed: { 
		    ...mapState(useXmStore,[
		      'testCasedb'
				]),
		},
		 
	}

</script> 
