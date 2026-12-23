<template>
  <div class="editorial-wrapper">
    <header class="editorial-header">
      <div class="hero-section-mini">
        <div class="header-container mini-nav">
          <span class="nav-title">Concepções de Língua e Texto • PPGLET899</span>
          <RouterLink to="/" class="voltar-link">&larr; Voltar para a Busca</RouterLink>
        </div>
      </div>
    </header>

    <main class="editorial-main">
      <h1 class="titulo-sobre">Sobre o glossário</h1>

      <p>
        Este glossário foi construído coletivamente na disciplina Concepções de Língua e de Texto (PPGLET899), do Programa de Pós-Graduação em Letras da Universidade Federal de Santa Maria, sob a orientação das professoras Eliana Rosa Sturza, Vanessa Ribas Fialho e Evellyne Patrícia Figueiredo de Sousa Costa. Reunimos aqui 57 verbetes que expressam diferentes modos de compreender a língua, a linguagem e o texto, das perspectivas enunciativas de Benveniste, Bakhtin e Guimarães à Análise de Discurso, à Sociolinguística Variacionista e à teoria de Coseriu, passando pelo Pensamento Complexo, pela Transdisciplinaridade e pela compreensão da língua como Sistema Adaptativo Complexo.
      </p>
      <p>
        Optamos por um formato hipertextual porque os conceitos não existem isolados. Cada verbete se liga a outros, e o grafo de conceitos torna visíveis as aproximações, os contrastes e as tensões entre as teorias. Convidamos quem nos lê a percorrer o glossário de modo não linear, construindo o próprio caminho entre os verbetes. Por se tratar de um Recurso Educacional Aberto, o material pode ser usado, compartilhado e adaptado para fins não comerciais, com a devida citação da autoria.
      </p>

      <section class="acesso-aberto">
        <h2>Acesso aberto</h2>
        <ul>
          <li>
            DOI:
            <a href="https://doi.org/10.5281/zenodo.23072221" target="_blank" rel="noopener">10.5281/zenodo.23072221</a>
          </li>
          <li>
            Conteúdo dos verbetes:
            <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br" target="_blank" rel="noopener">CC BY-NC-SA 4.0</a>
          </li>
          <li>
            Código-fonte (licença MIT):
            <a href="https://github.com/vargaskaue/glossario" target="_blank" rel="noopener">github.com/vargaskaue/glossario</a>
          </li>
        </ul>
      </section>
    </main>

    <footer class="editorial-footer">
      <div class="footer-container">
        <div class="footer-credits">
          <p>Desenvolvido por <a href="https://integra.ifsul.edu.br/p/kaue-vargas-sito" target="_blank" rel="noopener" class="integra-link">Kauê Sitó</a></p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>

<style scoped>
.editorial-wrapper {
  background-color: #faf9f6;
  min-height: 100vh;
  color: #1a1a1a;
  display: flex;
  flex-direction: column;
  overflow-x: hidden;
}

.hero-section-mini {
  background-color: #0f4c5c;
  border-bottom: 4px solid #1a748a;
  padding: 18px 24px;
}

.mini-nav {
  max-width: 800px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  flex-wrap: wrap;
  font-family: 'Inter', sans-serif;
}

.nav-title {
  color: #94c1cc;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.voltar-link {
  color: #ffffff;
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 600;
}

.voltar-link:hover {
  text-decoration: underline;
}

.editorial-main {
  max-width: 800px;
  width: 100%;
  box-sizing: border-box;
  margin: 50px auto 60px;
  padding: 0 24px;
  flex: 1;
}

.titulo-sobre {
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-size: 2.6rem;
  color: #0f4c5c;
  margin: 0 0 30px 0;
}

.editorial-main p {
  font-family: 'Lora', serif;
  font-size: 1.1rem;
  line-height: 1.8;
  color: #333;
  margin: 0 0 20px 0;
  overflow-wrap: break-word;
}

.acesso-aberto {
  margin-top: 45px;
  padding-top: 25px;
  border-top: 1px solid #ddd;
  font-family: 'Inter', sans-serif;
}

.acesso-aberto h2 {
  font-family: 'Playfair Display', serif;
  font-size: 1.4rem;
  color: #111;
  margin: 0 0 15px 0;
}

.acesso-aberto ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.acesso-aberto li {
  margin-bottom: 10px;
  font-size: 0.95rem;
  color: #444;
  overflow-wrap: anywhere;
}

.acesso-aberto a {
  color: #0f4c5c;
  font-weight: 500;
}

.editorial-footer {
  background-color: #0f4c5c;
  padding: 30px 24px;
}

.footer-container {
  max-width: 800px;
  margin: 0 auto;
  text-align: right;
}

.footer-credits {
  font-family: 'Inter', sans-serif;
  font-size: 0.9rem;
  color: #d1e8ed;
}

.footer-credits p {
  margin: 0;
}

.integra-link {
  color: #ffffff;
  font-weight: 600;
  text-decoration: none;
  border-bottom: 1px dotted rgba(255, 255, 255, 0.4);
}

@media (max-width: 640px) {
  .editorial-main {
    padding: 0 16px;
    margin-top: 30px;
  }

  .titulo-sobre {
    font-size: 2rem;
  }

  .editorial-main p {
    font-size: 1rem;
  }

  .footer-container {
    text-align: center;
  }
}
</style>
