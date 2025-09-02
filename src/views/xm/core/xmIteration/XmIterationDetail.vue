<template>
    <div class="padding">
     <XmIterationEdit :xm-iteration="xmIteration" v-if="xmIteration?.id"/>
    </div>
</template>

<script>
 
import { mapState } from 'pinia'
import { useUserStore } from '@/store/modules/user' 
import { useXmStore } from '@/store/modules/xm'    
import XmIterationEdit from './XmIterationEdit.vue';  

export default {
    name:'XmIterationForProduct', 
    components: { 
        XmIterationEdit
    },
    computed: {
        ...mapState(useUserStore,['userInfo']), 
        ...mapState(useXmStore,['xmIteration'])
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