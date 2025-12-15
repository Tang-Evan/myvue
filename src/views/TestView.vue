<template>
    <div class="test">
        <h2>歡迎來到{{name}}學習</h2>
        <a href="http://www.atguigu.com" @click.prevent="showInfo">點我提示信息</a>
        <div class="demo1" @click="showInfo">
            <button @click.stop="showInfo">點我提示信息</button>
        </div>
        <button @click.once="showInfo">點我提示信息</button>
        <div class="box1" @click.capture="showMsg(1)">
            div1
            <div class="box2" @click="showMsg(2)">
                div2
            </div>
        </div>
        <input type="text" placeholder="按下回車提示輸入" @keyup.enter="showInfo1">
    </div>

</template>

<script>
    export default{
        data(){
          return {
              name: '尚硅谷'
          }
        },
        methods:{
            showInfo(e){
                // e.preventDefault() //阻止跳轉頁面
                alert('同學你好！')
            },
            showMsg(msg){
                console.log(msg)
            },
            showInfo1(e){
                console.log(e.target.value)
            }
        }
    }

</script>

<style scoped>
    *{
        margin-top: 20px;
    }
    .demo1{
        height:50px;
        background-color: aqua;
    }
    .box1{
        padding:5px;
        background-color: aqua;
    }
    .box2{
        padding:5px;
        background-color: orange;
    }
</style>