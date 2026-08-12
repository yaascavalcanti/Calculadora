<script setup lang="ts">
import {ref} from 'vue'

const valorX = ref(0);
const valorY = ref(0);
const resultado = ref(0);

function Mult(){
    resultado.value = valorX.value * valorY.value
}

</script>

<template>
   <h2>Multiplicação</h2>
   <div>
    <input type="number" v-model="valorX" placeholder="Digite o múmero">

    <input type="number" v-model="valorY" placeholder="Digite o múmero">
    <button @click="Mult">Multiplicar</button>
   </div>

<div>
    <p>Resultado é: {{ resultado }}</p>
</div>
</template>

<style scoped>
/* Container centralizador */
.sub-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  margin-top: 20px;
}

/* Título */
h2 {
  color: #000000;
  font-size: 1.5rem;
  font-weight: bold;
  margin: 0;
}

/* Alinhamento dos dois inputs e do botão lado a lado com espaço */
.input-group {
  display: flex;
  align-items: center;
  gap: 12px;
}

/* Estilo dos campos de número */
input[type="number"] {
  width: 130px;
  padding: 10px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  text-align: center;
  outline: none;
  background-color: #ffffff;
  color: #333333;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  margin: 0 8px;
}

/* Estilo do botão de ação */
button {
  padding: 10px 18px;
  background-color: #f4acb7; /* Rosa combinado com os outros botões */
  color: #333333;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.15);
  margin: 0 8px;
}

button:hover {
  background-color: #ffcad4;
  transform: translateY(-2px);
}

/* Resultado */
.result-container p {
  color: #000000;
  font-size: 1.2rem;
  font-weight: 600;
  margin: 8px 0 0 0;
}
</style>