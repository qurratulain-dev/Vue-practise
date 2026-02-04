<template>
    <div>
        <h1>COUNTER : {{ count }}</h1>
        <div class="d-flex gap-3">
            <button class="btn btn-primary" @click="increment">increment</button>
            <button class="btn btn-primary" @click="count--"
            :disabled="count==0";
            >decrement</button>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';
const count = ref(0);
const increment =()=>{
count.value++;
}
// const decrement =()=>{
//     if (count.value >0) {
//         count.value--;
//     }else{
//         alert("not possible");
//     }

// }
</script>

<style lang="scss" scoped></style>