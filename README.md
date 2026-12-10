<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:5b21b6,100:8b5cf6&height=230&section=header&text=H%C3%A9xis&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Jogos%20e%20desafios%20de%20matem%C3%A1tica&descSize=20&descAlignY=60&animation=fadeIn" width="100%" />

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=A78BFA&center=true&vCenter=true&width=620&lines=Jogos+r%C3%A1pidos+com+quest%C3%B5es+geradas+na+hora;Arcade+com+seis+jogos+e+ranking+por+turma;Simulados+de+ENEM%2C+Vestibular+e+OBMEP;Painel+do+professor+com+desempenho+dos+alunos" />

[![Acessar o site](https://img.shields.io/badge/acessar-xis.app.br-8b5cf6?style=for-the-badge)](https://xis.app.br)

![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61dafb)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-0f172a?style=flat-square&logo=tailwindcss&logoColor=38bdf8)
![Node.js](https://img.shields.io/badge/Node.js-1f2937?style=flat-square&logo=nodedotjs&logoColor=5fa04e)
![Express](https://img.shields.io/badge/Express_5-1f2937?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2937?style=flat-square&logo=postgresql&logoColor=4169e1)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-1f2937?style=flat-square&logo=drizzle&logoColor=c5f74f)
![Cloudflare](https://img.shields.io/badge/Cloudflare-1f2937?style=flat-square&logo=cloudflare&logoColor=f38020)

</div>

<!-- Coloque os prints na pasta img/ deste repositório com esses nomes -->
<p align="center">
  <img src="img/inicio.png" alt="Tela inicial do Héxis" width="85%">
</p>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 📌 Sobre

O Héxis é o meu Trabalho de Conclusão de Curso. A ideia é tornar a prática de matemática mais
interativa: o aluno treina com jogos rápidos e simulados, o professor cria turmas e desafios e
acompanha o desempenho de cada aluno.

O nome vem de *héxis*, conceito de Aristóteles para a disposição que se constrói com a prática.

Desenvolvi o projeto inteiro sozinho: front-end, API, banco de dados e deploy.

## ✨ Funcionalidades

**Para o aluno**
- **Jogos rápidos** com questões geradas na hora, em vários conteúdos e níveis de dificuldade, com cronômetro
- **Arcade** com seis jogos: Chuva de Números, Maior ou Menor, Alvo Numérico, Mathle, Equilibre a Balança e Batalha no Plano, cada um com ranking por turma
- **Simulados** no estilo ENEM, Vestibular e OBMEP, com gabarito e explicações
- **Teclado matemático** e respostas equivalentes aceitas (`3/4`, `0,75` e `0.75` valem a mesma coisa)
- Histórico, estatísticas de acertos e ranking da turma

**Para o professor**
- Criação de turmas com código de entrada
- Desafios montados a partir do banco de questões (seleção automática por filtros ou manual), com prazo
- Painel com o desempenho de cada aluno e os resultados de cada desafio

**Para o administrador**
- Gerenciamento de usuários, códigos de professor, questões e conteúdos

<p align="center">
  <img src="img/arcade.png" alt="Arcade" width="48%">
  <img src="img/painel-professor.png" alt="Painel do professor" width="48%">
</p>

## 🔒 Destaques técnicos

- **Pontuação à prova de trapaça:** quem conduz as partidas do Arcade é o servidor. O navegador só
  desenha o jogo; cada jogada é conferida pela API, que calcula a pontuação com o próprio relógio.
  Na Chuva de Números (60 quadros por segundo), a API refaz a partida inteira a partir das teclas apertadas.
- **Questões dos jogos rápidos em token cifrado** (AES-256-GCM): o aluno não consegue ler a resposta
  nem reenviar uma questão já respondida, e o banco não precisa guardar cada questão gerada.
- **Dificuldade verificada:** cada questão gerada informa suas métricas, e a API descarta as que
  não batem com o nível pedido.
- **Segurança:** senhas com bcrypt, JWT, controle de acesso por função verificado no backend,
  validação de todas as entradas com Zod, Helmet, CORS restrito e rate limit.
- **Testes** unitários e de integração com PostgreSQL em memória (PGlite), sem precisar de Docker.

## 🏗️ Arquitetura

| Parte | Tecnologias | Onde roda |
| --- | --- | --- |
| Front-end (`web/`) | React 19, Vite, Tailwind CSS, shadcn/ui, KaTeX | Cloudflare Workers |
| API (`src/`) | Node.js, Express 5, Zod, JWT, Pino | Render |
| Banco | PostgreSQL com Drizzle ORM | Supabase |

## 💻 Código-fonte

O código do Héxis fica em um repositório privado. Este repositório reúne a apresentação do projeto:
o que ele faz, como foi construído e prints das telas. Se quiser conversar sobre o código ou ver
uma demonstração, é só me chamar.

## 👨‍💻 Autor

**Eduardo Silva Oliveira**. TCC orientado pelo professor João Victor.

<!-- Troque pelo link do seu LinkedIn -->
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/SEU-USUARIO)
[![GitHub](https://img.shields.io/badge/GitHub-Eduardo--SOliveira-181717?style=flat-square&logo=github)](https://github.com/Eduardo-SOliveira)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,50:5b21b6,100:0f0c29&height=120&section=footer" width="100%" />
