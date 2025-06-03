# 🧠 1. Decisões Tecnológicas

Abaixo, estão descritas as decisões decorridas pela equipe para o desenvolvimento do projeto.

## 💾 1.1. **Decisão de SGBD: MongoDB**

![image](https://github.com/user-attachments/assets/aa0f9e1f-7305-4bd7-b952-eae5c83c6311)

### 📌 1.1.1. Descrição

Escolha do sistema de gerenciamento de banco de dados (SGBD) para armazenar:

- 👥 Informações de usuários  
- 🔍 Filtros personalizados  
- 📑 Licitações monitoradas  
- 📩 Notificações enviadas  

### 💡 1.1.2. Alternativas Consideradas

- 🔸 **Firebase Firestore**: Banco NoSQL gerenciado, ideal para aplicações com frontend em tempo real.

### ✅ 1.1.3. Justificativa

- 🧩 Estrutura flexível baseada em documentos, ideal para dados recebidos em formato JSON.
- 🚀 Alta escalabilidade horizontal e desempenho em leitura.
- 🔄 Suporte a desenvolvimento ágil, sem migrações rígidas.

### ⚠️ 1.1.4. Implicações

- 🔒 Necessidade de controle manual de integridade e estrutura.
- 🔄 Consultas com junções exigem atenção extra na modelagem inicial.

### 🧑‍💼 1.1.5. Responsável e Data

📅 *7 de maio de 2025* — *Guilherme Chagas Mundt*

---

## 🧩 1.2. **Decisão de Biblioteca para Frontend: React**

![image](https://github.com/user-attachments/assets/d4db0045-2d4f-4890-85e4-c24e05f145cd)

### 📌 1.2.1. Descrição

Definição do framework responsável pela **interface de usuário (UI)**.

### 💡 1.2.2. Alternativas Consideradas

- 🌱 **Vue.js** — Framework progressivo, simples e eficiente.  
- 🧵 **Svelte** — Compila para JavaScript puro, leve e moderno.

### ✅ 1.2.3. Justificativa

- 🌐 Comunidade ativa e rica documentação.
- 🧱 Estrutura baseada em componentes reutilizáveis.
- 🔗 Fácil integração com:  
  - React Router (roteamento)  
  - Redux / Context API (estado)  
  - Tailwind / Material UI / Chakra UI (UI)  
- 📱 Ideal para aplicações responsivas e interativas.

### ⚠️ 1.2.4. Implicações

- 📘 Curva de aprendizado maior para iniciantes (hooks, estado, etc).

### 🧑‍💼 1.2.5. Responsável e Data

📅 *9 de maio de 2025* — *Todos*

---

## 🖥️ 1.3. **Decisão de Linguagem para Backend: TypeScript**

![image](https://github.com/user-attachments/assets/74c6877a-abab-463f-802f-8fa37bbd1951)

### 📌 1.3.1. Descrição

Linguagem utilizada no backend, com foco em segurança e produtividade.

### 💡 1.3.2. Alternativas Consideradas

- ⚙️ **JavaScript** — Ampla adoção, dinâmica e interpretada.  
- 🐍 **Python** — Forte em dados, mas com menor integração ao frontend.

### ✅ 1.3.3. Justificativa

- 🛡️ Tipagem estática para prevenção de erros.
- 🧠 Melhor leitura e manutenção de código.
- 🤝 Integração com React e Node.js.
- 🌍 Geração de código JS padrão — compatível com navegadores.
- 📈 Adoção crescente na indústria.

### ⚠️ 1.3.4. Implicações

- 🧩 Exige aprendizado adicional para quem vem de JS puro.
- 🧰 Configuração inicial mais elaborada (`tsconfig`, `typings`, etc).

### 🧑‍💼 1.3.5. Responsável e Data

📅 *9 de maio de 2025* — *Todos*

---

## 🎨 1.4. **Decisão de Padrão de Projeto para Frontend: Bold**

![image](https://github.com/user-attachments/assets/ed9d8132-385f-4544-9c83-452b526d09f0)

### 📌 1.4.1. Descrição

Sistema de design brasileiro voltado à construção de interfaces públicas digitais.

### 💡 1.4.2. Alternativas Consideradas

- 🎨 **Material Design** — Desenvolvido pelo Google, com foco em estética e interações.
- 🏛️ **Animalia Design** — Usado em aplicações governamentais, prioriza acessibilidade.

### ✅ 1.4.3. Justificativa

- 🇧🇷 Alinhamento com diretrizes governamentais brasileiras.
- 🛂 Ideal para sistemas voltados ao setor público (como licitações).
- 🔧 Integração com frameworks modernos como React.
- ♿️ Compatível com WCAG 2.1 (acessibilidade) e mobile.

### ⚠️ 1.4.4. Implicações

- 📘 Demanda aprendizado sobre componentes e diretrizes do Bold.
- 🧱 Possível necessidade de implementação própria para alguns componentes.

### 🧑‍💼 1.4.5. Responsável e Data

📅 *9 de maio de 2025* — *Todos*
