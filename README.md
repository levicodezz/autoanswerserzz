# ⚡ NetEscola H5P - Auto Answer (iframe-aware) + Eruda

Automatiza a seleção de respostas corretas em atividades **H5P** na plataforma NetEscola, clicando em **Verificar** e avançando automaticamente.  
Inclui **Eruda**, um console visual para facilitar a depuração.

**Créditos:** @levisantn

---

## 📝 Pré-requisitos

| Item | Detalhes |
|------|----------|
| Navegador | Google Chrome ou Microsoft Edge |
| Extensão | Tampermonkey |
| Conexão | Necessária para carregar Eruda e H5P |

---

## 🚀 Instalação

### 1️⃣ Instalar Tampermonkey

- Chrome: [Chrome Web Store](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)  
- Edge: [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)  

**Passos:**

- [x] Clique em **Adicionar ao Chrome/Edge**  
- [x] Confirme a instalação  
- [x] Verifique se o ícone do Tampermonkey aparece no canto superior direito  

---

### 2️⃣ Criar um novo script

1. Clique no ícone do **Tampermonkey → Dashboard**  
2. Clique em **+ Criar um novo script**  
3. Apague o conteúdo padrão e cole **todo o código do script**  

---

### 3️⃣ Salvar o script

- [x] Clique em **Arquivo → Salvar** ou pressione **Ctrl + S**  
- [x] O script estará ativo e pronto para uso  

---

## 🎯 Uso do Script

1. Abra a plataforma **NetEscola** e acesse a atividade H5P  
2. O script fará automaticamente:  
   - Detecta o iframe do H5P  
   - Seleciona a alternativa correta  
   - Clica em **Verificar**  
   - Avança para a próxima questão automaticamente  

3. Para visualizar logs:  
   - **Eruda**: Console visual integrado à página  
   - **Console do navegador**: Pressione **F12 → Console**

> O script roda a cada 4 segundos para garantir execução completa.

---

## ⚠️ Observações

- Funciona **apenas em iframes acessíveis** (mesmo domínio ou CORS permitido)  
- Continua tentando caso H5P seja carregado dinamicamente  
- Eruda permite monitorar qual alternativa foi clicada e identificar erros  

---

## 🙌 Créditos

- Desenvolvedor: **@levisantn**  
- Console visual: **Eruda** [https://eruda.liriliri.io](https://eruda.liriliri.io)  

---

## 💡 Dicas Extras

- Para múltiplas escolhas, o script escolhe apenas a **primeira correta** (pode ser adaptado se necessário)  
- Caso queira desativar Eruda, basta comentar ou remover a seção de injeção do script
