
<template>
  <div class="dashboard">
    <Header />

    <div class="welcome-section">
      <div>
        <p class="welcome-tag">RESTAURANT MANAGEMENT</p>
        <h1>Hello, {{ name }}! 👋</h1>
        <p class="welcome-text">
          Welcome back! Manage your restaurants from here.
        </p>
      </div>
      <div class="welcome-icon">🍽️</div>
    </div>

    <div class="stats-card">
      <div class="stats-icon">🍴</div>
      <div>
        <p>Total Restaurants</p>
        <h2>{{ restaurant.length }}</h2>
      </div>
    </div>

    <div class="restaurant-container">

      <div class="table-heading">
        <div>
          <h2>Restaurant List</h2>
          <p>All registered restaurants are listed below.</p>
        </div>
        <span class="total-badge">
          {{ restaurant.length }} Restaurants
        </span>
      </div>

      <div class="table-wrapper">
        <table class="restaurant-table">
          <thead>
            <tr>
              <th>ID</th>
              <th>Restaurant Name</th>
              <th>Address</th>
              <th>Contact</th>
              <th>Actions </th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="item in restaurant" :key="item.id">
              <td>
                <span class="id-badge">#{{ item.id }}</span>
              </td>
              <td class="restaurant-name">
                {{ item.name }}
              </td>
              <td>{{ item.address }}</td>
              <td class="contact">{{ item.contact }}</td>
              <td> <router-link :to ="'/update/'+ item.id">  Update  </router-link> 
              <button @click="deleteResto(item.id)"> DELETE</button></td>
            </tr>

            <tr v-if="restaurant.length === 0">
              <td colspan="4" class="empty-message">
                No restaurants found.
              </td>
            </tr>
          </tbody>
        </table>
      </div>

    </div>
  </div>
</template>

<script>
import axios from 'axios';
import Header from './Header.vue';

export default {
  name: "Home",

  components: {
    Header
  },

  data() {
    return {
      name: '',
      restaurant: []
    };
  },
  methods:{
      async  deleteResto(id)
    {
      console.log(id)
            let result= await axios.delete("http://localhost:3000/restaurants/"+id);
            if(result.status==200)
            {
                      alert("Restaurant Deleted Successfully");

                  this.loadsData();
            }
    },
    async loadsData()
    {
      try {
      let result = await axios.get(
        "http://localhost:3000/restaurants"
      );

      this.restaurant = result.data;

    } catch (error) {
      console.error("Error fetching restaurants:", error);
    }
    }
  },

  async mounted() {
    let user = localStorage.getItem("user-info");

    if (user) {
      this.name = JSON.parse(user).name;
    } else {
      this.$router.push({ name: 'SignUp' });
      return;
    }
       this.loadsData();
    
  }
};
</script>

<style>
* {
  box-sizing: border-box;
}

.dashboard {
  min-height: 100vh;
  background: #f4f6fa;
  padding-bottom: 40px;
  font-family: Arial, sans-serif;
}

/* Welcome Section */
.welcome-section {
  margin: 35px auto;
  width: 88%;
  padding: 35px 40px;
  background: linear-gradient(120deg, #172554, #334155);
  border-radius: 16px;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 8px 25px rgba(23, 37, 84, 0.15);
}

.welcome-tag {
  color: #fdba74;
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 2px;
}

.welcome-section h1 {
  font-size: 30px;
  margin: 12px 0;
}

.welcome-text {
  color: #cbd5e1;
  font-size: 15px;
}

.welcome-icon {
  font-size: 65px;
}

/* Stats Card */
.stats-card {
  width: 88%;
  margin: 0 auto 30px;
  padding: 22px 28px;
  background: white;
  border-radius: 14px;
  display: flex;
  align-items: center;
  gap: 20px;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
  border-left: 5px solid #f97316;
}

.stats-icon {
  width: 55px;
  height: 55px;
  border-radius: 12px;
  background: #fff7ed;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 27px;
}

.stats-card p {
  margin: 0 0 8px;
  color: #64748b;
  font-size: 14px;
}

.stats-card h2 {
  margin: 0;
  color: #172554;
  font-size: 27px;
}

/* Restaurant Container */
.restaurant-container {
  width: 88%;
  margin: auto;
  padding: 30px;
  background: white;
  border-radius: 16px;
  box-shadow: 0 5px 25px rgba(0, 0, 0, 0.05);
}

/* Table Heading */
.table-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
}

.table-heading h2 {
  color: #1e293b;
  font-size: 24px;
  margin: 0 0 8px;
}

.table-heading p {
  color: #94a3b8;
  font-size: 14px;
  margin: 0;
}

.total-badge {
  background: #fff7ed;
  color: #ea580c;
  padding: 10px 16px;
  border-radius: 8px;
  font-size: 13px;
  font-weight: bold;
}

/* Table */
.table-wrapper {
  overflow-x: auto;
}

.restaurant-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}

.restaurant-table thead {
  background: #1e293b;
  color: white;
}

.restaurant-table th {
  padding: 18px 20px;
  font-size: 14px;
  font-weight: 600;
}

.restaurant-table td {
  padding: 18px 20px;
  color: #64748b;
  font-size: 14px;
  border-bottom: 1px solid #edf0f4;
}

.restaurant-table tbody tr:nth-child(even) {
  background: #f8fafc;
}

.restaurant-table tbody tr {
  transition: 0.3s ease;
}

.restaurant-table tbody tr:hover {
  background: #fff7ed;
}

.id-badge {
  background: #eff6ff;
  color: #2563eb;
  padding: 6px 10px;
  border-radius: 6px;
  font-weight: bold;
  font-size: 12px;
}

.restaurant-name {
  color: #ea580c !important;
  font-weight: bold;
}

.contact {
  font-weight: 600;
  color: #334155 !important;
}

.empty-message {
  text-align: center;
  padding: 35px !important;
}

/* Responsive */
@media (max-width: 650px) {
  .welcome-section,
  .stats-card,
  .restaurant-container {
    width: 94%;
  }

  .welcome-section {
    padding: 25px 20px;
  }

  .welcome-section h1 {
    font-size: 23px;
  }

  .welcome-icon {
    font-size: 40px;
  }

  .restaurant-container {
    padding: 18px;
  }

  .table-heading {
    gap: 12px;
    flex-wrap: wrap;
  }

  .restaurant-table {
    min-width: 600px;
  }
}
</style>
