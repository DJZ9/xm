<template> 
	<xm-task-box :key="xmMenu?.menuId" v-if="xmMenu?.menuId" :xmMenu="xmMenu"  queryScope="task"/>
</template> 
<script>
  

	export default { 
		props:['xmMenu'],
	}

</script> 