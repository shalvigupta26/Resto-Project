
<template>
  <div class="nav">
    <div class="logo">
      <span>🍽️</span> Resto
    </div>

    <div class="nav-links">
      <router-link to="/">Home</router-link>
      <router-link to="/add">Add Restaurant</router-link>
      <a  href="/login"  @click.prevent="logout()"  class="logout">Logout</a>
    </div>
  </div>
</template>

<script>

export default {
  name: 'Header',
   methods:{
    logout()
    {
        localStorage.clear();
        // localStorage.removeItem("user-info");
        this.$router.push({name:"Login"});
        alert("logout");

    }
   }
}
</script>

<style>
* {
  box-sizing: border-box;
}

.nav {
  background: linear-gradient(135deg, #171923, #2d3748);
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 45px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.logo {
  color: white;
  font-size: 26px;
  font-weight: bold;
  letter-spacing: 1px;
}

.logo span {
  margin-right: 6px;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 12px;
}

.nav a {
  color: #e2e8f0;
  text-decoration: none;
  font-size: 16px;
  font-weight: 500;
  padding: 11px 18px;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.nav a:hover {
  background-color: #ffffff;
  color: #1a202c;
  transform: translateY(-2px);
}

.nav a.logout {
  background-color: #e53e3e;
  color: white;
  margin-left: 12px;
}

.nav a.logout:hover {
  background-color: #c53030;
  color: white;
}
</style>
