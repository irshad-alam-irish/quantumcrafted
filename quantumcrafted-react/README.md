# QuantumCrafted
Full-stack studio website by **Irshad Alam** — https://quantumcrafted.vercel.app
## Tech
React 18, Vite 5, Tailwind CSS 3. Black / white / light-yellow theme, no photo.
## Features
- 9 services explorer (Websites, MERN, Python/FastAPI, E-commerce, SaaS, AI, APIs, Redesign, AWS)
- Blurred pricing with 👁 eye button → email form ("we will send pricing on email")
- Instant quote calculator (service + features + timeline)
- 20-second one-tap brief builder, book-a-call form (mailto)
- Selected work, 4-step process, reviews, guestbook, FAQ
- Visit counter (localStorage placeholder — swap in Vercel Analytics/Plausible for real total + live visitors)
## Run / Deploy
`npm install && npm run dev` · Build: `npm run build` (output `dist`) · Deploy: import repo in Vercel, Vite auto-detected.
Forms are frontend-only (mailto/localStorage); connect a backend/Formspree for lead storage.
