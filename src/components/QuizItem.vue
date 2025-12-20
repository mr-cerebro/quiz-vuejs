<template>
  <div id="quiz">
    <div id="acertos">
      <strong>Acertos: </strong>
      <span>{{ totalCorretas }} de {{ perguntas.length }}</span>
    </div>

    <div v-for="(item, index) in perguntas" :key="index" class="quiz-item">
      <h3>{{ item.pergunta }}</h3>
      <dl>
        <dt v-for="(resposta, rIndex) in item.respostas" :key="rIndex">
          <input 
            type="radio" 
            :name="'pergunta-' + index" 
            :value="rIndex"
            @change="verificarResposta(index, rIndex)"
          />
          <span>{{ resposta }}</span>
        </dt>
      </dl>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // Usamos um Objeto ou Map para guardar as respostas dadas
      respostasDadas: {},
      perguntas: [
        {
          pergunta: "Qual é a finalidade do comando 'console.log()' em JavaScript?",
          respostas: ["Exibir uma mensagem de erro", "Imprimir dados no console", "Criar uma variável"],
          correta: 1,
        },
        {
          pergunta: "Qual é função do operador '===' em comparações em JavaScript?",
          respostas: ["Comparação de valores sem considerar o tipo", "Atribuição de valores", "Comparação estrita de valores e tipos"],
          correta: 2,
        },
        {
          pergunta: "Como se declara uma variável em JavaScript?",
          respostas: ["let myVar;", "const myVar = 10;", "ambas as opções acima estão corretas"],
          correta: 2,
        },
        // ... adicione as outras perguntas aqui seguindo o mesmo padrão
      ],
    };
  },
  computed: {
    // Propriedade computada que calcula o total de acertos automaticamente
    totalCorretas() {
      let acertos = 0;
      for (let index in this.respostasDadas) {
        if (this.respostasDadas[index] === this.perguntas[index].correta) {
          acertos++;
        }
      }
      return acertos;
    }
  },
  methods: {
    verificarResposta(perguntaIndex, respostaSelecionada) {
      // Guarda qual índice de resposta o usuário escolheu para aquela pergunta
      this.respostasDadas[perguntaIndex] = respostaSelecionada;
    }
  }
};
</script>

<style scoped>
/* Seu CSS original funciona bem aqui, apenas adicionei alguns ajustes */
#acertos {
  background-color: #a3e635;
  padding: 16px;
  position: sticky;
  top: 0;
  border-radius: 4px;
  margin-bottom: 20px;
  color: #1e2938;
}

.quiz-item {
  margin-top: 24px;
  border: 1px solid #475569;
  border-radius: 6px;
  overflow: hidden;
  background-color: #0f172a;
}

.quiz-item h3 {
  padding: 16px 20px;
  color: #e2e8f0;
  display: flex;
  align-items: center;
  gap: 12px;
  background-color: #1e2938;
  margin: 0;
}

.quiz-item dl {
  padding: 20px 24px;
  display: grid;
  gap: 8px;
}

.quiz-item dl dt {
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
  color: #e2e8f0;
}

input[type="radio"] {
  appearance: none;
  border: 1px solid #94a3b8;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  cursor: pointer;
}

input[type="radio"]:checked {
  border: 4px solid #a3e635;
  background-color: #1e2938;
}
</style>