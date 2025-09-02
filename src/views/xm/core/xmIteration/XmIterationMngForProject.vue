<template>
     <xm-iteration-mng :sel-project="projectInfo" v-if="projectInfo?.id"/>
</template>

<script>
 
import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user' 
import { useXmStore } from '@/store/modules/xm'    
import XmIterationMng from './XmIterationMng.vue';  

export default {
    name:'XmIterationForProject', 
    components: { 
        XmIterationMng
    },
    computed: {
        ...mapState(useUserStore,['userInfo']), 
        ...mapState(useXmStore,['projectInfo'])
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