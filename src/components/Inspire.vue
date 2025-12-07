<script setup>
import { ref } from "vue";
import Card from "./Card.vue";
// Ele nos permite buscar dados de APIs externas de forma simples.
import axios from "axios";

// Criamos uma variável reativa que vai guardar a lista de imagens.
const imagens = ref([]);

async function carregarImagens() {
  const res = await axios.get("https://picsum.photos/v2/list?page=2&limit=12");
  imagens.value = res.data;
  console.log(res);
}

carregarImagens();
</script>

<template>
  <section>
    <h2>Inspire-se</h2>

    <section class="cards">
      <Card v-for="img in imagens" :imagem="img.download_url" />
    </section>
  </section>
</template>

<style scoped lang="scss">
.cards {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

h2 {
  text-align: center;
  font-size: 2vw;
}

@media (max-width: 768px) {
  .cards {
    grid-template-columns: repeat(3, 1fr);
  }
}
@media (max-width: 480px) {
  .cards {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
