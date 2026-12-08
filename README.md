<div align="center">

# 🐷 Cofrinho 2.0

### Seu dinheiro guardado, seus planos no bolso.

**Controle financeiro pessoal — sem cadastro, sem nuvem, sem mensalidade.**
Tudo roda no seu navegador e os seus dados ficam só no seu computador.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chart.js&logoColor=white)](https://www.chartjs.org)
[![100% client-side](https://img.shields.io/badge/100%25_client_side-6366f1?style=for-the-badge)](#)
[![Sem cadastro](https://img.shields.io/badge/sem_cadastro-10b981?style=for-the-badge)](#)

👉 **Usar agora:** https://allyxzs.github.io/management-system-teml/

![Demonstração do Cofrinho 2.0](assets/demo.gif)

</div>

---

## ✨ O que mudou na 2.0

A primeira versão já controlava entradas e saídas. A **2.0** virou um cofrinho de verdade: ela **planeja, avisa e comemora com você**.

| Antes (v1) | Agora (v2.0) |
|---|---|
| Só registrar e ver totais | 🎯 **Orçamentos por categoria** com alerta de estouro |
| Sem metas | 🐷 **Metas de economia** com barra de progresso e festa ao bater a meta |
| Tudo manual | 🔁 **Despesas fixas** que se repetem sozinhas todo mês |
| Só gráfico de barras | 🍩 **Gráfico de rosca** por categoria + barras de 6 meses |
| Sem edição | ✏️ **Editar** qualquer registro (e excluir o registro certo!) |
| Sem busca | 🔎 **Busca, filtro por mês** e limpeza de filtros |
| Sem exportação | 📥 **Exportar CSV**, 💾 **backup JSON** e 📂 **importar** de volta |
| Só tema claro | 🌙 **Modo escuro** que lembra da sua escolha |

## 💡 O que o Cofrinho faz por você

- **Dashboard vivo** — saldo, entradas, saídas, balanço do mês e total guardado nas metas, tudo atualizado na hora.
- **Insights automáticos** — maior gasto do mês, média diária e comparação com o mês passado (pra comemorar ou repensar 😅).
- **Orçamentos do mês** — defina quanto pode gastar em Alimentação, Lazer, Moradia... e veja a barra encher. Estourou? Ele avisa em vermelho.
- **Metas de economia** — "Viagem de férias", "Notebook novo"... guarde um pouco por vez, saque se precisar e receba um 🎉 quando bater a meta.
- **Recorrentes sem dor** — marque aluguel, internet e curso como fixos e gere o mês inteiro com um clique. Sem duplicar nada.
- **Tudo pesquisável** — busque por descrição, filtre por mês, tipo e categoria, ordene por data.
- **Seus dados, seus mesmo** — nada sai do navegador. Backup em JSON pra levar pra onde quiser.

## 🖼️ Por dentro

### Dashboard
![Dashboard do Cofrinho](assets/print-dashboard.png)

### Orçamentos e metas
![Orçamentos por categoria e metas de economia](assets/print-orcamentos-metas.png)

### Para onde vai o dinheiro
![Gráfico de rosca por categoria](assets/print-rosca.png)

### Modo escuro
![Cofrinho no modo escuro](assets/print-dark.png)

## 🚀 Como usar

**Opção 1 — direto no navegador:**
Abra https://allyxzs.github.io/management-system-teml/ e pronto.

**Opção 2 — no seu computador:**
```bash
git clone https://github.com/allyxzs/management-system-teml.git
cd management-system-teml
# abra o index.html no navegador — não precisa instalar nada
```

> ✨ **Primeira vez?** Clique em **"Carregar dados de exemplo"** pra ver tudo funcionando com registros, orçamentos e metas de mentirinha. Depois é só limpar e começar o seu.

## 🧰 Tecnologias

- **HTML + CSS + JavaScript puro** — um único `index.html`, zero build, zero dependência pra rodar.
- **Tailwind CSS** — o visual, via CDN.
- **Chart.js** — os gráficos de barras e de rosca.
- **Font Awesome** — os ícones.
- **localStorage** — onde os seus dados moram (no seu navegador, não na nuvem).

## 🔒 Privacidade

O Cofrinho não tem servidor, não tem conta e não envia **nada** pra lugar nenhum. Os registros, orçamentos e metas ficam salvos no `localStorage` do seu navegador. Limpar os dados do navegador apaga tudo — por isso existe o backup em JSON. 💾

## 🐛 Corrigido nesta versão

- **Excluir com filtro ativo apagava o registro errado** — o botão usava a posição na lista filtrada pra apagar na lista completa. Agora cada registro é excluído pelo seu ID.
- **Datas apareciam um dia antes** — `new Date("2025-09-15")` vira meia-noite UTC, que no Brasil (UTC-3) é o dia 14. As datas agora são interpretadas no horário local.
- **Recorrentes duplicavam** — gerar o mês duas vezes criava cópias das cópias. Agora só os lançamentos originais geram o mês, e cada mês só é gerado uma vez.

## 📁 Estrutura

```
management-system-teml/
├── index.html          # o app inteiro (HTML + CSS + JS)
├── assets/
│   ├── demo.gif
│   ├── print-dashboard.png
│   ├── print-orcamentos-metas.png
│   ├── print-rosca.png
│   └── print-dark.png
└── README.md
```

## 📜 Histórico

- **v2.0.0 — 08/12/2026 — "Cofrinho"** 🐷 — super update: orçamentos, metas, recorrentes, modo escuro, edição, busca, exportação, backup, insights e correção de 3 bugs.
- **v1.0 — 15/09/2025** — primeira versão: registros, totais, gráfico de 6 meses e filtros básicos.

---

<div align="center">

Feito com 💰 e carinho · **Cofrinho 2.0** — porque guardar dinheiro também pode ser divertido.

</div>
