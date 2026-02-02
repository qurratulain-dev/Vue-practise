<template>
  <div>
    <h1>HelloWorld </h1>
    <First />
  </div>
</template>

<script>
 import First from "./First.vue"
  export default {
    name: "HelloWorld",
    components: {
      First
    }
  }
</script>

<style  scoped>
 h1 {
    color: orange;
 }
</style>