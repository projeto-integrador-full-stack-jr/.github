# **MentorIA – Plataforma de Mentoria Profissional Inteligente**

O **MentorIA** é uma plataforma web full-stack desenvolvida como o projeto integrador final do curso **Desenvolvedor Fullstack Jr (+PraTI / Codifica Edu)**.
Seu objetivo é oferecer **orientação profissional personalizada**, baseada em Inteligência Artificial e estruturada de forma clara, acessível e aplicável ao dia a dia de profissionais em qualquer etapa da carreira.

---

## 🚀 **Visão Geral do Projeto**

Profissionais em início ou transição de carreira frequentemente enfrentam excesso de informações, conselhos superficiais e dificuldade em organizar prioridades.
O **MentorIA** nasce para resolver esse problema oferecendo:

✔ Planos de carreira **estruturados**,
✔ Orientações **personalizadas por IA**,
✔ Organização de metas e notas,
✔ Histórico de mentorias,
✔ E um painel administrativo completo para gestão da plataforma.

O foco é transformar um problema real em uma solução digital **robusta, escalável e com impacto social**.

---

## ✨ **Principais Funcionalidades**

### 👤 **Autenticação e Segurança**

* Cadastro e login com **JWT**
* Login social com **Google OAuth2**

### 🧭 **Perfil Profissional**

* Onboarding guiado para criação do perfil (cargo, experiência, objetivos)
* CRUD completo do perfil

### 🤖 **Geração Inteligente de Mentorias**

* Geração de **planos de carreira detalhados** via **Spring AI (OpenAI)**
* Histórico de mentorias e resumos

### 🗂 **Ferramentas de Organização**

* CRUD de **Metas**
* CRUD de **Notas**

### 🛠️ **Painel Administrativo (ADMIN)**

* Gestão completa de **Usuários, Perfis, Metas, Notas e Resumos**

---

## 🛠️ **Tecnologias Utilizadas**

### **Front-end**

* ReactJS
* Vite
* TailwindCSS
* Axios
* React Router

### **Back-end**

* Java 21
* Spring Boot
* Spring Security (JWT + Roles)
* Spring Data JPA
* Spring AI (OpenAI)
* Maven

### **Banco de Dados**

* PostgreSQL
* Neon (Hospedagem PaaS)
* H2 (ambiente de teste)

### **DevOps & Infra**

* Azure (Back-end)
* Vercel (Front-end)
* GitHub Actions (CI/CD)

### **Design e Documentação**

* Figma
* Swagger (OpenAPI)

---

## 🏗️ **Arquitetura**

O projeto segue uma arquitetura moderna, escalável e baseada em **separação por funcionalidades**.

### **Back-end**

Padrão *Package by Feature*:

* **Controller** – Endpoints e entrada das requisições
* **Service** – Regras de negócio
* **Repository** – Acesso ao banco de dados via JPA
* **Shared/** – Configurações globais, segurança e exceções

### **Front-end**

Estruturado por domínio de funcionalidades:

* **features/** – Lógica e componentes específicos
* **components/** – UI reutilizável
* **services/** – Comunicação com a API
* **pages/** – Páginas completas
* **contexts/** – Estados globais (ex: Auth)
* **hooks/** – Hooks reutilizáveis

---

## ▶️ **Como Executar o Projeto**

### **1. Pré-requisitos**

* Git
* Java 21 e Maven 3.9+
* Node.js 18+
* Variáveis de ambiente:

  * `OPENAI_API_KEY`
  * `JWT_SECRET`

---

## ⚙️ **2. Executando o Back-end**

```bash
git clone https://github.com/projeto-integrador-full-stack-jr/backend.git
cd backend
```

Configure as variáveis de ambiente:

```
JWT_SECRET=seu_segredo
OPENAI_KEY=sua_chave_openai
SPRING_DATASOURCE_URL=...
SPRING_DATASOURCE_USERNAME=...
SPRING_DATASOURCE_PASSWORD=...
```

Execute:

```bash
./mvnw spring-boot:run
```

Acesse:

* API: [http://localhost:8080](http://localhost:8080)
* Swagger: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

---

## 💻 **3. Executando o Front-end**

```bash
git clone https://github.com/projeto-integrador-full-stack-jr/frontend.git
cd frontend
npm install
```

Crie o arquivo `.env`:

```
VITE_API_BASE_URL=http://localhost:8080
```

Rode o projeto:

```bash
npm run dev
```

Front-end disponível em:
➡️ [http://localhost:5173](http://localhost:5173)

---

## 👥 **Equipe do Projeto**

* **Levi Carlos de Lima Silva** – DevOps | Líder Técnico | PO
* **Breno Ribeiro de Moura Fé** – Front-end | Vice-líder
* **Alef Gabriel Torres Strogulski** – Back-end
* **Ana Isabel Araújo Lima** – Front-end
* **Gabriela Schumacher Neves** – UX/UI | Front-end
* **Ronan Gorski Cadó** – DBA | Back-end
* **William José de Moura da Rosa** – Back-end

### 👨‍🏫 Orientação

* **Jaques Antunes (Codifica Edu.)** – Professor responsável
