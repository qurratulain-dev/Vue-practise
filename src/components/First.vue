<template>
  <div>
    {{ getAdd(5, 9) }}
    <br/>
   <h1>{{ nameDisplay().name}}</h1>
   <h1>{{ emailDisplay().emailFirst }}</h1> 
  </div>
</template>

<script>
export default {
  name: "First",
  methods: {
    getAdd(a, b) {
      return a + b
      email: this.nameDisplay().email
    },
    emailDisplay(){
        return {
            emailFirst: this.nameDisplay().email
        } 
    },
    nameDisplay(){
        return {
            name: "First",
            email: "first@gmail.com"
        }
    }
  }
}
</script>

<style scoped>
</style>
