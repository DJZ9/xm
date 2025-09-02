<template> 
 			<xm-dynamics v-if="xmProduct?.id" :product-id="xmProduct.id"   />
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
		data() {
			return {
				 load:{ list: false, edit: false, del: false, add: false },//查询中... 
			}
		},//end data
		 
	}

</script> 
