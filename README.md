# FinFlow — Finanças Pessoais

> Controle total das minhas finanças pessoais, 100% no navegador. Sem servidor, sem backend, sem custos.

## Funcionalidades

- **Dashboard completo** com saldo, entradas, saídas, gastos do mês e metas
- **Transações** com categorias (alimentação, transporte, estudos, lazer, academia, investimentos)
- **Gráficos** — pizza por categoria e barras de evolução mensal
- **Histórico** com filtros por tipo e categoria, busca por texto
- **Resumo mensal** com navegação entre meses e tabela histórica
- **Metas financeiras** com progresso visual e prazo
- **Gamificação** — nível financeiro, XP, streak de dias, conquistas/badges
- **Estatísticas** — categoria mais gasta, média semanal, previsão de saldo
- **Exportar/Importar** dados em JSON para backup
- **Dark/Light mode** com persistência
- **PWA** — instalável, funciona offline

## Deploy no GitHub Pages

1. Crie um repositório no GitHub (ex: `finflow`)
2. Faça upload dos 3 arquivos: `index.html`, `manifest.json`, `sw.js`
3. Vá em **Settings → Pages → Source**: selecione `main` branch, pasta `/root`
4. Aguarde ~1 minuto e acesse `https://seuuser.github.io/finflow`

## Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML/CSS/JS puro | Estrutura e lógica |
| `localStorage` | Persistência de dados local |
| [Chart.js](https://chartjs.org) | Gráficos interativos |
| [Font Awesome](https://fontawesome.com) | Ícones |
| Google Fonts (Syne + DM Mono) | Tipografia |
| PWA (manifest + SW) | Instalação offline |

## Privacidade

Todos os dados ficam **exclusivamente no seu navegador** via `localStorage`. Nenhum dado é enviado para servidores externos.

## Categorias

**Saídas:** Alimentação 🍔 · Transporte 🚗 · Estudos 📚 · Lazer 🎮 · Academia 💪 · Investimentos 📈 · Outros  
**Entradas:** Salário 💼 · Freelance 💻 · Renda Extra 💡 · Rendimentos 📈 · Outros

---

Feito de ❤️ para controle financeiro pessoal simples e poderoso.
