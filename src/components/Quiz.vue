<script>
import QuizItem from "./QuizItem.vue";

export default {
  name: "Quiz",
  components: {
    QuizItem,
  },
};
</script>

<template>
  <div id="quiz"></div>
</template>

<style>
#quiz {
  counter-reset: quiz-item;
}
</style>
