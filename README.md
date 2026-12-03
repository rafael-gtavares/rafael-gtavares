# Rafael Tavares

### Desenvolvedor Full Stack Júnior | JavaScript, React.js, Node.js, Express.js e MongoDB

Trabalho com desenvolvimento web de ponta a ponta: interface, API, banco de dados e deploy. Me formei no Ensino Médio integrado ao Técnico em Informática do **CEFET/RJ** (atual UFCI/RJ) e hoje desenvolvo aplicações completas no ecossistema JavaScript — uma delas já em produção, usada por professores e alunos.

Também me interesso por **segurança da informação**, e isso aparece no código: validação no servidor, controle de acesso por papéis, rate limiting e proteção contra injeção NoSQL.

---

## Tecnologias

#### Stack principal
É com ela que construí os projetos abaixo.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4)

#### Também já estudei e usei

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=FFD43B)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

#### Ferramentas e deploy

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)

---

## Projetos em destaque

### Portal Telecom nas Escolas

Plataforma do CEFET/RJ para divulgar e gerenciar cursos e eventos gratuitos de Telecomunicações oferecidos a estudantes de outras instituições. **Está em produção** e sigo trabalhando em melhorias e novas funcionalidades.

Desenvolvi o projeto em dupla e fiquei responsável por grande parte da implementação, tanto no front-end quanto no back-end.

- Autenticação com JWT (access e refresh token), verificação de e-mail e recuperação de senha
- Quatro níveis de acesso — aluno, professor, admin e superadmin — validados na API e refletidos na interface
- API REST para cursos, inscrições, fila de espera, pré-requisitos e conflitos de horário
- Gerenciamento de usuários, escolas, materiais, avaliações e certificados em PDF
- Upload de arquivos com Cloudinary e e-mails transacionais com Brevo
- Painel com métricas e gráficos para professores e administradores

**Stack usada:**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)

<a href="https://cefet-telecom.vercel.app/"><img src="https://img.shields.io/badge/Acessar_a_plataforma-2A9D8F?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar a plataforma"></a>

<sub>Código-fonte em repositório privado.</sub>

### JW Joalheria

Loja virtual para uma joalheria autoral que vende peças sob encomenda. É um projeto para cliente real, com regras de negócio de verdade: estoque, pedidos, frete e pagamento. Desenvolvi sozinho o front-end e o back-end, e o site está em fase final antes do lançamento.

- Catálogo com filtros e busca, página de produto com galeria e carrinho salvo por conta
- Cálculo de frete integrado à API dos Correios, feito no servidor a partir dos dados do banco
- Pagamento com Mercado Pago e confirmação por webhook com verificação de assinatura
- Login com Firebase Authentication e acesso administrativo restrito por custom claim
- Painel administrativo de estoque (com upload de fotos), pedidos, avaliações e vendas
- Testes automatizados da API com Vitest, Supertest e MongoDB em memória

**Stack usada:**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Mercado Pago](https://img.shields.io/badge/Mercado_Pago-00B1EA?style=flat-square&logo=mercadopago&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

<a href="https://jw-joalheria1.vercel.app/"><img src="https://img.shields.io/badge/Ver_pr%C3%A9via-2A9D8F?style=for-the-badge&logo=vercel&logoColor=white" alt="Ver prévia"></a>

<sub>Código-fonte em repositório privado. A prévia ainda não é a versão de produção.</sub>

---

## Estatísticas

<p>
  <img src="./profile/stats.svg" alt="Atividade no GitHub" height="150">
  <img src="./profile/top-langs.svg" alt="Linguagens mais usadas" height="150">
</p>

---

## Contato

<a href="https://www.linkedin.com/in/rafael-gtavares"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D&logoColor=white" alt="LinkedIn"></a>
<a href="https://portfolio-rafael-tavares.netlify.app/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-2A9D8F?style=for-the-badge&logo=netlify&logoColor=white" alt="Portfólio"></a>
<a href="mailto:rafael.tavares.informatica@gmail.com"><img src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
