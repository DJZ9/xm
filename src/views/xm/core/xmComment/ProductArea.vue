<template> 
 			<xm-comment-area v-if="xmProduct?.id" :pbiz-id="xmProduct.id"   />
</template>

<script> 

import { mapState } from 'pinia' 
import { useXmStore } from '@/store/modules/xm' 
 
	export default {
 		computed: { 
		    ...mapState(useXmStore,[
		      'xmProduct'
				]),
		},
		 
	}

</script> 
