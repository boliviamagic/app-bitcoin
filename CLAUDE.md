# CLAUDE.md — Convenções do Projeto Bitcoin Dashboard

## Contexto
Dashboard educacional de Bitcoin em HTML puro (sem build tools, sem npm).
Deve ser abrível com duplo clique no navegador, sem servidor.

## Regras de código

- **Um único arquivo HTML** — todo CSS e JS ficam dentro de `index.html`.
  Não criar arquivos `.js` ou `.css` separados.
- **Sem dependências locais** — usar apenas CDN (Chart.js, Day.js, Flatpickr).
- **API: Binance Public** — base URL `https://api.binance.com/api/v3`, sem autenticação.
  Não trocar para outra API sem confirmar com o usuário.
- **Idioma do usuário** — todas as mensagens visíveis na tela em **português**.
  Comentários no código podem ser em português ou inglês.
- **Tratamento de erros** — sempre mostrar mensagem amigável em português.
  Nunca deixar a tela em branco ou mostrar erro técnico (stack trace, JSON).
- **Sem console.log em produção** — remover antes de entregar.

## Design

- Tema escuro: fundo `#0d0d0d`, cards `#1a1a1a`
- Acento Bitcoin: `#F7931A`
- Positivo: `#00c853` | Negativo: `#ff1744`
- Gráficos com linha laranja e preenchimento semitransparente
- Layout responsivo via CSS Grid (`auto-fit / minmax`)

## Estrutura do projeto

```
index.html   ← arquivo principal (abrir no navegador)
plan.md      ← documentação e checklist
CLAUDE.md    ← este arquivo (convenções para o Claude Code)
```
