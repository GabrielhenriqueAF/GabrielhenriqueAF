# Hi, I'm Gabriel

Junior back-end developer at **GG Checkout**, a checkout and payments platform with more than 50,000 sellers. I work with Node.js, TypeScript and JavaScript. I'm also a **lawyer (OAB/RJ)** and a Software Engineering student at UNINTER.

Law taught me to read rules closely, describe scenarios precisely and distrust edge cases. I bring that to the back-end, to tests and to code review.

**Portfolio:** [gabriel-feitoza.widget-mundo-cloudflare.workers.dev](https://gabriel-feitoza.widget-mundo-cloudflare.workers.dev) · **LinkedIn:** [gabrielhfeitoza](https://www.linkedin.com/in/gabrielhfeitoza/) · **Resume:** [PDF](curriculo/Gabriel-Feitoza-Curriculo.pdf)

---

## In numbers

- **71 pull requests merged in my first six weeks as a developer** (41 fixes and 28 new features), across 4 repositories of a payments platform in production.
- **From support to development in under a year:** support analyst (Dec 2025), support lead (May 2026), junior developer (Oct 2026).
- **English C2** (EF SET, 96/100, reading and listening).

---

## What I work on

On a web platform in production, with a part in the team's code reviews. The code is private, so I can't show details here. In general, the work involves:

- **Back-end:** making the system more resilient to failure, with timeouts, retries and proper error responses
- **Front-end:** responsive dashboard screens, with light and dark themes
- **Integrations:** connections with external services, released gradually behind feature flags
- **Quality:** automated tests, bug fixes and code review

Two examples of how I work:

- **A bug that only happened in production.** A seller reported that a product description would not save. I found the cause (a React feature that was only turned on in the production build, outside the tests), fixed it and covered it with tests.
- **Failures in the database connection.** Sellers saw an internal error. Now the system answers "try again" (503) and retries safe reads with a time limit, with tests.

---

## Personal projects

### [Rotina](https://github.com/GabrielhenriqueAF/rotina)

A personal planner that runs in the browser, with no account and no sign-up: calendar, goals, habits, journal, dream board and money. It works offline, installs as an app (PWA) and syncs across devices with a secret code, with **end-to-end encryption** (AES-GCM 256, keys derived with HKDF), so the server only stores encrypted text. Plain JavaScript (ES modules, no bundler, no dependencies); the sync server is a Cloudflare Worker with KV.

`JavaScript` · `PWA` · `Web Crypto` · `Cloudflare Workers`

### [GLink](https://github.com/GabrielhenriqueAF/glink)

A private app for two people who live in different places: time and weather on both sides, chat, letters, a map with location shared only with both people's consent, games and reminders. It runs as a PC widget (Electron), a site/PWA (React) and an Android app (Capacitor).

`Electron` · `React` · `Capacitor` · `Node.js` · `SQLite`

### [Daymint](https://github.com/GabrielhenriqueAF/Daymint)

A desktop app to plan the week and record the real time of each activity. It charts only the hours actually completed, syncs with Google Calendar and keeps the data in a local SQLite database with a daily backup.

`Electron` · `JavaScript` · `SQLite`

### [Primeiro Treino](https://github.com/GabrielhenriqueAF/primeiro-treino)

A workout app for people who have never trained. No sign-up, and it works offline.

`JavaScript`

---

## Tools

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## Certificates

- **EF SET English Certificate:** 96/100 (C2 Proficient)
- **Claude Academy: Claude 101** (Anthropic)
- **Generative AI Applied to Law, 2025 edition** (OAB SP, Trybe, Jusbrasil and ITS Rio)

---

## Studying now

- SQL and PostgreSQL, Redis, Docker and CI with GitHub Actions
- Cloud basics (AWS) and applied AI with the Claude API
- Rust
- Software Engineering at UNINTER

---

## How I work

- I prefer small, well-explained changes, with one idea per pull request
- I write tests together with the code
- I review my teammates' code and answer the comments I get
- My Law background helps a lot: I pay attention to the rules, describe scenarios well and distrust edge cases

---

## Contact

- GitHub: [@GabrielhenriqueAF](https://github.com/GabrielhenriqueAF)
- LinkedIn: [gabrielhfeitoza](https://www.linkedin.com/in/gabrielhfeitoza/)
- Resume: [PDF](curriculo/Gabriel-Feitoza-Curriculo.pdf)

---

<details>
<summary><strong>Versão em português</strong></summary>

## Oi, eu sou o Gabriel

Sou advogado de formação, estudante de Engenharia de Software na UNINTER e desenvolvedor em início de carreira. Gosto de trabalhar com back-end e de criar telas que façam sentido para quem vai usar.

Hoje sou Desenvolvedor Júnior na GG Checkout e estudo programação todos os dias, principalmente aprendendo na prática.

### Em números

- **71 pull requests incorporados nas minhas primeiras seis semanas como desenvolvedor** (41 correções e 28 recursos novos), em 4 repositórios de uma plataforma de pagamentos em produção.
- **Do suporte ao desenvolvimento em menos de um ano:** analista de suporte (dez/2025), líder de suporte (mai/2026) e desenvolvedor júnior (out/2026).
- **Inglês C2** (EF SET, 96/100, leitura e compreensão oral).

### No que estou trabalhando

Em uma plataforma web em produção, com participação nas revisões de código do time. O código é privado, então não mostro detalhes por aqui. De forma geral, o trabalho envolve:

- **Back-end:** deixar o sistema mais resistente a falhas, com tempos limite, novas tentativas e respostas de erro adequadas
- **Front-end:** telas de painel e interfaces responsivas, com tema claro e escuro
- **Integrações:** conexão com serviços externos, liberadas aos poucos com feature flags
- **Qualidade:** testes automatizados, correção de bugs e revisão de código

### Projetos pessoais

- **[Rotina](https://github.com/GabrielhenriqueAF/rotina):** planner pessoal no navegador, sem conta e sem cadastro, que funciona offline e sincroniza entre aparelhos com **criptografia ponta a ponta** (o servidor só guarda texto cifrado). Feito em JavaScript puro, com um Cloudflare Worker.
- **[GLink](https://github.com/GabrielhenriqueAF/glink):** app privado para duas pessoas que moram em lugares diferentes, com widget de PC, site/PWA e versão Android.
- **[Daymint](https://github.com/GabrielhenriqueAF/Daymint):** app desktop para organizar a semana e acompanhar os estudos, com horário real de cada atividade, gráficos só com as horas concluídas, sincronização com o Google Agenda e backup diário em SQLite.
- **[Primeiro Treino](https://github.com/GabrielhenriqueAF/primeiro-treino):** app de treino para quem nunca treinou, sem cadastro e que funciona offline.

### Como eu trabalho

- Prefiro mudanças pequenas, bem explicadas e com uma ideia por pull request
- Escrevo testes junto com o código
- Reviso código dos colegas e respondo os comentários que recebo
- A formação em Direito ajuda bastante: presto atenção nas regras, descrevo bem os cenários e desconfio dos casos de borda

</details>
