# FOREX INTELLIGENCE V6 — Netlify

**Plataforma de pesquisa experimental, não ferramenta de execução de ordens.**

## O que está realmente implementado
- Página inicial SOMENTE com eventos econômicos reais, sem dados simulados.
- API Netlify Functions para calendário: se `TE_API_KEY` existir, tenta consultar Trading Economics; sem chave, tenta o **calendário oficial BLS (.ics)** para eventos americanos com data e hora.
- Cada evento abre uma página de análise isolada, com metodologia própria (juros, inflação, emprego, PIB, varejo, PMI), pares de moedas, horizontes, riscos e situação da evidência.
- Cotação de referência diária pelo **Banco Central Europeu** via API oficial sem chave. Isso NÃO é cotação intraday executável.
- Séries macroeconômicas dos EUA via BLS API v1 sem chave. Valores atuais (podem ter revisões) e não representações *point-in-time*.
- Sem sinais artificiais quando resultado/consenso não existem; sem taxas históricas de acerto inventadas.

## Como publicar no Netlify (Git é recomendado)

### Passo 1 — Faça upload do projeto
Acesse https://app.netlify.com/ e entre em **Add new project > Import an existing project**. Suba estes arquivos para um repositório GitHub privado e selecione-o no Netlify. Mantenha:
- Publish directory: `public`
- Functions directory: `netlify/functions` (detectado do `netlify.toml`)
- Build command: vazio

A opção **deploy manual por arrastar a pasta `public` não publica as Netlify Functions** e não ativará as APIs. Use Git ou Netlify CLI para fazer deploy do projeto inteiro.

### Passo 2 — Teste sem chave
No link criado pelo Netlify, confira o calendário BLS e abra um evento. Se BLS bloquear requisições do ambiente Netlify, a interface deve exibir erro, sem fabricar eventos. A API do BCE também pode ficar temporariamente indisponível.

### Passo 3 — Habilite calendário global quando tiver acesso
Solicite uma chave no portal oficial: https://tradingeconomics.com/api e confira os custos/licenciamento.
No painel Netlify > Project configuration > Environment variables, crie **TE_API_KEY** com escopo **Functions**. Nunca insira a chave no HTML, em commit do Git ou no chat. Faça um novo deploy depois da alteração.

### Passo 4 — Validação
- Abra `https://SEU-SITE.netlify.app/.netlify/functions/calendar` (deverá retornar JSON com `events`, `source` e `issues`).
- Abra `https://SEU-SITE.netlify.app/.netlify/functions/quotes?base=EUR&quote=USD` para verificar a taxa diária.
- Abra `https://SEU-SITE.netlify.app/.netlify/functions/macro?indicator=inflacao` para verificar série americana.
- Confira dados, fuso horário e atribuições. Não opere somente com base no dashboard.

## Limitações importantes
- Não foi publicado automaticamente; URL `.netlify.app` é criada na sua conta após deploy.
- Fonte BLS fornece agenda de publicações dos EUA, não o calendário global nem consensos. Pode apresentar bloqueio de rede do host; não há garantia de disponibilidade.
- Sem chave Trading Economics não há consenso da maioria dos eventos, portanto a conclusão é AGUARDAR.
- A comparação de fundamentos entre moedas e o backtest de 2 anos são planejados, **ainda não calculados**. A API ECB fornece apenas fixings diários, insuficientes para medir 5min/15min/1h.
- O sistema não faz operações nem afirma probabilidades de acerto.
- Nenhum segredo de API está incluído nos arquivos.

## Desenvolvimento local
Instale Node.js 20+, depois `npm install -g netlify-cli`, execute `netlify dev` na raiz do projeto para testar funções. Abrir `public/index.html` como `file://` NÃO ativará funções; a interface avisará da falha.

## Fontes
- TE docs: https://docs.tradingeconomics.com/economic_calendar/snapshot/
- BLS calendário: https://www.bls.gov/schedule/news_release/bls.ics
- BLS API: https://www.bls.gov/developers/api_signature_v1.htm
- BCE API: https://data.ecb.europa.eu/help/api/data-examples
- Netlify: https://docs.netlify.com/build/functions/get-started/
