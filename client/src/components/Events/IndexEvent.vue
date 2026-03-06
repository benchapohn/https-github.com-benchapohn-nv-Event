<template>
  <div>
    <h2>Get all Event</h2>

    <p>
      <button v-on:click="logout">Logout</button>
    </p>

    <h4>จำนวน Event {{ events.length }}</h4>

    <p>
      <button v-on:click="navigateTo('/events/create')">
        สร้าง Event
      </button>
    </p>

    <div v-for="event in events" :key="event.id">
      <p><b>id:</b> {{ event.id }}</p>
      <p><b>title:</b> {{ event.title }}</p>
      <p><b>description:</b> {{ event.description }}</p>
      <p><b>status:</b> {{ event.status }}</p>

      <p>
        <button v-on:click="navigateTo('/events/' + event.id)">
          ดู Event
        </button>

        <button v-on:click="navigateTo('/events/edit/' + event.id)">
          แก้ไข Event
        </button>

        <button v-on:click="deleteEvent(event.id)">
          ลบข้อมูล
        </button>
      </p>

      <hr>
    </div>
  </div>
</template>

<script>
import EventService from '../../services/EventService'

export default {
  data () {
    return {
      events: []
    }
  },

  async created () {
    this.refreshData()
  },

  methods: {

    logout () {
      this.$store.dispatch('setToken', null)
      this.$router.push({
        name: 'login'
      })
    },

    navigateTo (route) {
      this.$router.push(route)
    },

    async deleteEvent (eventId) {
      let result = confirm("Want to delete?")
      if (result) {
        try {
          await EventService.delete(eventId)
          this.refreshData()
        } catch (err) {
          console.log(err)
        }
      }
    },

    async refreshData () {
      try {
        this.events = (await EventService.index()).data
      } catch (err) {
        console.log(err)
      }
    }

  }
}
</script>

<style scoped>
button {
  margin-right: 5px;
}
</style>