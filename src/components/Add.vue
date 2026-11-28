<template>
    <Header/>
<h1>Add Restaurant Page</h1>
<form  class="add">

<input type="text" name="name" placeholder="enter name"         v-model="restaurant.name">
<input type="text" name="address" placeholder="enter address"   v-model="restaurant.address">
<input type="text" name="contact" placeholder="enter contact no"  v-model="restaurant.contact">
<button type="button"       @click="addRestaurant()">Add New Restaurant</button>




</form>
</template>

<script>
import axios from 'axios';
import Header from './Header.vue';
    export default{
        name: "Add",
        components:{
            Header,
        },
        data()
        {
            return{
                restaurant:{
                    name:'',
                    address: '',
                    contact: '',
                }
            }
        },
        methods:{
            async addRestaurant()
                       {

                            let result = await axios.post(
                                "http://localhost:3000/restaurants",
                                 {
                                    name: this.restaurant.name,
                                    address: this.restaurant.address,
                                    contact: this.restaurant.contact
                                    }
                                     );

                          if (result.status == 201) {
                            alert("Restaurant Added Successfully");

                            this.$router.push({ name: 'Home' });
                              }
                                            console.log(this.restaurant)
                        }
                    }
    }
</script>