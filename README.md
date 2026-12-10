# EFM Black Friday — Landing Page de Campanha

Landing page desenvolvida para a campanha de Black Friday da **EFM Languages** (cursos de inglês e espanhol), com comparativo interativo de planos, simulação de benefícios e direcionamento contextualizado para atendimento via WhatsApp.

🔗 **Site em produção:** [efm-black-friday.netlify.app](https://efm-black-friday.netlify.app/)

---

## 🎯 Funcionalidades

- **Comparativo dinâmico de planos:** alternância entre modalidades (Inglês e Espanhol) a partir de configuração declarativa (`config/campaign.json`).
- **CTAs contextualizados:** geração segura de links para WhatsApp pré-preenchidos com idioma e plano selecionado (`src/media.js` com sanitização de URLs).
- **Acessibilidade e performance:** suporte a `prefers-reduced-motion`, navegação por teclado, fonte local (`@fontsource-variable/montserrat`) e headers de segurança/cache em `netlify.toml`.
- **Testes automatizados:** testes unitários em Node (`node --test`) cobrindo regras de campanha, sanitização de mídia e analytics.

---

## 🛠️ Tecnologias

- **JavaScript (ES Modules)** + **HTML5 / CSS3**
- **Vite**
- **Node.js Test Runner (`node --test`)** & **Playwright**
- **Netlify**

---

## ⚙️ Como executar localmente

```bash
npm install
npm run dev
```

### Testes e build

```bash
npm test
npm run build
```
