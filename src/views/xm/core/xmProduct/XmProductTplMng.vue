<template> 
	<xm-product-mng  sub-op-type="mng" isTpl="1"/> 
</template>

<script> 

import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user'
import XmProductMng from './XmProductMng.vue'

export default {  
data() {
 return {  
 }
},//end data
methods: {
	
 /**end 自定义函数请在上面加**/
},//end methods
components: {
 //在下面添加其它组件
 XmProductMng,
},
mounted() {
}
}

</script> 
