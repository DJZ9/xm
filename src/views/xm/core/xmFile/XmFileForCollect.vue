<template>
	
	<mdp-select-att v-if="xmCollect?.id"  archive-type="0" crely-type="xm-collect" :crely-id="xmCollect.id"  subOpType="mng"/>

</template>

<script> 
	
import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user';  
import { useXmStore } from '@/store/modules/xm';   

export default {  
	computed: {
			...mapState(useUserStore,[
				'userInfo','roles'
			]), 
			
			...mapState(useXmStore,['xmCollect']), 
	}, 
	watch:{
		 
	},
	data() {
		return {  
		}
	},//end data
	methods: {  
		
	},//end methods
	components: {   
		//在下面添加其它组件
	}, 
	activated(){ 
	},
	mounted() {   
	}
}
</script>

<style scoped />