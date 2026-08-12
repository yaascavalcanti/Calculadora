<script setup lang="ts">
import { ref } from 'vue';
import Soma from './components/soma.vue'
import Sub from './components/sub.vue'
import Mult from './components/mult.vue'
import Div from './components/div.vue'

//ref é uma fução de colocar string no texto
let showSoma = ref(false); 
let showSub = ref(false);
let showMult = ref(false);
let showDiv = ref(false);

//Quando clicar em SOMA, todas as outras operações serão escondidas
//e somente a SOMA irá aparecer
function soma(){
  showSoma.value = true;
  showSub.value = false;
  showDiv.value = false;
  showMult.value = false;
}

function sub(){
  showSoma.value = false;
  showSub.value = true;
  showDiv.value = false;
 showMult.value = false;
}

function mult(){
  showSoma.value = false;
  showSub.value = false;
  showDiv.value = false;
  showMult.value = true;
}

function div(){
  showSoma.value = false;
  showSub.value = false;
  showDiv.value = true;
  showMult.value = false;
}

</script>

<template>

 <main class="page-container">
    <h1>Calculadora</h1>
    <p>Execute as quatro operações básicas</p>

    <div class="btnCalculo">
      <h2>Escolha a operação:</h2>
      <button @click="soma">+</button>
      <button @click="sub">-</button>
      <button @click="mult">*</button>
      <button @click="div">/</button>
    </div>

    <Soma v-if="showSoma"/>
    <Sub  v-if="showSub"/>
    <Mult v-if="showMult"/>
    <Div  v-if="showDiv"/>
  </main>
</template>

<style scoped>
.page-container {
  background-color: #7a9c72; 
  min-height: 100vh;
  display: flex;
  flex-direction: column;  
  align-items: center;       
  padding-top: 60px;         
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  box-sizing: border-box;
}

h1 {
  margin: 0 0 10px 0;
  font-size: 2.8rem;
  color: #ffcad4;            
  text-align: center;
}

.subtitle {
  margin: 0 0 40px 0;
  color: #ffffff;
  font-size: 1.1rem;
  text-align: center;
}

.operations-container {
  display: flex;
  flex-direction: column;   
  align-items: center;
  gap: 15px;                 
}

.operations-container h2 {
  margin: 0;
  font-size: 1.3rem;
  color: #ffcad4;           
}

.button-group {
  display: flex;
  flex-direction: row;      
  gap: 20px;                 
}

.btnCalculo{
gap: 20px;
}

button {
  background-color: #f4acb7; 
  color: #4a5d45;          
  border: none;
  border-radius: 12px;
  width: 55px;
  height: 55px;
  font-size: 1.6rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
  margin: 0 8px;
}

button:hover {
  background-color: #ffcad4;
  transform: translateY(-3px);
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.2);
}

button:active {
  transform: translateY(0);
}

button.active {
  background-color: #ffcad4;
  outline: 3px solid #ffffff;
}

.result-area {
  margin-top: 30px;
  color: #ffffff;
  text-align: center;
}
</style>
