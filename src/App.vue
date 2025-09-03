<template>
  <div class="container py-4">
    <div class="alert alert-info mb-4" role="alert">
      <strong>Modelo 4 - Termo de Responsabilidade da AIMA / Carta Convite de Portugal</strong><br>
      Este projeto é um gerador do Modelo 4 do termo de responsabilidade da Agência para a Integração, Migrações e Asilo
      (AIMA), também conhecido como Carta Convite de Portugal.
    </div>
    <div class="card shadow-sm border-0 mb-4">
      <div class="card-body">
        <h1 class="h3 mb-3">Carta Convite</h1>
        <p class="lead text-muted">Preencha os campos abaixo para gerar sua carta convite.</p>
        <form @submit.prevent="handleForm()">
          <FormQuestion :id="questions[currentIndex].id" :label="questions[currentIndex].label"
            v-model="answers[currentIndex]" :placeholder="questions[currentIndex].placeholder" />
          <div class="form-text mb-2">{{ questions[currentIndex].hint }}</div>
          <div class="d-flex justify-content-between">
            <button v-if="currentIndex > 0" type="button" class="btn btn-outline-secondary"
              @click="prevQuestion">Anterior</button>
            <button class="btn btn-primary ms-auto" type="submit" :disabled="!answers[currentIndex].trim()">
              {{ currentIndex === questions.length - 1 ? 'Finalizar' : 'Próxima' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>


import { ref } from 'vue';
import FormQuestion from './components/FormQuestion.vue';
import questionsData from './questions.json';

const questions = questionsData;
const answers = ref(Array(questions.length).fill(''));
const currentIndex = ref(0);


function nextQuestion() {
  if (currentIndex.value < questions.length - 1) {
    currentIndex.value++;
  }
}

function handleForm() {
  if (currentIndex.value === questions.length - 1) {
    handleSubmit();
  } else {
    nextQuestion();
  }
}

function prevQuestion() {
  if (currentIndex.value > 0) {
    currentIndex.value--;
  }
}

function handleInput(val) {
  answers.value[currentIndex.value] = val;
}

function handleSubmit() {
  // Aqui você pode processar as respostas
  alert('Formulário finalizado!');
}
</script>

<style scoped></style>
