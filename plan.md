# Plano: Bitcoin Dashboard em HTML

## Objetivo
Dashboard visual de Bitcoin em arquivo HTML único, sem ferramentas de instalação.
Projeto educacional para iniciantes abrirem diretamente no navegador.

## API
**Binance Public API** — gratuita, sem autenticação, sem cadastro.
Base URL: `https://api.binance.com/api/v3`

## Checklist de Funcionalidades

### Cards de informação
- [x] Preço atual (BTC/USD)
- [x] Variação 24h (percentual + valor absoluto, verde/vermelho)
- [x] Volume 24h formatado (B/M)
- [x] Máximo e Mínimo das últimas 24h

### Gráficos
- [x] Gráfico semanal (últimas 168 horas, intervalo 1h)
- [x] Gráfico anual (últimos 365 dias, intervalo 1d)
- [x] Gráfico de período personalizado (Flatpickr + botão Buscar)

### UX
- [x] Tema escuro com acento laranja Bitcoin (#F7931A)
- [x] Layout responsivo via CSS Grid (sem media queries complexas)
- [x] Spinner de loading em cada seção
- [x] Mensagens de erro em português
- [x] Atualização automática dos cards a cada 30 segundos
- [x] Horário da última atualização no header
- [x] Validação de datas (ordem, intervalo mínimo de 2 dias)

### Erros tratados
- [x] Sem conexão com a internet
- [x] API fora do ar (HTTP 5xx)
- [x] Nenhum dado no período selecionado
- [x] Data fim ≤ data início
- [x] Intervalo menor que 2 dias

## Como testar
1. Abrir `index.html` no Chrome ou Edge (duplo clique)
2. Cards carregam em < 3s com valores reais
3. Gráfico semanal mostra 7 dias com eixo de hora
4. Gráfico anual mostra 365 dias
5. Selecionar datas → clicar Buscar → gráfico personalizado aparece
6. Testar datas inválidas → mensagem de erro em português
7. Reduzir janela → layout se adapta sem scroll horizontal
8. Desligar WiFi e recarregar → erro de conexão aparece
