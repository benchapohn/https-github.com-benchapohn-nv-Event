<template>
  <div class="container">
    <h1>Create Event</h1>

    <form v-on:submit.prevent="createEvent">

      <div class="mb-3">
        <label class="form-label">Title</label>
        <input 
          type="text" 
          v-model="event.title" 
          class="form-control" 
          placeholder="Enter event title"
        >
      </div>

      <div class="mb-3">
        <label class="form-label">Description</label>
        <textarea 
          v-model="event.description" 
          class="form-control"
          placeholder="Enter event description">
        </textarea>
      </div>

      <div class="mb-3">
        <label class="form-label">Status</label>
        <input 
          type="text" 
          v-model="event.status" 
          class="form-control"
          placeholder="Enter status"
        >
      </div>

      <p>
        <button type="submit">Create Event</button>
        <button type="button" v-on:click="navigateTo('/events')">Back</button>
      </p>

    </form>
  </div>
</template>

<script>
import EventService from '../../services/EventService'

export default {
  data () {
    return {
      event: {
        title: '',
        description: '',
        status: ''
      }
    }
  },

  methods: {

    async createEvent () {
      try {
        await EventService.create(this.event)

        this.$router.push({
          name: 'events'
        })

      } catch (err) {
        console.log(err)
      }
    },

    navigateTo (route) {
      this.$router.push(route)
    }

  }
}
</script>

<style scoped>
</style>