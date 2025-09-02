<template> 
		 <xm-project-mng  sub-op-type="mng" isTpl="1"/> 
</template>

<script> 

import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user'
import XmProjectMng from './XmProjectMng.vue'
 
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
		XmProjectMng,
	},
	mounted() {
	}
}

</script> 
