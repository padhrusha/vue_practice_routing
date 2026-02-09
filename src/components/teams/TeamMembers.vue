<template>
  <section>
    <h2>{{ teamName }}</h2>
    <ul>
      <user-item
        v-for="member in members"
        :key="member.id"
        :name="member.fullName"
        :role="member.role"
      ></user-item>
    </ul>
    <router-link to="/teams/t2">Go to Team2</router-link>
  </section>
</template>

<script>
import UserItem from '../users/UserItem.vue';

export default {
  inject: ['teams', 'users'],
  components: {
    UserItem
  },
  props: ['teamId'],
  data() {
    return {
      // teamName: 'Test',
      // members: [
      //   { id: 'u1', fullName: 'Max Schwarz', role: 'Engineer' },
      //   { id: 'u2', fullName: 'Max Schwarz', role: 'Engineer' },
      // ],
      teamName: '',
      members: []
    };
  },
  methods: {
    loadTeamMembers(teamId) {
    const selectedTeam = this.teams.find(team => team.id === teamId);
    const members = selectedTeam.members;

    console.log(members, selectedTeam)
    const selectedMemders = [];
    for (const member of members) {
      const selectedUser = this.users.find(user => user.id === member)
      selectedMemders.push(selectedUser);
    }

    this.members = selectedMemders;
    this.teamName = selectedTeam.name;
    }
  },
  created() {
    //this.$route.path // teams/ti
    this.loadTeamMembers(this.teamId);

    console.log(this.$route.query)

  },
  beforeRouteUpdate(to, from, next){
    console.log('TeamMembers cmp beforerouteUpdate')
    //this.loadTeamMembers(to.params.teamId);
    next();
  },
  watch: {
    teamId(newValue) {
      //console.log(newValue);
      this.loadTeamMembers(newValue);
    }
  }
};
</script>

<style scoped>
section {
  margin: 2rem auto;
  max-width: 40rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.26);
  padding: 1rem;
  border-radius: 12px;
}

h2 {
  margin: 0.5rem 0;
}

ul {
  list-style: none;
  margin: 0;
  padding: 0;
}
</style>
