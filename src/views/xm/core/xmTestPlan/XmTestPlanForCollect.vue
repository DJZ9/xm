<template>
    <XmTestPlanMng  v-if="xmCollect?.id" :params="{collectId:xmCollect?.id}" :xmCollect="xmCollect"/>
</template>

<script>
 
 import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user'
import { useXmStore } from '@/store/modules/xm'
import XmTestPlanMng from './XmTestPlanMng.vue'
export default {
    name:'XmTestPlanForCollect', 
    components:{XmTestPlanMng},
    computed: {
        ...mapState(useUserStore,['userInfo']),
        ...mapState(useXmStore,['xmCollect']), 
    }, 
}

</script>

<style scoped />
