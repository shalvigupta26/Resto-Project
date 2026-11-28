<template>
<img class="logo"    src="../assets/OIP (5).jpg" alt="">
<h1>Sign Up</h1>
<div class="register">
<form @submit.prevent="signUp()">
<input type="text"  v-model="name"   placeholder="Enter name"    required> 
<input type="email"   v-model="email" placeholder="Enter  email"  required> 
<input type="password"  v-model="password" placeholder="Enter  password"  required>
<button type="submit">Sign Up</button>

</form>
<p>
  <router-link to="/login">Login</router-link>
</p>
</div>

</template>

<script>
import axios from 'axios'

      export default{
        name:'SignUp',
        data() {
          return{
            name:'',
            email: '',
            password:  '',
          }
        },
        methods :{
                   async  signUp()
                  {
                    // alert(this.name,this.email,this.password);
                    let result= await axios.post("http://localhost:3000/users" , {
                      name :this.name,
                      email: this.email,
                      password: this.password
                    });
                    console.warn(result);
                    if(result.status == 201)
                    {
                      alert("signUp done");
                      localStorage.setItem("user-info",JSON.stringify(result.data));

                      this.$router.push({name:'Home'});

                    }

                  },
                 },
          mounted(){
            console.log("mount");
            let user= localStorage.getItem("user-info");
            if(user)
           {
              this.$router.push({name:'Home'});

           }

          }
        
      }
</script>
<style>


</style>