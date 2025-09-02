<template>
  <div class="comment-list-box">
    <div class="comment-list">
      <!-- 回复 -->
      <div v-if="self.pid" class="list-item clear-bd">
        <div class="top-msg">
          <div class="info" @click="toPersonCenter(self)" style="cursor: pointer;">
            <el-space>
            <span class="user-avatar">
              <el-avatar size="small"  :src="officeUser"> <icon icon="ep:user"/> </el-avatar>
              </span>
             <span class="user-name">{{ self.username }} </span>
            <span class="time">{{ $mdp.formatDate(self.cdate,'YYYY-MM-DD HH:mm:ss') }}</span>
          </el-space>
          </div>
          <div class="btns">
            <span v-if="!self.isPraise" class="like"  @click="praiseComment(self)" ><Icon icon="fa:heart-o" />{{ self.ups }}</span>
            <span v-else class="like"><Icon icon="fa:heart" color="red"  />{{ self.ups }}</span>
            <span class="reply" @click="isShow = true"><i class="s-comment"></i>回复</span>
          </div>
        </div>
        <div class="bottom-con">
          <span class="con">{{ self.context }}</span>
        </div>
        <!-- 递归组件 -->
        <div v-if="self.childList?.length < flagNum || showAll" class="child-box">
          <xm-comment-list v-for="(child, index) in self.childList" :modelValue="child" :parent="self" :key="index" />
        </div>
        <!-- 查看全部 -->
        <div v-if="self.childList?.length >= flagNum ||self.childNums>0" class="show-all">
          <span @click="viewAll">{{ !showAll ? ` ${self.childNums||0} 条回复 >>` : `<< 收起` }}</span>
        </div>
      </div>
      <!-- 评论 -->
      <div v-else class="list-item">
        <div class="top-msg">
          <div class="info" @click="toPersonCenter(self)" style="cursor: pointer;">
            <el-space>
              <span class="user-avatar">
                <el-avatar size="small"  :src="officeUser"> <icon icon="ep:user"/> </el-avatar>
              </span>
             <span class="user-name">{{ self.username }}</span>
            <span class="time">{{ $mdp.formatDate(self.cdate,'YYYY-MM-DD HH:mm:ss') }}</span>
          </el-space>
          </div>
          <div class="btns">
            <span v-if="!self.isPraise" class="like" @click="praiseComment(self)"><Icon icon="fa:heart-o"  />{{ self.ups }}</span>
            <span v-else class="like"><Icon icon="fa:heart" color="red"  />{{ self.ups }}</span>
            <span class="reply" @click="isShow = true"><i class="s-comment"></i> 回复</span>
          </div>
        </div>
        <div class="bottom-con">
          <span class="con">{{ self.context }}</span>
        </div>
        <!-- 递归组件 -->
        <div v-if="showAll" class="child-box">
          <xm-comment-list  v-for="(child, index) in self.childList" :modelValue="child" :parent="self" :key="index" />
        </div>
        <!-- 查看全部 -->
        <div v-if="self.childList?.length >= flagNum||self.childNums>0" class="show-all">
          <span @click="viewAll">{{ !showAll ? ` ${self.childNums} 条回复 >>` : `<< 收起` }}</span>
        </div>
      </div>
    </div> 
    
    <mdp-dialog title="回复" v-model="isShow" width="50%" append-to-body>
      <div class="w-box" v-if="isShow">
        <div class="edit">
          <el-input type="textarea" :rows="8" placeholder="请输入你的回复内容 ......" v-model="replyTxt"/>
        </div>
        <div class="bottom-btns"> 
          <el-button  type="primary" icon="chat-dot-square" @click="publishComment">发表</el-button> 
        </div>
      </div>
    </mdp-dialog> 
  </div>
</template>

<script>

import { listXmComment,addXmComment,praiseXmComment, delXmComment, batchDelXmComment,editSomeFieldsXmComment } from '@/api/xm/core/xmComment';
import  officeUser from "@/assets/imgs/office-user.png"
export default {
  name: 'XmCommentList',
  computed:{
    self:{
      set(val){
        this.$emit('update:modelValue',val)
      },
      get(){
        if(!this.modelValue){
          return {childList:[],childNums:0}
        }
        return this.modelValue
      }
    }
  },
  props: ['modelValue', 'parent','bizId','pbizId','objType'],
  data() {
    return {
      flagNum: 1, // 超过多少条折叠
      showAll: false,
      isShow: false,
      replyTxt: '',
      avatarUrl: '',
      commentsList:[],
      officeUser:officeUser,
    };
  },
  methods: { 
    toPersonCenter(self){
      this.$router.push({
        name: 'personForum',
        query: {
          userid: self.userid,
        },
      });
    }, 
    praiseComment() {
      this.self.ups += 1;
      praiseXmComment(this.self).then((res) => {
        let tips = res.tips;
        if (tips.isOk) {
          this.self.isPraise = true;
          this.$forceUpdate();
        } else {
          this.$message({
            message: tips.msg,
            type: 'error',
          });
        }
      });
    },
    // 点击被回复的昵称事件
    parentClick() {
      console.log(this.parent);
    },
    // 评论人点击事件
    commentUserNameClick() {
      console.log(this.self);
    },
    // 查看/收起回复
    viewAll() {
      if(this.showAll==true){
        this.showAll=false;
        return;
      }
      let params = {  
          pid:this.self.id 
      }; 

      listXmComment(params).then((res) => { 
        let tips = res.tips;
        if (tips.isOk) { 
          let list = res.data;
          this.commentsList = list;  
          this.commentListFormat();
          this.showAll = !this.showAll; 
        } else {
          this.$message({
            message: tips.msg,
            type: 'error',
          });
        }
      });
    },
    publishComment() {
      
      let params = {
        bizId: this.self.bizId,
        pbizId:this.self.pbizId,
        objType:this.self.objType,
        pid: this.self.id,
        toUserid: this.self.userid,
        toUsername: this.self.username,
        context: this.replyTxt,
      };
      if (params.context) {
        addXmComment(params).then((res) => {
          
          let tips = res.tips;
          if (tips.isOk) {
            this.$message({
              type: 'success',
              message: '回复成功',
            });
            if(!this.self.childList){
              this.self.childList=[]
            }
            this.self.childList.unshift(res.data); 
            
            if(!this.self.childNums){ 
              this.self.childNums=1
            }else{ 
              this.self.childNums=this.self.childNums+1
            }
            
            this.isShow = false;
            this.replyTxt = '';
          } else {
            this.$message({
              message: tips.msg,
              type: 'error',
            });
          }
        });
      } else {
        this.$message({
          type: 'error',
          message: '回复内容不能为空',
        });
      }
    },
    // 格式化评论数据
    commentListFormat() {
      if(!this.self.childList){
        this.self.childList=[]
        this.self.childNums=this.self.childNums||0
      }
      this.commentsList.forEach((item) => { 
        if(!this.self.childList.some(k=>k.id==item.id)){
          item.childList=[]
          item.childNums=item.childNums||0
          this.self.childList.unshift(item)
        }
        
      });   
    },
     
  },
  mounted() {
     self.isPraise = false;
    
  },
};
</script>

<style lang="scss" scoped>
.comment-list-box {
  .comment-list {
    .list-item {
      padding-bottom: 4px;
      margin-bottom: 14px;
      border-bottom: 1px solid #eeeeee;
      .top-msg {
        display: flex;
        justify-content: space-between;
        .info { 
          align-items: center; 
          .user-avatar {
            width: 38px;  
            border-radius: 50%; 
          }
          .user-name {
            display: flex;
            align-items: center;
            font-size: 12px;
            color: #303133;
            .act {
              display: inline-block;
              margin-left: 4px;
              font-size: 12px;
              color: #d4d4d4;
            }
          }
          .time {
            margin-left: 10px;
            font-size: 8px;
            color: #7a7a7a;
          }
        }
        .btns {
          display: flex;
          font-size: 13px;
          color: #a9a9a9;
          .like {
            display: flex;
            align-items: center;
            margin-right: 20px;
            .like-logo {
              width: 13px;
              height: 13px;
              margin-right: 4px;
              cursor: pointer;
            }
          }
          .reply {
            width: 100px;
            display: flex;
            align-items: center;
            cursor: pointer;
          }
          .reply:hover {
            color: #1f7eea;
          }
        }
      }
      .bottom-con {
        display: flex;
        flex-direction: column;
        padding: 4px 0px;
        .con {
          font-size: 10px;
          margin-left:48px;
          color: #303133;
        }
      }
      .child-box {
        padding-left: 52px;
      }
      .show-all {
        margin-bottom: 4px;
        margin-top: 2px;
        padding-left: 52px;
        span {
          font-size: 10px;
          color: #1f7eea;
          cursor: pointer;
        }
        span:hover {
          text-decoration: underline;
          color: #64a1e6;
        }
      }
    }
    .clear-bd {
      margin-bottom: 0;
      margin-top: 8px;
      border-bottom: none;
    }
  }
}

</style>


<style lang="scss">

.w-box {
    .edit {
      display: flex;
    }
    .bottom-btns {
      margin-top: 24px;
      display: flex;
      justify-content: flex-end;
      align-items: center; 
      .expression {
        width: 21px !important;
        height: 21px !important;
        margin-right: 16px;
        border-radius: 50%;
        cursor: pointer;
      }
      .expression:hover {
        opacity: 0.8;
      }
    }
  }
</style>