<template>
	
		 <xm-dynamics showType="table" v-if="projectInfo?.id" :project-id="projectInfo?.id"/>
	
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
		    ...mapState(useXmStore,['projectInfo']), 
		},  
	}
</script>

<style scoped />