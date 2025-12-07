<script setup></script>
<template>
  <footer class="main-footer">
    <div class="footer-content-wrapper">
      <div class="footer-col contato">
        <h3>Contato</h3>
        <p>contato@inspiraliens.com</p>
        <p>Central de ajuda</p>
        <p>Rio de Janeiro - Brasil</p>
      </div>

      <div class="footer-col sobre">
        <h3>Sobre</h3>
        <ul>
          <li>Políticas</li>
          <li>Políticas de privacidade</li>
          <li>Blog</li>
        </ul>
      </div>

      <div class="footer-col newsletter">
        <h3>Assine nossa newsletter</h3>
        <div class="form-container">
          <input type="email" placeholder="Seu email" class="email-input" />
          <button class="subscribe-button">Inscrever-se</button>
        </div>
      </div>
    </div>

    <div class="footer-social">
      <a href="#"><i class="fab fa-facebook-f"></i></a>
      <a href="#"><i class="fab fa-linkedin-in"></i></a>
      <a href="#"><i class="fab fa-instagram"></i></a>
      <a href="#"><i class="fab fa-twitter"></i></a>
    </div>
  </footer>
</template>
<style scoped lang="scss">
.main-footer {
  background-color: white;
  padding: 40px 20px;
}

.footer-content-wrapper {
  display: grid;

  grid-template-columns: auto auto 1fr;

  gap: 80px;

  max-width: 1200px;
  margin: 0 auto;
  padding-bottom: 40px;
}

.footer-col {
  padding-right: 20px;
}

h3 {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 20px;
}

.footer-col ul {
  list-style: none;
  padding: 0;
}
.footer-col li {
  margin-bottom: 5px;
  font-size: 14px;
}

.email-input {
  background-color: #f5f5f5;
  border: none;
  padding: 12px 15px;
  margin-bottom: 10px;
  width: 100%;
  border-radius: 4px;
}

.subscribe-button {
  background-color: #e93c6e;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 12px 30px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s;
  width: 100%;
}
.subscribe-button:hover {
  background-color: #d12a5d;
}

footer {
  background: linear-gradient(to right, #f4e2d8, #ba5370);
}
</style>
