<template>
  <button @click="confirmInput">Confirm</button>
  <button @click="savedChanges">Save Changes</button>
  <ul>
    <user-item v-for="user in users" :key="user.id" :name="user.fullName" :role="user.role"></user-item>
  </ul>
</template>

<script>
import UserItem from '../components/users/UserItem.vue';

export default {
  components: {
    UserItem,
  },
  data() {
     return {
      changesSaved: false
     }
  },
  inject: ['users'],
  methods: {
    confirmInput() {
      //do something

      this.$router.push('/teams');
    },
    savedChanges() {
      this.changesSaved = true;
    }
  },
  beforeRouteEnter(to, from, next) {
    console.log("Users list cmp before routeentered", to, from)
    next();
  },
  beforeRouteLeave(to, from, next) {
    console.log("UserList cmp before route leave");
    console.log(to, from);

    if(this.changesSaved) {
      next();
    } else {
      const userAggrement =  confirm('Are you sure? You got unsaved changes!')
      next(userAggrement);
    }
  },
  unmounted() {
    console.log('unmonted')
  }
};
</script>

<style scoped>
ul {
  list-style: none;
  margin: 2rem auto;
  max-width: 20rem;
  padding: 0;
}
</style>