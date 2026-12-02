<h1 align="left">Hi 👋! My name is Alejandro and I'm a Colombian web developer.</h1>

<p align="left"><i>También hablo español, así que puedes escribirme en el idioma que prefieras.</i></p>

<p align="left">
🛜 Currently working on my own website<br>
🧑🏻‍🎓 Studying Software Engineering at Universidad Distrital Francisco José de Caldas<br>
👨‍💻 Working as a developer since 2018<br>
🤖 Lately building apps that use AI APIs like Claude and Gemini<br>
🌎 Spanish (native) and English
</p>

<br>
🧑🏻‍🎓 Studying Software Engineering at Universidad Distrital Francisco José de Caldas<br>
👨‍💻 Working as a developer since 2018<br>
🤖 Integrating AI APIs (Claude, Gemini, Cloudflare Workers AI) into web apps<br>
🌎 Bilingual: Spanish (native) and English
</p>

<br>

<h2 align="left">💻 Tech Stack</h2>

<p align="left"><b>Frontend</b></p>
<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="javascript logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="40" alt="typescript logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="40" alt="react logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" height="40" alt="nextjs logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitejs/vitejs-original.svg" height="40" alt="vite logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" height="40" alt="html5 logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" height="40" alt="css3 logo" />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/tailwindcss/06B6D4" height="40" alt="tailwindcss logo" />
</div>

<p align="left"><b>Backend & Data</b></p>
<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="40" alt="nodejs logo" />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=express" height="40" alt="express logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/supabase/supabase-original.svg" height="40" alt="supabase logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="40" alt="postgresql logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="40" alt="mysql logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="python logo" />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=php" height="40" alt="php logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="40" alt="java logo" />
</div>

<p align="left"><b>Tools & Deployment</b></p>
<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" alt="git logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitest/vitest-original.svg" height="40" alt="vitest logo" />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=vercel" height="40" alt="vercel logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/netlify/netlify-original.svg" height="40" alt="netlify logo" />
</div>

<br>

<h2 align="left">🚀 Projects</h2>

### 🍒 Cereza
A cycle tracker and calendar for couples, in Spanish. You log your period and symptoms, keep your own calendar and share one with your partner. It installs on your phone as a PWA.

Health records are private by default, and the permissions live in the database (Supabase Row Level Security), not in the app. Notifications arrive even with the app closed: a `pg_cron` job calls an Edge Function that encrypts and signs each push message (VAPID) with no third-party library.

React, TypeScript, Vite, Tailwind CSS, Supabase and Vitest, deployed on Vercel. Private repo.

### 🏠 Real estate website (client project)
A site for a real estate agency, with a property catalog and an admin panel where the client updates listings and contact info on their own. I moved their data from a Google Sheet to Supabase, and the exact address of each property is only visible to admins.

Every page is prerendered at build time, so Google can index it and WhatsApp shows a proper preview when someone shares a link. When the client saves a change, a Supabase webhook starts a new build on Netlify.

React, TypeScript, Vite, Tailwind CSS and Supabase, deployed on Netlify. Private repo.

### 👕 Casa Lino
An online clothing showroom. You change the model's clothes one piece at a time, or upload a photo of yourself and see the outfit on you. The images come from FLUX.2 on Cloudflare Workers AI (Gemini works too), and an Express server keeps the API keys out of the browser. There's also a stylist built on Claude that suggests three outfits for whatever occasion you type.

Each generated image costs money, so results are cached and an outfit only gets generated if you stay on it for a second and a half.

React, TypeScript, Vite, Tailwind CSS, Express and Vitest.

### 📚 Older repos
- [Dashboard](https://github.com/AlejoMesaC/Dashboard): the invoices dashboard from the official Next.js App Router course (Next.js, TypeScript, Tailwind CSS, NextAuth, PostgreSQL).
- [Trabajo-Final-Poo](https://github.com/AlejoMesaC/Trabajo-Final-Poo): my final project for Object-Oriented Programming at university, a Java model of Pokémon types.

<br>

<h2 align="left">🌐 Contact</h2>

<div align="left">
  <a href="mailto:alejandromesacanizales@gmail.com">
    <img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="gmail logo" />
  </a>
  <a href="https://www.linkedin.com/in/alejandro-mesa-canizales-b314a1350/" target="_blank">
    <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="linkedin logo" />
  </a>
  <a href="https://www.instagram.com/alejandromesacanizales/" target="_blank">
    <img src="https://img.shields.io/static/v1?message=Instagram&logo=instagram&label=&color=E4405F&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="instagram logo" />
  </a>
</div>

<br>

<h2 align="left">🐍 GitHub Contributions</h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AlejoMesaC/AlejoMesaC/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AlejoMesaC/AlejoMesaC/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/AlejoMesaC/AlejoMesaC/output/github-snake.svg" />
</picture>
