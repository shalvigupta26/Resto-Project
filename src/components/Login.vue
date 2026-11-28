<template>
<img class="logo"    src="../assets/OIP (5).jpg" alt="">
<h1>Login Page</h1>
<div class="login">
<form @submit.prevent="login()">
<input type="email"   v-model="email" placeholder="Enter  email"  required > 
<input type="password"  v-model="password" placeholder="Enter  password"  required >
<button type="submit">Login</button>
<p>
    <router-link to="/signup">Sign-Up</router-link> 
</p>
</form>
</div>
</template>
<script>
import axios from 'axios';
    export default{
        name:'Login',
        data(){
            return{
                email:'' ,
                password: '',
            }
        },
        methods: {
                    async login()
                    {
                        console.log(this.email,this.password)
                        let result =  await axios.get(
                        `http://localhost:3000/users?email=${this.email}&password=${this.password}`);
                        console.log(result)
                    
                        if(result.status == 200 && result.data.length > 0)
                        {
                            localStorage.setItem("user-info" , JSON.stringify(result.data[0]));
                            this.$router.push({name: "Home"});

                            
                        }
                    },

                },
                mounted()
                    {
                    //     console.log("mount");
                        let user= localStorage.getItem("user-info");
                        if(user)
                        {
                            this.$router.push({name:'Home'});

                        }

                    }
        
    }
</script>