# HyperNutry — contexto para o Claude Code

Leia antes de mexer: `ARQUITETURA.md` (código e design system) e `BENCHMARK.md` (insumo de produto, não é tela do app).

## Quem é o usuário
- Marcelo (GitHub: MarceloNeco), **não é desenvolvedor**, fala português. Instruções sempre passo a passo, nível iniciante.
- **Regra zero** (diretrizes SolverONE): antes de aplicar diretriz global ainda não implementada aqui, listar e confirmar com ele. Nada em silêncio.
- Sem anúncios. **Nunca** segredo/token no repositório (é público).
- Entrega: **branch + Pull Request**; ele revisa e clica em Merge (decisão de 03/Out/2026).
- Zip, quando pedido: `HYPERNUTRY vX.Y.Z dd-Mmm-aaaa HHhMMm.zip`, arquivos soltos na raiz.

## Produto
- PWA de nutrição fácil: "sem passar fome", **Saciedade Raiz** (nunca "mounjaro raiz": sem alegação de medicamento).
- **Parte A · 🧮 Calcular e cozinhar** (sem cadastro, sem LGPD): calculadora, cardápio, receitas, despensa, compras, rótulo (função principal do scanner, v0.5.0: foto dos ingredientes → farol 🟢🟡🔴 de ultraprocessado e aditivos; o código de barras é atalho), modo cozinheiro, vídeos e organização da cozinha.
- **Parte B · 🩺 Meu acompanhamento 🔒** (exige aceite LGPD): diário, fome/saciedade e humor, medidas, metas, foto do prato, laudo de bioimpedância.
- Segurança: números ocultos para menor de 18, histórico de transtorno alimentar ou gestação. Sem antes/depois, sem promessa de resultado, sem streaks.

## Decisões do blueprint mobile (03/Out/2026)
- Sem sequência de dias; conquistas sem balança celebram o que aconteceu, sem zerar.
- Foto do prato usa a IA da chave da pessoa (nuvem), com aviso claro. Selo "lido no aparelho" só em rótulo, código de barras e laudo.
- Barra de baixo: 📷 fixa no centro + até 4 favoritos configuráveis.
- Topo no padrão SolverONE (☰ · nome · PT · ❓ 🔍 ⚙ 🏠); saudação vai no primeiro cartão do Início.

## Escopo da v0.3 (em entregas separadas) — concluído em 03/Out/2026
1. Base visual (v0.2.1) ✔ 2. Inícios A/B com anéis e faixa de tolerância, carrossel por aparelho, escala de fome (v0.2.2) ✔ 3. Câmera: código de barras (Open Food Facts), OCR hospedado, laudo InBody, foto do prato (v0.2.3 ✔; reconhecimento do prato por IA depende do cofre de IA da entrega 6) 4. Modo cozinheiro (v0.2.4 ✔) 5. Medidas e conquistas sem balança (v0.2.5 ✔) 6. Diretrizes SolverONE: módulo comum instalado (v0.3.0 ✔) com cofre de IA e rede; reconhecimento do prato por IA ligado.

## v0.4.0 (09/Out/2026)
- 🏪 Produtos do mercado: análise de aditivos, catálogo com favoritos e marcas favoritas, glossário, offline com atualização online. Administração dos aditivos: RootifyONE → Conteúdo dos apps → HyperNutry → Aditivos (publica `conteudo/hypernutry/aditivos.json`).

## Diretrizes SolverONE ainda NÃO aplicadas (regra zero: confirmar com ele antes)
- 🔐 Cifrar dados de saúde no aparelho (AES-GCM com senha/PIN) — a diretriz pede "dado sensível cifrado sempre"; hoje é localStorage simples. **Prioridade.**
- 👤 Conta e login (apelido + e-mail + senha, biometria), sessão que não cai no F5, voltar ao mesmo lugar após entrar.
- 📴 "Usar sem internet" nas Configurações (salvar no aparelho, criar atalho, passo no wizard).
- 📬 Inbox de recados (recados.json do RootifyONE) e notificações/lembretes.
- 🗂️ Arquivos master do RootifyONE (`fonteCentral`: versão mínima, termos versionados).
- 🗓️ Novidades consolidadas por dia em Configurações (seção recolhida).
- ♿ Ler a tela em voz alta (TTS), falar em vez de digitar (STT), botões ± nos campos de valor.
- 🧩 Faixa do topo do módulo (PT|EN + ✨ chat de IA) e Assist ONE (central de ajuda).
- 📱 Quadro de compatibilidade do aparelho; vários arquivos de uma vez (laudos/PDF); telemetria com consentimento.
- ▮▯▮ Código de barras no iPhone (leitor hospedado, ex.: ZXing), hoje só digitando o número.

## A cada release
Subir a versão em `js/core.js` (`HN.version`), `sw.js` (`V`), `versoes.json` (data e hora de Brasília). Testar em 390×844 e 320 px (sem rolagem lateral), claro e escuro, e abrir `TESTE-hypernutry.html`.


---

# SolverONE — regras do projeto para o Claude Code

Antes de qualquer alteração neste repositório, leia e siga **inteira** a diretriz geral da plataforma em
`.claude/skills/diretrizes-gerais-apps/SKILL.md` (ela também é carregada como skill `diretrizes-gerais-apps`).

Resumo do que nunca pode ser esquecido (o detalhe está na diretriz):

- **Regra zero**: antes de implementar no app um requisito da diretriz que ainda não existe aqui, liste o que
  falta e confirme com o dono. Não crie repositórios nem publique (push/Pages) sem permissão explícita.
- **Segurança**: nenhuma senha, chave de API, token ou segredo entra no código, no repositório, no chat ou em
  arquivo. Chaves de IA ficam só no cofre do navegador da pessoa. Se uma chave aparecer no chat, peça para revogar.
- **Idioma** (dono, 14/Nov/2026): textos para o usuário em **PT (Brasil), EN (EUA) e ES (Espanha)**, tradução
  humanizada; **um seletor só em todo lugar**, bandeira + sigla (🇧🇷 PT · 🇺🇸 EN · 🇪🇸 ES), componente do módulo comum,
  nunca toggle ou dropdown próprio; ES só aparece num app quando ele está 100 % traduzido (até lá, PT|EN). Detalhe na
  diretriz, "Idioma e datas". Instruções para o dono em português, passo a passo, como para iniciante (ele não é
  desenvolvedor).
- **Entrega**: um `.zip` por app, nome `<NOME APP> <VERSAO> <dd-Mmm-aaaa> <HHhMMm>.zip`, arquivos soltos na
  raiz; atualizar `versoes.json`, a versão no código, o `sw.js` e `ARQUITETURA.md`/`PENDENCIAS.md`.
- **Trabalho demorado** (foto, OCR, IA, importação, áudio) roda no módulo `Fundo`: nunca morre ao sair da tela,
  Wake Lock, aviso antes de fechar, pílula de andamento, resultado entregue onde a pessoa estiver.
- **Feedback dos usuários**: pergunta do dia, 💬 em toda tela e no AssistONE, tudo estruturado no RootifyONE.

## Aviso do dono (13/Nov/2026): Definition of done com 12 pontos — vale até sair a diretriz nova

A Definition of done da plataforma passa a ter 12 pontos: manual e orientações, AssistONE, Novidades da versão, termos,
comunicações e e-mails, RootifyONE, ArchONE, EaglePlanONE (roadmap), retrocompatibilidade, segurança e LGPD, qualidade
verificável e registro. Vai nascer também uma teia de integrações entre os apps, o RootifyONE, o ArchONE e o EaglePlanONE
(eventos e comandos com aprovação). Quando a diretriz nova sair, siga-a.

- **Aplicabilidade:** cada ponto vale quando for aplicável ao estágio atual deste app (com ou sem banco, só no GitHub, site
  aberto sem login). NÃO crie login, não migre para banco e não crie integração por causa deste aviso. O que não se aplica
  hoje: diga "não aplicável hoje" e o motivo em uma linha. Quando o app ganhar login, banco ou integração nova, já nasce
  cumprindo os pontos que passaram a valer.
- **Em cada entrega**, o resumo diz o que o RootifyONE, o ArchONE ou o EaglePlanONE precisariam saber (integração nova ou
  removida, recurso novo, item do roadmap concluído).
- **Nada de integração nova sem a regra zero.**

## AssistONE: quem cuida (decisão do dono, 26/Nov/2026)

- O **AssistONE** (personagem, balão, tour, busca, passo a passo e "Perguntar ao assistente") é desenvolvido, melhorado e
  controlado pela **conta nova do Claude, conversa ASSISTONE**. Registrado na `01-PONTE-GERAL`
  (Drive "0-Orchestration": índice, "Quem escreve onde" e "Pedidos e conflitos").
- O **master** mora no repositório privado **`MarceloNeco/assist-one`**: `balao/assistone.js` (o balão), `balao/visual/` (o
  visual novo: personagem, menu, conversa, cores, fontes), `servidor/` (cópia sem segredos do leitor da fila e do Hermes da
  VPS) e os testes. O **visual novo**, aprovado no Claude Design em 26/Nov/2026, é o padrão para todos os apps; a
  especificação está em `assist-one/docs/desenho-pacote/ESPECIFICACAO.md`.
- São da conversa ASSISTONE, além do master: as cópias nos apps (`assistone.js` e a pasta `assistone/`, sempre idênticas ao
  master; **nunca editar a cópia**); no MoneyTRIO, o objeto `AssistOne` do `index.html` e `modulos/assist-hermes.js`; no
  `solverone-app`, a fila e as funções `assist_*` e `admin_assist_*` (SQL 2026-11-26b a 26g) e o medidor de uso de IA
  (`ia_consumo` / `admin_ia_uso`); no RootifyONE, a tela Atendimento → AssistONE (`rootify-assistone-adm.js`); na VPS, o
  leitor da fila e o Hermes (com a conversa HOSTINGER).
- **Qualquer sessão desta conta que precise mexer num desses itens pede antes na Ponte**, em "Pedidos e conflitos", para a
  ASSISTONE, e **não mexe sozinha**.
- Continua igual: os interruptores e as regras por app, plano, conta e família ficam no **RootifyONE**, e o AssistONE obedece a
  eles; a **diretriz master** continua com a conversa de diretrizes (conta antiga).
- **Toda IA da plataforma mede tokens e custo no porteiro `solverone-ia`** (decisão D-A17, 26/Nov/2026); nenhum app fala
  direto com provedor de IA.
- **Conhecimento do app no `assistone.json` da raiz (contrato 1, `assist-one/docs/specs/pacote-assistone-v1.md`); Base de
  conhecimento no EaglePlanONE** (dono, 01/Dez/2026). O AssistONE não guarda conhecimento de app; nenhum app faz AssistONE
  próprio; Definição de pronto, ponto 2: a entrega só está pronta se o `assistone.json` passa no validador do AssistONE.
  "Dar uma opinião" e "Abrir um chamado" ficam fora do balão até existirem de verdade. Detalhe na diretriz geral do
  `rootify-one`, seção "AssistONE", bloco "O pacote do AssistONE".
