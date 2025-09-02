<template>  
<div class="center">
  <div>商业版功能，请联系商务 联系人：陈先生 电话 </div>
  <div>{{appShortTitle}}客服微信二维码</div>
  <img :src="kfImg"/>
</div>

</template>

<script>  

import kfImg from '/mm_wx_kf_qrcode.png'
export default {
  data(){
    return {
      appShortTitle:import.meta.env.VITE_APP_SHORT_TITLE,
      kfImg: kfImg
    }
  }
}
</script> 