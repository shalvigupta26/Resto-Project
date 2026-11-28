<template>
    <Header/>
<h1>
    Update the restaurant Page
</h1>

<form  class="add">

<input type="text" name="name" placeholder="enter name"         v-model="restaurant.name">
<input type="text" name="address" placeholder="enter address"   v-model="restaurant.address">
<input type="text" name="contact" placeholder="enter contact no"  v-model="restaurant.contact">
<button type="button"   @click="updateRestaurant()"> Update Restaurant
</button>




</form>
</template>
<script>
import Header from './Header.vue';
import axios from 'axios';

export default{
    name:'Update',
    components:{
        Header
    },
    data()
    {
     return {
         restaurant: {
            name:'' ,
            address : '',
            contact : ''

               }
             }
    },methods:{
       async updateRestaurant()
        {
                                // console.log(this.restaurant)

                    let result= await axios.put("http://localhost:3000/restaurants/"+this.$route.params.id, {
                      name :this.restaurant.name,
                      address: this.restaurant.address,
                      contact: this.restaurant.contact
                    });
                    console.warn(result);
                    if(result.status == 200)
                    {
                   

                      this.$router.push({name:'Home'});

                    }

        }

    },
    async mounted()
    {

         let result= await axios.get( "http://localhost:3000/restaurants/"  + this.$route.params.id );
        console.warn(this.$route.params.id);
        console.log(result.data)
        this.restaurant=result.data;
   
    }
}
</script>