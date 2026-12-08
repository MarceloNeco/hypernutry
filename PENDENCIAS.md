# HyperNutry — pendências (lista oficial e viva)

Lista do que ainda falta neste repositório. Item novo entra no fim, com o próximo número (números não mudam nem são
reaproveitados). Criada em 08/Dez/2026, na rodada única de varredura do código (decisão do dono, 08/Dez/2026, registrada em
`rootify-one/docs/PENDENCIAS-DO-DONO.md`, D25). A varredura só anota diferenças em relação à diretriz geral
(`rootify-one/diretrizes/DIRETRIZES-GERAIS.md`, "Definição de pronto", ponto 7); nada foi consertado.

**Situações:** 🟡 aberta · 🔵 em andamento · ⏸ aguardando decisão do dono · ✅ feita (com a versão)

| # | Pendência | Origem | Situação |
|---|---|---|---|
| 1 | Cópias dos masters do `rootify-one` desatualizadas: `diretrizes.js` 1.11.0 (master 1.15.0), `janela.js` 1.0.1 (1.0.2), `cofre.js` 1.4.0 (1.6.1) e `recursos.js` sem versão (1.1.0). Atualizar copiando sem alterar e conferindo com `cmp`. | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 2 | Sem `arquitetura.json` (manifesto do ArchONE): quando ele for criado, os endereços de fora listados abaixo entram nele e as diferenças são conferidas de novo. Endereços de fora chamados pelo app (fora os do módulo comum): `api.anthropic.com`, `api.openai.com`, `api.mistral.ai` e `generativelanguage.googleapis.com` (reconhecer o prato pela foto, `js/ia-visao.js`, com a chave do cofre comum `DGO.ia` — conforme a diretriz); `world.openfoodfacts.org` (código de barras, `js/v-scan.js`); `cdn.jsdelivr.net` (OCR, `js/ocr.js`). | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 3 | OCR vem de CDN (`cdn.jsdelivr.net` em `js/ocr.js`): a diretriz pede OCR hospedado no próprio site. | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 4 | `teste/janelas.js` lê `dgo:global:chaves-ia` direto do `localStorage`: com o `cofre.js` 1.6.1 as chaves ficam cifradas e esse teste deixa de valer; ajustar junto com a atualização das cópias. | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 5 | Sem cabeçalho de segurança `Content-Security-Policy` no `index.html`. | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
