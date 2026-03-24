# 🪙 KIDCOIN

Plataforma **gamificada de educação financeira** para crianças de **8 a 10 anos**.

Este projeto foi desenvolvido como parte do **Projeto Integrador** do curso de **Desenvolvimento de Software Multiplataforma** da **FATEC Votorantim**.

A aplicação utiliza **quizzes interativos** e **mecânicas de gamificação** para ensinar conceitos de educação financeira de forma **divertida, acessível e educativa**.

---

# 👨‍💻 Integrantes do Grupo

* Nome do Integrante 1
* Nome do Integrante 2
* Nome do Integrante 3
* Nome do Integrante 4
* Nome do Integrante 5
* Nome do Integrante 6

**Curso:** Desenvolvimento de Software Multiplataforma
**Instituição:** FATEC Votorantim

---

# 🎯 Objetivo do Projeto

O objetivo do **KIDCOIN** é ensinar **educação financeira desde a infância**, utilizando **elementos de gamificação** para aumentar o engajamento das crianças no aprendizado.

A plataforma permite que:

* 👦 **Alunos aprendam através de quizzes interativos**
* 👩‍🏫 **Professores acompanhem o desempenho da turma**
* 📊 **A evolução dos alunos seja monitorada de forma pedagógica**

---

# 🚀 Funcionalidades

## 👦 Aluno

* Login no sistema
* Realização de quizzes educativos
* Ganho de **moedas virtuais** e **experiência**
* Visualização do **ranking da turma**
* Personalização de **avatar**
* Visualização de **medalhas**

---

## 👩‍🏫 Professor

* Criação de turmas
* Cadastro de alunos **sem necessidade de e-mail**
* Organização de alunos por sala
* Visualização de desempenho dos alunos
* Envio de **feedback pedagógico**

---

## ⚙️ Administrador

* Criação e gerenciamento de quizzes
* Definição de recompensas (moedas e experiência)
* Criação de **trilhas de aprendizado**
* Organização de atividades educacionais
* Monitoramento de dados da plataforma

---

# 🏗 Arquitetura do Projeto

O sistema foi desenvolvido utilizando a arquitetura **MVC (Model-View-Controller)**, que permite:

* Separação de responsabilidades
* Melhor organização do código
* Maior escalabilidade
* Facilidade de manutenção

### Estrutura básica

```
src
 ├── models
 ├── controllers
 ├── routes
 ├── services
 └── views
```

---

# 🔗 API RESTful

A aplicação possui uma **API RESTful**, permitindo operações completas de manipulação de dados.

| Método | Descrição             |
| ------ | --------------------- |
| GET    | Buscar dados          |
| POST   | Criar novos registros |
| PUT    | Atualizar registros   |
| DELETE | Remover registros     |

### Exemplos de rotas

```
GET /students
POST /students
PUT /students/:id
DELETE /students/:id
```

---

# 🧩 Microsserviço

O sistema possui um **microsserviço dedicado ao gerenciamento de quizzes e recompensas**.

Responsabilidades do microsserviço:

* Gerenciamento das perguntas
* Validação de respostas
* Cálculo de recompensas (moedas e experiência)

Esse microsserviço se comunica com a **API principal da aplicação**.

---

# 🔐 Sistema de Autenticação

A aplicação possui um sistema de autenticação de usuários que permite:

* Login de usuários
* Validação de credenciais
* Proteção de rotas privadas

O sistema utiliza **tokens de autenticação** para garantir acesso seguro às rotas protegidas.

---

# 🛡 Proteção de Rotas

Rotas sensíveis da aplicação são protegidas através de **middleware de autenticação**, garantindo que apenas usuários autenticados possam acessá-las.

### Exemplos de rotas protegidas

* Criação de quizzes
* Visualização de dados de alunos
* Gerenciamento de turmas

---

# 💻 Interface do Usuário (SPA)

A interface do sistema foi desenvolvida utilizando o conceito de **Single Page Application (SPA)**, permitindo uma experiência de navegação **rápida e dinâmica**.

### Framework utilizado

* React
  ou
* Angular

---

# 🧪 Testes Unitários

Foram implementados **testes unitários** utilizando o framework **Jest**, garantindo o funcionamento correto das principais funcionalidades da aplicação.

### Exemplos de testes

* Autenticação de usuários
* Criação de quizzes
* Validação de respostas

---

# 📚 Documentação da API

A API está documentada utilizando:

* Swagger
  ou
* Postman

Link da documentação:

```
Link da documentação da API
```

---

# ☁️ Deploy

A aplicação está hospedada em nuvem.

### Frontend

```
Link da aplicação (Vercel)
```

### API

```
Link da API pública
```

---

# 🛠 Tecnologias Utilizadas

## Frontend

* React / Angular

## Backend

* Node.js
* Express

## Testes

* Jest

## Documentação

* Swagger / Postman

## Versionamento

* Git
* GitHub

---

# 📖 Estrutura do Conteúdo Educacional

O conteúdo educacional é organizado da seguinte forma:

```
Trilha de Aprendizado
   ↓
Atividades
   ↓
Quizzes
```

Cada quiz contém:

* Pergunta
* Quatro alternativas
* Uma resposta correta
* Recompensa em moedas
* Recompensa em experiência

---

# 💡 Motivação do Projeto

O Brasil apresenta **baixos níveis de educação financeira entre a população adulta**, o que contribui para **altos índices de endividamento**.

O projeto **KIDCOIN** busca contribuir para a formação de **crianças mais conscientes em relação ao uso do dinheiro**, utilizando **tecnologia e gamificação** como ferramentas educacionais.

---

# 📌 Status do Projeto

🚧 **Em desenvolvimento**

Projeto Integrador – **FATEC Votorantim**

---

# 📂 Repositório

Projeto hospedado publicamente no **GitHub**, conforme requisitos da disciplina.

```
Link do repositório
```
