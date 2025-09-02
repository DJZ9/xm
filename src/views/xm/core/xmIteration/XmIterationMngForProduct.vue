<template>
     <xm-iteration-mng :xm-product="xmProduct" v-if="xmProduct?.id"/>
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
        ...mapState(useXmStore,['xmProduct'])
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