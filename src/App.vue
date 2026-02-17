<script setup>
import { reactive, computed } from 'vue';

const estado = reactive({
  numero1: 0,
  numero2: 0,
  operador: '+'
});

// Correção: de 'reactive' para 'computed'
const resultado = computed(() => {
  const { numero1, numero2, operador } = estado;

  switch (operador) {
    case '+': return numero1 + numero2;
    case '-': return numero1 - numero2;
    case '*': return numero1 * numero2;
    case '/': return numero2 !== 0 ? numero1 / numero2 : 'Erro (div/0)';
    default: return 0;
  }
});
</script>

<template>
  <div class="container mt-5 text-center">
    <h1 class="mb-4">Calculadora Aritmética</h1>

    <div class="card p-4 shadow-sm" style="max-width: 500px; margin: auto;">
      <h3 class="text-center mb-4 text-muted">Operação</h3>

      <div class="row g-2 align-items-center">
        <div class="col">
          <input type="number" class="form-control" v-model.number="estado.numero1" placeholder="0">
        </div>

        <div class="col-auto">
          <select class="form-select" v-model="estado.operador">
            <option value="+">+</option>
            <option value="-">-</option>
            <option value="*">×</option>
            <option value="/">÷</option>
          </select>
        </div>

        <div class="col">
          <input type="number" class="form-control" v-model.number="estado.numero2" placeholder="0">
        </div>
      </div>

      <div class="mt-4 p-3 bg-light border rounded">
        <span class="text-muted d-block">Resultado:</span>
        <h2 class="mb-0 text-primary">{{ resultado }}</h2>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Estilos opcionais aqui */
</style>