<template>
    <div>
        <p>
            {{ quiz.title }}
        </p>
    </div>
</template>

<script setup>
    import { onMounted, ref } from 'vue';

    const quiz = ref(null)

    onMounted(()=>{
        fetch('quiz1.json')
        .then(r=>{
            if (r.ok){
                return r.json()
            }throw new Error(console.log("error while reading json"))
            
        }).then(data=>{
            quiz.value= data
        })
    })
</script>

<style>

</style>