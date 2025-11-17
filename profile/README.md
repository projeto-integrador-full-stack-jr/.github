# **MentorIA – Plataforma de Mentoria Profissional Inteligente**

O **MentorIA** é uma plataforma web full-stack desenvolvida como o projeto integrador final do curso **Desenvolvedor Fullstack Jr (+PraTI / Codifica Edu)**.
Seu objetivo é oferecer **orientação profissional personalizada**, baseada em Inteligência Artificial e estruturada de forma clara, acessível e aplicável ao dia a dia de profissionais em qualquer etapa da carreira.

---

## 🚀 **Visão Geral do Projeto**

Profissionais em início ou transição de carreira frequentemente enfrentam excesso de informações, conselhos superficiais e dificuldade em organizar prioridades.
O **MentorIA** nasce para resolver esse problema oferecendo:

* ✔ Planos de carreira **estruturados**,
* ✔ Orientações **personalizadas por IA**,
* ✔ Organização de metas e notas,
* ✔ Histórico de mentorias,
* ✔ E um painel administrativo completo para gestão da plataforma.

O foco é transformar um problema real em uma solução digital **robusta, escalável e com impacto social**.

---

## 👥 **Equipe do Projeto**

* **Levi Carlos de Lima Silva** – DevOps | Líder | PO
* **Breno Ribeiro de Moura Fé** – Front-end | Vice-líder
* **Alef Gabriel Torres Strogulski** – Back-end
* **Ana Isabel Araújo Lima** – Front-end
* **Gabriela Schumacher Neves** – UX/UI | Front-end
* **Ronan Gorski Cadó** – DBA | Back-end
* **William José de Moura da Rosa** – Back-end

### 👨‍🏫 Orientação

* **Jaques Antunes (Codifica Edu.)** – Professor responsável

---

## 🛠️ **Tecnologias Utilizadas**

| Categoria | Tecnologias |
| :--- | :--- |
| **Front-end** | ReactJS, Vite, TailwindCSS, Axios, React Router |
| **Back-end** | Java 21, Spring Boot, Spring Security (JWT + Roles), Spring Data JPA, Spring AI (OpenAI), Maven |
| **Banco de Dados** | PostgreSQL, Neon (Hospedagem PaaS), H2 (ambiente de teste) |
| **DevOps & Infra** | Azure (Back-end), Vercel (Front-end), GitHub Actions (CI/CD) |
| **Design e Documentação** | Figma, Swagger (OpenAPI) |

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
