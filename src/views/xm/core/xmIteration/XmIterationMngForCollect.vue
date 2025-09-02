<template>
     <xm-iteration-mng :xm-collect="xmCollect" v-if="xmCollect?.id"/>
</template>

<script>
 
import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user' 
import { useXmStore } from '@/store/modules/xm'    
import XmIterationMng from './XmIterationMng.vue';  

export default {
    name:'XmIterationForProduct', 
    components: { 
        XmIterationMng
    },
    computed: {
        ...mapState(useUserStore,['userInfo']), 
        ...mapState(useXmStore,['xmCollect'])
    }, 
    data() {
        return {
            
        }
    },
    methods: {
        
    },
    mounted() {

    }
}

</script>

<style scoped>
</style>