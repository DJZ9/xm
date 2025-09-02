<template>
		<div class="padding">
 			<xm-product-setting v-if="xmProduct?.id" :xm-product="xmProduct"   @fields-change="onEditFields" ref="productEdit" />
		</div>
</template>

<script> 

	import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user'
import { useXmStore,useXmStore2 } from '@/store/modules/xm' 
	import  XmProductSetting from './XmProductSetting.vue';//修改界面

	export default {
 		computed: {
		    ...mapState(useUserStore,[
		      'userInfo','roles'
				]),
		    ...mapState(useXmStore,[
		      'xmProduct'
				]),
		},
		data() {
			return {
				 load:{ list: false, edit: false, del: false, add: false },//查询中...
				/**end 自定义属性请在上面加 请加备注**/
				editFormVisible:true,
			}
		},//end data
		methods: { 
			onEditFields(res,isOk,params,row){  
				useXmStore2().setProjectInfo(row) 
			}
			/**end 自定义函数请在上面加**/
		},//end methods
		components: {
			//在下面添加其它组件
			XmProductSetting,
		},
		mounted() {
		}
	}

</script> 
