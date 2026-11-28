<template>
<router-view></router-view>
</template>

<script>
    export default{
      name:"App",
      components :{
        
      }
    }
</script>

<style>
#app{
 font-family:  Avenir, Arial, Helvetica, sans-serif;
 -webkit-font-smoothing: antialiased ;
 text-align: center;
 /* margin-top: 50px; */
 color: #2c3e50;
}
body{
  margin: 0;
  padding: 0;
}
.logo{
  width: 200px;
}
.register input , .login input, .add input{
      width: 300px;
    height: 40px;
    margin-bottom: 30px;
    padding-left: 10px;
    display: block;
    margin-left: auto;
    margin-right: auto;
    border: 1px solid orangered;

}
.register button, .login button , .add button{
  width: 320px;
  height: 40px;
  border: 1px solid orangered;
  color: #fff;
  background-color: orangered;
  cursor: pointer;
}


</style>