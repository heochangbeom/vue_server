<template>
  <div>
    <HeaderLayout />
    <router-view />
    <FooterLayout />
    <BoardForm />
    <BoardList />
  </div>
</template>

<script>
import HeaderLayout from "./layouts/HeaderLayout.vue";
import FooterLayout from "./layouts/FooterLayout.vue";
import BoardForm from "./views/BoardForm.vue";
import BoardList from "./views/BoardList.vue";

export default {
  components: {
    HeaderLayout,
    FooterLayout,
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
}
</style>
