<template> 
    <XmWorkloadSetDayList :xm-collect="xmCollect" v-if="xmCollect?.id"/> 
</template>

<script> 
import XmWorkloadSetDayList from './WorkloadSetDayList.vue';
import { mapState } from 'pinia'
import { useXmStore } from '@/store/modules/xm'
export default {  
  
  computed: {
    ...mapState(useXmStore, ["xmCollect"]),
  },
  components: {
    XmWorkloadSetDayList,
  }, 

}
</script> 

