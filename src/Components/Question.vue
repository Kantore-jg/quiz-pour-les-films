<template>
    <div class="question">
        <h3>{{ question.question }}</h3>
        <ul>
            <li v-for="(choice,index) in randomChoices" :key="choice">
                <Answer :id="`answer${index}`" :disabled="hasAnswer" :value="choice" v-model="answer" :correctAnswer="question.correct_answer"/>
                <!-- <label :for="`answer${index}`">
                    <input :disabled="hasAnswer" type="radio" name="answer" v-model="answer" :value="choice"
                    :correctAnswer="question.correct_answer">
                    {{ choice }}
                </label> -->

            </li>
        </ul>
        <!-- {{ answer }} -->
        <!-- <button :disabled="!hasAnswer" @click="emits('answer',answer)">Question Suivante</button> -->
    </div>

</template>

<script setup>
    import Answer from './Answer.vue';
    import { shuffleArray } from '@/functions/Array';
import { computed, onMounted, onUnmounted, ref, watch } from 'vue';
    const props = defineProps({
        question : Object
    })
const emits = defineEmits(['answer'])
const answer = ref(null)
const hasAnswer = computed(()=> answer.value !==null)

// watch(()=>props.question,()=>{
//     answer.value = null
// })
const randomChoices = computed(()=>shuffleArray(props.question.choices))
let timer
onMounted(()=>{
    timer = setTimeout(()=>{
        emits('answer',answer.value)
    },3000)
})
onUnmounted(()=>{
        clearTimeout(timer)
    
})
</script>


<style>
.question{
    padding-top: 2rem;
}
.question button{
    margin-left: auto;
    display: block;
}
</style>