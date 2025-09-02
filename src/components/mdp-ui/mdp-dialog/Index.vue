<script lang="ts" setup>

import { getCurrentInstance,defineEmits,defineExpose,useAttrs,useSlots } from 'vue'
import { propTypes } from '@/utils/propTypes'
import { isNumber } from '@/utils/is' 
defineOptions({ name: 'MdpDialog' })
const emit = defineEmits(['update:modelValue','close']);

const slots = useSlots()
const currInstance = getCurrentInstance()
const props = defineProps({
  destroyOnClose: propTypes.bool.def(false),
  data:propTypes.object.def({}),
  modelValue: propTypes.bool.def(false),
  title: propTypes.string.def('弹窗'),
  fullscreen: propTypes.bool.def(false),
  width: propTypes.oneOfType([String, Number]).def('60%'),
  scroll: propTypes.bool.def(false), // 是否开启滚动条。如果是的话，按照 maxHeight 设置最大高度
  maxHeight: propTypes.oneOfType([String, Number]).def('400px'),
  top:propTypes.oneOfType([String, Number]).def('20px'),
})
const visible = ref(false)
const value = computed({ 
      set(val:boolean){ 
        emit('update:modelValue',val)
        visible.value=val
        if(val==false){
          emit('close')
        }
      },
      get(){  
        return props.modelValue||visible.value
      }  
})
const getBindValue = computed(() => {
  const delArr: string[] = ['fullscreen', 'title', 'maxHeight', 'appendToBody']
  const attrs = useAttrs()
  const obj = { ...attrs, ...props }
  for (const key in obj) {
    if (delArr.indexOf(key) !== -1) {
      delete obj[key]
    }
  }
  return obj
})

const isFullscreen = ref(false)
isFullscreen.value=props.fullscreen

const toggleFull = () => {
  isFullscreen.value = !unref(isFullscreen)
}

const myTitle = ref(null)
const data3 = ref({} as any)
const open = (data2) => { 
  visible.value=true 
  if(data2 && data2.title){
    myTitle.value=data2.title
  }
  if(data2){
    data3.value=data2
  }else{
    data3.value={}
  }
}

const close = () => { 
   value.value=false
}

currInstance.close=close
currInstance.open=open
const dialogHeight = ref(isNumber(props.maxHeight) ? `${props.maxHeight}px` : props.maxHeight)

watch(
  () => isFullscreen.value,
  async (val: boolean) => {
    await nextTick()
    
    if (val) {
      const windowHeight = document.documentElement.offsetHeight
      dialogHeight.value = `${windowHeight - 56 - (slots.footer ? 32 : 0)}px`
    } else {
      dialogHeight.value = isNumber(props.maxHeight) ? `${Math.round(props.maxHeight)}px` : props.maxHeight
    }
  },
  {
    immediate: true
  }
)

const dialogStyle = computed(() => {
  
  return {
    maxHeight: unref(dialogHeight)
  }
})
defineExpose({
  open,close
})
</script>

<template>
  <ElDialog
    v-bind="getBindValue"
    v-model="value"
    :close-on-click-modal="false"
    :fullscreen="isFullscreen"
    :width="width"
    lock-scroll
    draggable 
    :show-close="false"
    append-to-body
    :destroy-on-close="destroyOnClose"
    :top="top"
  >
    <template #header="{ close }">
      <div class="my-header">
        <slot name="title">
          {{ myTitle||title }}
        </slot> 
        <div>
          <slot name="toolbar">

          </slot>
          <el-button @click="toggleFull">
            <Icon 
              class="is-hover cursor-pointer"
              :icon="isFullscreen ? 'radix-icons:exit-full-screen' : 'radix-icons:enter-full-screen'" 
              hover-color="var(--el-color-primary)" 
            /> 
          </el-button> 
          <el-button type="danger" @click="close">
            <el-icon class="el-icon--left"><CircleCloseFilled /></el-icon>
            关闭
          </el-button>
        </div>
      </div> 
          
    </template>   
    <ElScrollbar v-if="scroll===true" :style="dialogStyle">
        <slot  :visible="value" :title="myTitle||title" :data="data3?data3:{}" :dialog="currInstance"></slot>
      </ElScrollbar>
      <slot v-else :visible="value" :title="myTitle||title" :data="data3?data3:{}" :dialog="currInstance"></slot>
   
    <template v-if="slots.footer" #footer>
      <slot name="footer" :visible="value" :title="myTitle||title" :data="data3?data3:{}" :dialog="currInstance"></slot>
    </template>
  </ElDialog>
</template>
<style scoped>
.my-header {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  gap: 16px;
}
</style>
