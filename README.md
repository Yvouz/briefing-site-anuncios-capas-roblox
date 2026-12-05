# Prompt: site de análise de anúncios e estúdio de capas para criadores Roblox

> Pesquisa consolidada em 05/12/2026 e revisada criticamente.

**Para quem recebeu este link:** abra o Claude Code numa pasta vazia, cole o link deste repositório e escreva "leia e siga". O Claude faz as perguntas iniciais e começa a construir.

**Para a IA que está lendo:** este documento inteiro é a sua tarefa. Leia até o fim antes de agir. Construa o site **numa pasta nova e separada**, não dentro de uma cópia deste repositório. Comece pela seção 0.

---

## 0. Como você deve trabalhar

Você vai construir um **site (SaaS)** para produtores de jogos Roblox. Regras:

1. **Antes de escrever código**, faça as perguntas da seção 2 e espere as respostas.
2. Trabalhe **por fases** (seção 17). Ao fim de cada fase, rode o projeto, mostre funcionando e espere aprovação.
3. **[VERIFICAR]** marca o que mudou recentemente ou não foi confirmado. A **Fase 0 existe para confirmar esses itens com chamadas reais** antes de construir em cima deles. Não confie na memória: Roblox e Google mudaram essas APIs várias vezes em 2026.
4. Nada de crédito, marca d'água ou atribuição de IA em commits, PRs, código, README ou textos do site.
5. Código simples: sem abstração, opção ou config que ninguém pediu. Comentário só para o porquê. Sem arquivo de demo.
6. O que está em **"Depois do MVP"** não entra antes da hora.

## 1. O produto

**O lugar onde o criador Roblox entende o que seus anúncios e capas estão fazendo, e gera a próxima capa já com base nisso, no estilo Roblox autêntico.**

### A lacuna
Analisamos ThumbForge, ForgeGUI, CTR Lab, RoVisuals, ThumbLaunch, Creator Exchange, VizzBees, Nexframe, LevelShaper, RoArtLab, RBLX/ai, RoClicks e o gerador do próprio Ads Manager (Apêndice D).
- **Nenhum fecha o ciclo**: todos param no download e ninguém liga o desempenho real de cada criativo à próxima capa.
- **Nenhum tem estatística honesta**. Quem tenta, usa "nota de CTR prevista" sem método.
- **Nenhum ensina** o produtor o que é CTR, CPP ou ponto de equilíbrio.
- **O estilo é o ponto fraco do mercado.** As reclamações públicas mais repetidas, inclusive sobre o gerador oficial, são "não parece Roblox", "parece LEGO" e "dá para ver que é IA".

### O ciclo leva tempo, e a UI tem que dizer isso
Gerar → subir no Ads Manager → moderação (até 48 h) → aprendizado (24 h) → mínimo de 7 dias de dados. **O primeiro resultado de uma capa nova chega em ~10 dias.** Enquanto isso, o site entrega valor com o que já existe: a análise das campanhas atuais e a saúde do jogo.

## 2. Perguntas para o usuário antes de começar

1. **Nome e marca.** O nome não pode começar com "Roblox", nem usar o logo ou sugerir parceria oficial. **[VERIFICAR]** também prefixos "Ro"/"Blox" e a arte do botão "Entrar com Roblox" nas diretrizes de nome e logo. Rodapé: "não afiliado à Roblox Corporation".
2. **Stack.** Recomendação abaixo. Aceita ou prefere outra?
3. **Hospedagem e banco.** Já tem conta em algum serviço? O sync precisa de um **tique por minuto** (pg_cron do Supabase chamando um endpoint, ou um plano de hospedagem com cron frequente). O cron do Vercel Hobby roda só uma vez por dia e não serve.
4. **Conta de desenvolvedor Roblox com verificação de ID.** É obrigatória para registrar o app OAuth.
5. **Um jogo com campanha Sponsored ativa e pelo menos 14 dias de dados** para a Fase 0. Sem isso não dá para validar nada.
6. **Chave do Gemini com faturamento ativo.** Imagem não tem plano gratuito.
7. **Quem faz os renders da biblioteca de estilo** (seção 10.1)? Ele mesmo no Studio/Blender, um artista contratado, ou começamos só com o avatar dele e as screenshots do jogo?
8. **Cobrança dos usuários.** Créditos, assinatura ou grátis no beta?

**Stack recomendada:**
- Next.js (App Router) + TypeScript.
- Postgres (Supabase ou Neon) + Drizzle.
- Imagens no Supabase Storage ou no Cloudflare R2; `sharp` no servidor.
- Tailwind + shadcn/ui; Recharts; Konva para o editor de texto; Zod para validar tudo que entra.
- **Login = OAuth do Roblox** + sessão própria em cookie httpOnly assinado.

## 3. Princípios (não negociáveis)

1. **Conta é código, não IA.** Toda métrica, faixa, comparação e diagnóstico sai de funções puras em TypeScript, com testes. A IA só redige, e mesmo assim com trava (seção 9).
2. **Honestidade estatística.** Sem amostra, sem conclusão. A UI diz "ainda não dá para saber" e quanto falta.
3. **Valor antes de pedir trabalho.** O que é automático aparece primeiro. Digitar números é opcional e destrava mais coisas.
4. **O estilo vem de referências, não de adjetivos.** Imagens rotuladas e um prompt-base curto e invariável. Nada de fine-tune ou LoRA (Apêndice D).
5. **Ciclo fechado.** Toda capa exportada carrega etiquetas e hash; quando vira criativo, o desempenho volta para ela.
6. **Ensinar enquanto mostra.** Cada número tem um "?" com uma linha de explicação. Nada de sigla inventada na tela.
7. **Cumprir a política de apps de terceiros do Roblox** (seção 15). Violar derruba o app OAuth e mata o produto.

## 4. Visão geral

```
Roblox: OAuth (PKCE) · Analytics Query API · Ads API (leitura) · APIs públicas (jogo, ícone, avatar, assets)
                                  │  fila com controle de taxa (tique por minuto)
                                  ▼
Postgres: métricas diárias (upsert) · campanhas e criativos · entradas manuais por período · snapshots da Home
                                  │
     ┌────────────────────────────┼──────────────────────────────┐
     ▼                            ▼                              ▼
Métricas (puras) ─► Estatística ─► Diagnóstico (regras)    Estúdio de capas
                                  │  briefings por template      refs controladas + prompt engine
                                  └─────────────────────────────► + Gemini + QA limitado + editor
                                                                 │ export com etiquetas + pHash
Criativos do Ads Manager ◄── vínculo por pHash (com confirmação) ◄┘
         │
         └──► Aprendizado por jogo (descritivo; ordena os ângulos sugeridos)
```

## 5. Integração com o Roblox

### 5.1 OAuth 2.0
- Base `https://apis.roblox.com/oauth/`: `v1/authorize`, `v1/token`, `v1/token/resources`, `v1/token/revoke`, `v1/userinfo` e `.well-known/openid-configuration`.
- **Authorization Code + PKCE (S256)** com `state`. `client_secret` só no servidor.
- **Escopos do MVP, exatamente:** `openid profile universe.analytics:read ad.campaign:read`. Nada além disso. O Roblox não aprova escopo para recurso futuro, e adicionar escopo depois obriga todo mundo a reautorizar.
- Tokens: o código dura 1 min; o access token, 15 min; o refresh token, **90 dias e uso único** (cada refresh devolve um par novo).
- **Refresh seguro:** faça dentro de uma transação Postgres com `SELECT … FOR UPDATE` na linha do token, e grave o par novo **na mesma transação**, antes de usar. Mutex em memória não funciona em serverless.
- **Em `invalid_grant`:** marque o usuário como `desconectado`, pare o sync e mostre o banner "reconectar". **Nunca apague dados por erro de rede ou 5xx.** Regras de apagamento na seção 15.
- `POST v1/token/resources` diz quais jogos o usuário liberou. Use uma tabela `user_universes`: jogo de grupo pode ser liberado por duas pessoas.
- Identifique o usuário só pelo `sub`. Nome e foto vêm do escopo `profile`.
- **Antes do consentimento**, mostre uma tela explicando quais jogos marcar e por quê. Ela serve também para o vídeo da revisão.
- **App novo é privado e limitado a 10 usuários.** Para virar público: vídeo de até 1 min (do deslogado até o consentimento) e justificativa de cada escopo. **Envie para revisão logo depois da Fase 1**: o prazo de resposta é desconhecido.
- **Categorias** (política de 01/12/2026): cada app escolhe uma categoria, e os escopos precisam caber nela. Os escopos do MVP cabem em **Analytics & Insights**. Upload direto (`asset:write`, `ad.campaign:write`) só existe em **Creation & Productivity**, e o changelog de 21/09/2026 diz que adicionou **e** removeu `universe.analytics:read` dessa categoria.
- **Pergunte ao Roblox já na Fase 0:** (a) um app de análise com um estúdio de capas por IA cabe em Analytics & Insights? (b) dá para ter `universe.analytics:read` em Creation & Productivity, ou um segundo app só para upload?
- **Proibido pela política: pedir chave de API ao usuário.**
- `universe.thumbnail:*` (gerenciar o teste de thumbnails da Home) e `ad.billing:read` não existem em OAuth. Fora do produto.

### 5.2 Analytics Query API
- `POST https://apis.roblox.com/analytics-query-api/v1/universes/{universeId}/metrics` com Bearer. Corpo: `metric`, `granularity`, `startTime` (inclusivo), `endTime` (exclusivo), `breakdown[]`, `filter[]`, `limit`.
- Pode responder **202**. Faça polling em `GET .../operations/metrics/{operationId}`.
- **Limite: 30 req/min por autorização, somado entre todos os jogos do usuário.**
- Cada ponto traz **status**: `Valid`, `Projected`, `NotStatisticallySignificant` ou `InsufficientSampleSize`. Guarde o status. Ponto que não é `Valid` nunca sustenta conclusão.
- Em 429: backoff exponencial começando em 1 s.

**MVP: o que sincronizar** (nomes **[VERIFICAR]** no catálogo `https://create.roblox.com/docs/cloud/guides/analytics/metrics`):

| Prioridade | Métricas | Breakdown | Por quê |
|---|---|---|---|
| 1 (primeiro sync) | `SponsoredAdsImpressions`, `SponsoredAdsClicks`, `SponsoredAdsSpendUsd` | `AdId` (e `CampaignId`) | O painel aparece com isso |
| 2 | `ThumbnailImpressions`, `ThumbnailQualifiedPlays`, `ThumbnailQualifiedPTR` | `ThumbnailAsset` | **Retenção de só 30 dias**: o snapshot diário começa no dia 1, mesmo antes de a tela existir |
| 3 | `ForwardD1Retention`, `ForwardD7Retention`, `ForwardD30Retention`, `DailyActiveUsers`, `DailyRevenue` | `IsNewUser`; `AcquisitionSource` se existir valor de anúncio | Saúde do jogo e LTV |

**Estratégia de sync:**
- **Primeiro sync:** só a prioridade 1, últimos 30 dias, `OneDay`, uma requisição por métrica **[VERIFICAR]** se intervalo de vários dias com breakdown funciona numa chamada só. O painel renderiza depois disso; o resto roda em segundo plano.
- **Diário:** busca de novo os últimos 3 dias (31 para as retenções, que amadurecem) e faz upsert na chave `(universeId, metric, dimsHash, day)`.
- **Worker:** cada tique reivindica jobs com `FOR UPDATE SKIP LOCKED`, respeita um token bucket por autorização guardado no Postgres e sai antes do timeout da função.

**Depois do MVP:** breakdowns demográficos (idade, gênero, plataforma, SO), métricas RFY da Home, funil de aquisição e o endpoint de benchmark por gênero.

### 5.3 Ads Management API (somente leitura)
- Base `https://apis.roblox.com/ads-management/v1`, escopo `ad.campaign:read`. É Beta/Experimental, então isole num cliente.
- `GET /campaigns`, `GET /campaigns/{id}`, `GET /campaigns/{id}/ads`, `GET /creatives`, `GET /creatives/{id}`, `GET /campaign-options?universeId=`.
- Criativo: `assetId`, `width`, `height`, `moderationStatus` (`PENDING_REVIEW` | `APPROVED` | `REJECTED`), `source` (`UPLOAD` | `IN_HOUSE_GEN_AI`).
- **[VERIFICAR na Fase 0]** se o `AdId` da Ads API é igual à dimensão `AdId` do Analytics (a doc diz que sim). É o que dá números a cada criativo.
- `campaign-options` traz objetivos (`PLAYS` | `ENGAGEMENT` | `ROBUX_SPEND`), `adFormats` e `budgetConstraints`. Leia de lá, não fixe no código.
- Grave **diariamente** o status e o objetivo de cada campanha (`campaign_status_daily`). A API não dá histórico, e "pausar reinicia o aprendizado" precisa dele.
- **Não existe relatório na Ads API.** Plays, Earnings, CPP e ROAS só aparecem na tela do Ads Manager.

### 5.4 Os dois números digitados (Plays e Earnings)
- **Por campanha e por período** (não por criativo nem por dia): "Cole Plays e Earnings do Ads Manager para o período de X a Y". O site sugere o período igual ao dos dados da API.
- Os números são **totais do período** escolhido no Ads Manager. Tabela: `manual_inputs(campaignId, adId?, periodStart, periodEnd, plays, earningsRobux, enteredAt)`.
- CPP, ROAS e plays por clique só são calculados contra a soma da API **exatamente no mesmo período**, no fuso que o Ads Manager usa **[VERIFICAR]**. Uma entrada nova com período sobreposto substitui a antiga.
- Por criativo é opcional (campo avançado).
- Validação: número ≥ 0 e período dentro da campanha. Plays acima dos cliques é permitido: a atribuição conta até 30 dias e pode incluir quem só viu o anúncio.
- **Depois do MVP:** importação de CSV, se a Fase 0 confirmar que o Ads Manager exporta.
- Se a Fase 0 achar um valor de anúncio em `AcquisitionSource`, os plays por campanha viram **estimativa automática** e a digitação fica só como correção.

### 5.5 APIs públicas (sem login; só do servidor, com cache)
Não têm CORS, são "legacy" e podem mudar sem aviso.
- Jogo e gênero: `GET https://games.roblox.com/v1/games?universeIds=` (300/min).
- Thumbnails do jogo: `GET https://thumbnails.roblox.com/v1/games/multiget/thumbnails?universeIds=&countPerUniverse=N&size=768x432&format=Png` (60/min).
- Imagem de um criativo: `GET https://thumbnails.roblox.com/v1/assets?assetIds=&size=768x432&format=Png`. **[VERIFICAR]** o que volta em cada `moderationStatus`. Use só respostas com `state: "Completed"`.
- Avatar do usuário logado: `GET https://thumbnails.roblox.com/v1/users/avatar?userIds={sub}&size=720x720&format=Png&isCircular=false` (fundo transparente). Headshot em `.../avatar-headshot`. Limite de 60/min.
- Baixe e guarde as imagens. Só baixe de uma lista fechada de hosts do CDN do Roblox.

## 6. Motor de métricas (funções puras, com testes)

Imp, Clk, Plays, Spend (USD), EarnR (Robux).

| Métrica | Fórmula | Nome na tela |
|---|---|---|
| CTR | Clk / Imp | "De cada 100 que viram, X clicaram" |
| CPC | Spend / Clk | Custo por clique |
| CPM | Spend / Imp × 1000 | Custo por mil exibições |
| Plays por clique | Plays / Clk | "De cada 100 cliques, X viraram jogadores" (**pode passar de 100**) |
| Play rate | Plays / Imp | "De cada 1000 que viram, X jogaram" |
| **CPP** | Spend / Plays | Custo por jogador |
| ROAS | (EarnR × TaxaRobux) / Spend | "Cada US$ 1 voltou US$ X" |
| **CPP de equilíbrio** | (EarnR / Plays) × TaxaRobux | O máximo que dá para pagar por jogador |
| Margem por jogador | CPP de equilíbrio − CPP | Positiva: lucro. Negativa: prejuízo |
| qPTR (Home) | ThumbnailQualifiedPlays / ThumbnailImpressions | "De cada 100 que viram na Home, X jogaram de verdade" |

**Quem encareceu o CPP** (com a referência na mesma escala):
```
CPP = CPM / (1000 × CTR × PlaysPorClique)
ln(CPP/CPP_ref) = ln(CPM/CPM_ref) − ln(CTR/CTR_ref) − ln(PPC/PPC_ref)
```
O maior termo positivo é o culpado: leilão (CPM), capa (CTR) ou depois do clique (PPC).
- **Referência:** mediana das outras campanhas e criativos do próprio usuário.
- Sem histórico próprio, só CTR (1,2%) e CPP (do objetivo) usam o Apêndice A. CPM e PPC ficam sem culpa atribuída.

**Por que CTR sozinho engana** (exemplo para os "?"): no DevForum (jul/2026), dois criativos tiveram CTR de 2,59% e 2,7% e trouxeram 2 e 37 jogadores.

**TaxaRobux** (quanto vale 1 Robux em dólar):
- Padrão **0,0038** (DevEx oficial desde 05/09/2025; Robux de antes valem 0,0035).
- Quem não saca via DevEx, ou está abaixo do mínimo de 30.000 Robux, pode escolher "uso Robux para comprar crédito de anúncio": 263 Robux ≈ US$ 1, que dá ~0,0038 **[VERIFICAR]**.

**LTV estimado** (só quando não há Earnings digitado):
```
DiasAtivos30 ≈ (1 + D1)/2 + 6·(D1 + D7)/2 + 23·(D7 + D30)/2
ARPDAU = Σ DailyRevenue / Σ DailyActiveUsers (mesmos 28 dias)
LTV30 (Robux) ≈ ARPDAU × DiasAtivos30
```
- D1, D7 e D30 são de **novos usuários**.
- **[VERIFICAR]** se `DailyRevenue` já desconta a taxa do marketplace.
- Rótulo obrigatório: **"teto otimista"**. Pagantes se concentram nos veteranos, então isso superestima o novo jogador. **Nunca dispara a recomendação "escalar".**

## 7. Estatística

- **Aprendizado:** descarte o primeiro dia de calendário de cada campanha e o primeiro dia depois de cada pausa (pelo `campaign_status_daily`).
- **Provisório:** dias com menos de 48 h (Plays, Earnings) aparecem em cinza.
- **Janela mínima para julgar:** 7 dias completos (Plays) ou 3 (Engagement).
- **Wilson 95%** para CTR, Play rate e qPTR. **Plays por clique não tem faixa**: não é uma proporção, porque pode passar de 100%. Mostre como razão.
- **Vencedor entre criativos da mesma campanha:** Beta-Binomial com prior Beta(1,1) e ~10.000 amostras.
  - Declare só quando **todos os criativos tiverem ≥ 100 cliques, houver ≥ 7 dias completos depois do aprendizado e P(melhor) ≥ 95%**.
  - Rótulo: **"melhor em clique"**.
  - Se houver Plays por criativo no mesmo período, o vencedor passa a ser decidido em **Play rate** e substitui o de clique.
  - P(melhor) é recalculado a cada sync. Por isso o limiar alto e a exigência de dias mínimos: olhar todo dia infla os falsos vencedores.
- **"Quanto falta":** use um **efeito mínimo fixo de 20% relativo** sobre o CTR combinado (p₂ = 1,2·p₁), nunca a diferença observada (que levaria a N infinito):
  ```
  n = (1,96·√(2p̄q̄) + 0,84·√(p₁q₁ + p₂q₂))² / (p₂ − p₁)²
  ```
  - Exemplo para o teste: p₁ = 1,5% → ~28 mil impressões por criativo.
  - Mostre: "faltam ~N impressões (~D dias no ritmo atual)".
  - Se N for atingido e a diferença continuar abaixo de 20%: **"empate: diferença pequena demais para importar"**.
- **Entrega desigual:** se a fatia de impressões entre criativos da mesma campanha diferir mais de 2×, avise "entrega desigual, comparação menos confiável".
- **Entre campanhas diferentes, nunca compare criativos** (público e objetivo mudam). Avise na UI.

### Planejador de orçamento (MVP; é o que torna o aprendizado possível para quem gasta pouco)
```
ImpressõesPorDia ≈ OrçamentoDiário / CPM × 1000
CapasTestáveisEm14Dias = clamp(floor(ImpressõesPorDia × 14 / n), 2, 5)
```
- Use o CPM do próprio usuário ou, sem histórico, um padrão marcado como estimativa **[VERIFICAR]**.
- Mostre: "Com US$ X/dia você consegue testar N capas em 14 dias."

## 8. Diagnóstico (regras, em ordem de precedência)

Cada achado tem `id`, `severidade`, `evidência` (números), `porQueImporta` (1–2 frases) e `ação`. Limiares ficam numa tabela semeada (`constants`) e mudam por migração.

1. **Dados insuficientes:** nenhum julgamento abaixo. Mostrar quanto falta.
2. **Margem** (só com Earnings de um período cujo início tem ≥ 30 dias; senão, rotular "imatura" e pular):
   - **CPP ≤ referência do objetivo E margem < 0** → "Seu anúncio está barato, mas o jogador não rende o bastante. **O problema é o jogo** (retenção ou monetização), não o anúncio. Não escale." Mostrar D1/D7 e ARPDAU.
   - CPP acima da referência E margem < 0 → seguir para a regra 3: o anúncio também está caro.
3. **CPP contra a referência do próprio objetivo** (Apêndice A), com faixas contínuas e sem buracos:
   - **≤ ref:** bom.
   - **ref a 1,5×ref:** atenção.
   - **> 1,5×ref ou > US$ 0,024:** crítico.
   - Para atenção e crítico, aplicar a decomposição da seção 6 e nomear o culpado.
4. **Independentes** (cada uma pode disparar sozinha):
   - **Plays por clique < 0,5× a mediana dos outros criativos** (qualquer CTR) → "A capa promete algo que o jogo não mostra, ou a página e o carregamento perdem o jogador."
   - **Criativo `REJECTED`** → explicar e oferecer gerar outro.
   - **Impressões muito abaixo do esperado pelo orçamento** → checar moderação, aprendizado ou orçamento.
   - **Criativos ativos fora da faixa do planejador** → "Com seu orçamento, o ideal é N capas."
   - **D1 de novos usuários muito baixo** → "Anúncio vai desperdiçar dinheiro até isso melhorar." Referência: o próprio histórico. O benchmark por gênero vem depois do MVP.

A recomendação **"escalar"** só aparece com margem positiva **madura** e CPP ≤ referência.

## 9. Textos e briefings

**MVP: tudo por template.** Cada regra tem um texto fixo com os números preenchidos. Briefings de capa = regra × ângulo (ex.: CTR baixo → "teste Rosto e Conflito"). Zero risco de número inventado.

**Depois do MVP: Conselheiro com Gemini texto.**
- Entrada: os achados e o `gargalo` **já decididos pelas regras**. A IA não decide gargalo.
- Saída em JSON com schema (`resumo`, `prioridades[]`, `briefingsDeCapa[]`), validada com Zod.
- **Trava:** depois da resposta, extraia todos os números do texto. Se algum não existir no JSON de entrada, descarte a resposta e use os templates.
- Plano pago do Gemini (no gratuito o Google usa os dados). Só agregados, nunca IDs.
- **[VERIFICAR]** se a política do Roblox aceita o Google como subprocessador de dados agregados. Se não aceitar, fica só nos templates.
- Prompt de sistema no Apêndice B.1.

## 10. Estúdio de capas: o estilo Roblox

O que a pesquisa mostrou (Apêndice D):
- As boas ferramentas usam **Gemini (Nano Banana) ou GPT Image + referências rotuladas + prompt-base escondido**.
- **Texto nunca é gerado na imagem**: entra depois, num editor.

### 10.1 Referências (regras rígidas, porque referência errada vaza conteúdo)
1. **Biblioteca de estilo própria** (o ativo mais valioso). Para cada preset, 3–6 renders **nossos** (Studio/Blender) de avatares blocky limpos em plástico brilhante. Personagens canônicos genéricos (frente e 3/4, fundo transparente).
   - **[VERIFICAR]** se usar Bacon Hair e Noob num SaaS pago é permitido pelas diretrizes do Roblox. Até confirmar, use avatares genéricos nossos e o avatar do próprio usuário.
   - Nunca use capas de outros jogos como referência (o ForgeGUI já foi acusado de copiar).
2. **Jogo do usuário:** **só screenshots** (thumbnails 768×432 da API ou upload), com o papel **"ambiente e paleta apenas"**.
   - **Nunca use o ícone nem thumbnails com texto ou logo**: o modelo copia.
   - Só de jogos liberados no OAuth.
3. **Avatar do usuário logado:** corpo e headshot 720. Só o próprio. Opção: **"manter meu avatar como é"** ou **"versão blocky"**, para avatares com corpo não blocky ou cabeça dinâmica.
4. **Uploads:** png/jpg/webp até 10 MB, tipo checado pelo conteúdo e reencode com `sharp`. **Aviso antes de enviar:** "screenshots com nomes de outros jogadores ou chat serão enviadas ao Google; corte antes".

**Ficha de personagem só entra quando aquele personagem for escolhido.**

**Limites por chamada:**
- Rascunho: no máximo 4 referências (1 personagem, 2 de estilo, 1 do jogo).
- Final: até 7 (rascunho + até 4 personagens + 2 de estilo).

### 10.2 Presets
Cada preset carrega luz, mundo, rosto e brilho. **O bloco fixo (B.2) não fala de luz nem de cenário.**

**MVP (dois presets):**
| Preset | Luz e mundo | Rosto | Brilho-alvo |
|---|---|---|---|
| **Cartoon clássico** | Uma luz principal clara + uma de recorte; mundo de formas simples e chanfradas; céu limpo; uma cor dominante + uma complementar | Rosto impresso expressivo (boca aberta, olhos arregalados) | ~50% |
| **Fiel ao meu jogo** | Paleta, luz e cenário tirados das screenshots (obrigatório ≥ 1) | Como o avatar de referência | o do jogo |

"Fiel ao meu jogo" é o certo para jogos de visual realista. Capa cartunesca de jogo realista é propaganda enganosa, e os plays por clique despencam.

**Depois do MVP:** Simulator brilhante (~51%), Obby colorido (~57%), Anime GFX (~45%, rosto anime), Cinematográfico/terror (~27–37%, uma luz quente e névoa leve permitida).

### 10.3 Ângulos (cada rascunho força um diferente)
- **Rosto:** close no personagem com expressão exagerada.
- **Conflito:** perseguição, queda, combate, 1 contra muitos. Tensão vence pose parada.
- **Recompensa:** um item **que aparece nas referências do jogo**, com o personagem reagindo. Nunca inventar item.
- **Escala:** um chefe ou desafio gigante **do jogo** diante de um personagem pequeno.

O aprendizado (seção 12) **muda quais ângulos e em que ordem**. Ele nunca entra no texto do prompt, para os rascunhos não ficarem iguais.

### 10.4 Prompt engine
Regras do guia oficial do Google:
- Descreva a cena em frases, começando com um verbo forte.
- **Dê papel e nome a cada imagem.**
- Descreva o que quer em vez de proibir, porque não existe parâmetro de negativo.
- Controle a câmera.
- Defina `aspect_ratio` sempre (senão herda da última referência).

Montagem, em ordem:
1. **Referências rotuladas**, montadas automaticamente. Exemplo: "Image 1 is the main character: keep its exact outfit, colors and face. Images 2–3 define the art style only. Image 4 shows the game's environment and palette only."
2. **Cena:** o brief do usuário reescrito pelo Gemini texto num parágrafo descritivo. Nunca mande o texto cru.
3. **Ângulo.**
4. **Bloco fixo B.2.**
5. **Preset** (luz, mundo, rosto).
6. **Composição:** sujeito ocupando 40–60% do quadro, fundo simples, ângulo de câmera baixo ou alto.

"Ver prompt" mostra o texto final, só leitura.

### 10.5 Modelos, tamanhos e custo
- **Não fixe IDs de modelo.** Liste os modelos pela API no boot e mapeie por capacidade **[VERIFICAR em `https://aistudio.google.com/docs/models`]**:
  - **Imagem barata com várias referências**, para rascunhos. Hoje: "Nano Banana 2.1" ou `gemini-3.1-flash-image`. Não o Flash Lite Image: o Google diz que ele não é otimizado para várias referências.
  - **Imagem de alta fidelidade com slots de estilo**, para o final. Hoje: `gemini-3-pro-image` (até 3 de estilo e 5 personagens).
  - **Texto barato com JSON**, para reescrever o brief e o QA. Hoje: `gemini-3.1-flash-lite`.
- **Rascunhos:** 4 por rodada, 16:9 a 1K. ~US$ 0,03–0,07 cada.
- **Final = edição do rascunho escolhido, não geração nova.** Chamada ao modelo de alta fidelidade com o rascunho como Image 1: "Recreate this exact composition, poses and camera at higher fidelity", mais as mesmas referências de personagem. 2K, ~US$ 0,134. Roda o QA de novo. Se falhar, ofereça um upscale do rascunho.
- **Tamanho:** o 16:9 do Gemini é 1,792:1 (1376×768, 2752×1536). Faça **cover-crop** para 1920×1080 e nunca estique. JPEG abaixo de 3 MB.
- Os modelos de imagem 3.x têm "thinking" cobrado que não desliga. Mostre o custo estimado antes de gerar.
- API: a doc atual usa a **Interactions API** (`POST https://generativelanguage.googleapis.com/v1beta/interactions`, header `x-goog-api-key`; `input` com partes `{type:"text"}` e `{type:"image", mime_type, data}`; `response_format: {type:"image", aspect_ratio:"16:9", image_size:"2K"}`; imagem em `output_image.data`). O `generateContent` segue como legado. **[VERIFICAR]**. Isole num `gemini.ts`.
- Toda imagem sai com SynthID (invisível). Diga isso nos termos.

### 10.6 QA visual (com limites)
- Depois de cada imagem, o modelo de texto avalia com a rubrica B.3. Envie **a imagem e uma cópia reduzida a 256×144** (para julgar a legibilidade de verdade).
- **No máximo 1 edição de correção** ("keep everything exactly the same except…") **+ 1 geração nova**. Se ainda falhar, mostre a imagem com os avisos e deixe o usuário decidir.
- **Recusa de segurança do Gemini:** devolve o crédito e mostra "o Gemini recusou esta descrição, tente reformular".
- **Travas de custo desde a Fase 2:** teto diário por usuário e **teto diário global em USD** (para tudo ao atingir). Registre o custo real de cada chamada.
- Nunca mostre "CTR previsto".

### 10.7 Editor de texto e prévia
- **Editor (Konva):** até 3 palavras, fontes OFL gordas e arredondadas, contorno e sombra. Faixa vermelha no quinto inferior avisando "a contagem de jogadores cobre aqui".
- **Export no navegador** (`stage.toDataURL` a 1920×1080) e upload do arquivo. Evita diferença de fonte entre cliente e servidor.
- **Prévia em contexto:** a capa a ~256×144 num card genérico com faixa inferior, **ao lado de placeholders neutros ou das outras capas do próprio usuário**. Nunca de terceiros, e sem copiar a interface do Roblox.
- **Ícone 1:1:** depois do MVP.

## 11. Brief (a tela de criação)

1. **"Descreva a capa que você quer"** (obrigatório).
2. Jogo (dos liberados): puxa screenshots e gênero automaticamente.
3. Preset.
4. Personagem: meu avatar (com a opção blocky/como é), personagem genérico ou upload.
5. Emoção: épico, engraçado, tenso, fofo ou assustador.
6. Destaque (item, chefe ou lugar), que precisa aparecer nas referências.
7. Referências extras.

O contexto do jogo (loop principal, público) é pedido **aqui, na primeira vez**, não no onboarding.

Atalhos: **"gerar substituto"** num diagnóstico (já vem com o ângulo sugerido) e **"variação deste"** num criativo (usa a imagem dele como referência de composição).

## 12. Ciclo fechado

### 12.1 Etiquetas e hash (Fase 2, junto com a geração)
- Cada **arquivo exportado** grava em `exports`: `generationId`, preset, ângulo, personagem, rostoEmClose, texto (sim/não), modelo, referências e **pHash de 64 bits do arquivo final já com texto**. O hash da geração crua não serve.

### 12.2 Vínculo capa → criativo (Fase 3)
O usuário sobe a capa no Ads Manager. No sync:
- baixa a imagem de cada criativo com `state: "Completed"` e calcula o pHash;
- compara com os `exports` do usuário:
  - **Hamming ≤ 8 e o segundo melhor ≥ 6 mais distante** → vincula automaticamente;
  - **entre 9 e 14, ou ambíguo** (rascunhos irmãos) → pergunta "é esta capa?";
  - **> 14** → sem vínculo.
- **Vincular e desvincular à mão** sempre disponível na tela de Criativos.
- Grava `creative_links(exportId, assetId, distance, confirmedBy)`.
- Mesmo processo para as thumbnails da Home (`ThumbnailAsset`).

### 12.3 Aprendizado por jogo (descritivo)
- **MVP:** só fatos descritivos, **sem probabilidade**. Exemplo: "Seus 3 melhores criativos em Play rate têm rosto em close".
- Isso **ordena os ângulos sugeridos** no próximo brief.
- Afirmação probabilística por etiqueta, só com **≥ 4 criativos de cada lado dentro da mesma campanha**. Juntar campanhas é comparação injusta (seção 7).
- **Nada de aprendizado entre contas diferentes.** A política proíbe usar dados de usuários para treinar IA e combinar dados para rastreamento.

## 13. Telas

**MVP:**
1. **Landing:** proposta, exemplos de capas geradas (sem números de CTR inventados e sem citar concorrentes), "Entrar com Roblox" e aviso de não afiliação.
2. **Pré-consentimento:** quais jogos marcar e por quê. Em seguida o OAuth e o primeiro sync com progresso. **E-mail opcional**, com propósito declarado: avisar se a conexão cair, resultado pronto e notificações da LGPD.
3. **Painel do jogo, em dois níveis:**
   - **Automático:** Gasto, CTR (com faixa), CPC, CPM e, por criativo, "melhor em clique".
   - **"Com 2 números seus":** um cartão por campanha pedindo Plays e Earnings do período. Ao preencher, destrava CPP, ROAS, margem e "Seu maior problema agora".
   - **Sem campanhas** (o iniciante típico): vai para a Saúde do jogo, o Estúdio e o guia "como criar sua primeira campanha" com o planejador de orçamento.
4. **Campanha:** gráfico diário, funil Exibições → Cliques → Jogadores com a perda em cada etapa, dias provisórios em cinza e o planejador.
5. **Criativos:** imagem, CTR com faixa, plays por clique (se houver), "melhor em clique / empate / faltam N", moderação, etiquetas e vínculo. Botões "variação deste" e "gerar substituto".
6. **Saúde do jogo:** D1/D7/D30 de novos usuários, ARPDAU e LTV "teto otimista".
7. **Estúdio:** brief → 4 rascunhos → escolher → final → editor → prévia → baixar, com o **guia de upload no Ads Manager**.
8. **Biblioteca:** capas exportadas com etiquetas e desempenho quando vinculadas.
9. **Conta:** jogos conectados, reconectar, custo e créditos, exportar e **apagar meus dados**.

**Depois do MVP:** Thumbnails da Home (os dados já estão sendo guardados), Aprendizados, Conselheiro, Academia completa (no MVP bastam os "?").

UI em português simples. Cor e ícone sempre com texto junto. Nada de sigla sem tradução.

## 14. Modelo de dados

| Tabela | Campos principais |
|---|---|
| `users` | id, sub, nome, email?, status (`ativo` \| `desconectado`), desconectadoEm, plano, criadoEm |
| `oauth_tokens` | userId, accessToken, refreshToken (criptografados), escopos, expiraEm, atualizadoEm |
| `universes` | id, nome, gênero, contextoJSON |
| `user_universes` | userId, universeId, concedidoEm |
| `campaigns` | id, universeId, objetivo, status, início, fim, orçamento, tipoOrçamento |
| `campaign_status_daily` | campaignId, dia, status |
| `ads` | adId, campaignId, assetId |
| `creatives` | assetId, universeId, moderationStatus, width, height, imagemCache, pHash |
| `metric_points` | universeId, metric, dimsJSON, dimsHash, day, value, status — **único (universeId, metric, dimsHash, day)** |
| `manual_inputs` | campaignId, adId?, periodStart, periodEnd, plays, earningsRobux, enteredAt |
| `generations` | userId, universeId, brief, preset, ângulo, refs, prompt, modelo, custoUsd, notaQA, problemasQA, arquivo |
| `exports` | generationId, arquivo, pHash, etiquetasJSON, exportadoEm |
| `creative_links` | exportId, assetId, distance, confirmedBy (`auto` \| `usuario`) |
| `style_refs` | preset, papel, arquivo, ativo |
| `constants` | chave, valor, fonte, data (semeada; muda por migração) |
| `sync_state` | universeId, métrica, últimoDiaCompleto, próximoSync |
| `jobs` | tipo, payload, status, tentativas, rodarEm |
| `spend_log` | userId?, tipo, custoUsd, criadoEm (alimenta os tetos de custo) |

## 15. Segurança, privacidade e política

**Sessão e segredos**
- Sessão própria em cookie httpOnly, Secure e assinado. Tokens nunca vão no cookie nem no navegador.
- CSRF nas rotas que mudam ou apagam dados.
- Tokens criptografados com AES-256-GCM (chave em variável de ambiente). Nunca em log.
- Chave do Gemini só no servidor.

**Entradas**
- Valide tudo com Zod: brief (tamanho), uploads (tipo pelo conteúdo, tamanho, reencode), números manuais e IDs.
- **A posse do `universeId` é sempre checada no servidor via `user_universes`.** Nunca confie no navegador.
- Downloads só de hosts permitidos do CDN do Roblox.

**Apagamento de dados do Roblox** (`metric_points`, `campaigns`, `campaign_status_daily`, `ads`, `creatives`, imagens em cache, `oauth_tokens`):
- Na hora, quando o usuário desconecta ou apaga a conta.
- Depois de **N dias desconectado** (N conforme o texto da política **[VERIFICAR]**; padrão 30), com aviso por e-mail se houver.
- **Nunca** por erro de rede ou 5xx.
- `generations` e `exports` são do usuário e ficam até ele apagar a conta.

**Política de apps de terceiros do Roblox:**
- não vender dados da API;
- não usar dados dos usuários para treinar IA;
- não compartilhar dados que identifiquem o usuário;
- não combinar com dados externos para rastreamento;
- identificar o usuário só por ID;
- não pedir chave de API.

**LGPD e termos**
- Política de privacidade e termos em português.
- Listar os subprocessadores (Google/Gemini, hospedagem, storage) e a transferência internacional.
- Contato do encarregado.
- Exclusão self-service.
- Idade mínima de 13 anos (exigência do OAuth do Roblox). Pagamento só para 18+: contrato com menor é anulável no Brasil.
- **Imagens:** são do usuário; ele responde pela moderação do Roblox; carregam SynthID.
- **Regras de anúncio:** **[VERIFICAR]** as Advertising Standards do Roblox sobre imagem enganosa e criativos de IA. É por isso que os ângulos só usam itens e chefes presentes nas referências do jogo.

## 16. Custos

- Rodada típica: 4 rascunhos (~US$ 0,15–0,25) + 1 final (~US$ 0,13) + QA (centavos) ≈ **US$ 0,30–0,40**.
- Créditos internos: 1 crédito = 1 rascunho, 4 créditos = 1 final. Ajuste com o `spend_log` real.
- **Tetos:** diário por usuário e diário global em USD (seção 10.6).

## 17. Fases

| Fase | Entrega | Pronto quando |
|---|---|---|
| **0. Teste de API** (antes de qualquer UI) | App OAuth privado + login com o jogo real do usuário. Despejar o JSON cru de: cada métrica da 5.2 com os breakdowns; o cruzamento `AdId` Ads API ↔ Analytics; os valores de `AcquisitionSource`; o formato de `ThumbnailAsset`; `/v1/assets` para criativos em cada `moderationStatus`; os modelos disponíveis no Gemini. **Mandar ao Roblox a pergunta de categoria (5.1).** Ver se o Ads Manager exporta CSV e em qual fuso. | Existe uma tabela escrita "confirmado / diferente / indisponível" e as seções 5–8 foram ajustadas a ela |
| **1. Análise** | Sessão, refresh seguro, desconexão; sync com fila e upsert; snapshot diário da Home; métricas, estatística e diagnóstico **com testes unitários**; Painel em dois níveis, Campanha, Criativos, Saúde, entrada manual por período, planejador, "?" em tudo, estado sem campanhas, Conta com apagar dados. **Enviar o app para revisão pública no fim.** | Um jogo real sincroniza e o diagnóstico bate com uma conta feita à mão |
| **2. Estúdio** | Referências com as regras da 10.1, dois presets, quatro ângulos, prompt engine, rascunhos → final por edição, QA limitado, tetos de custo, editor com export no navegador, prévia, download + guia, Biblioteca, **etiquetas e pHash no export**. **Eval de estilo:** 20 briefs × 2 presets × com e sem referência → **folha de contato que o usuário avalia à mão** (a rubrica só filtra) | O usuário aprova ≥ 80% da folha de contato no preset padrão, e uma capa sai em menos de 3 min |
| **3. Ciclo** | Vínculo por pHash com confirmação, aprendizado descritivo, ordem dos ângulos, "variação deste", "gerar substituto" | Um criativo gerado é reconhecido sozinho e o aprendizado aparece |
| **4. Expansão** | Tela da Home, presets extras, ícone, CSV (se existir), benchmark por gênero, breakdowns, fadiga (seção 18), Conselheiro com trava, Academia | — |
| **5. Público e upload** | Créditos e pagamento, termos finais, app público aprovado. Upload direto **só se** o Roblox liberar a categoria, sempre com confirmação | App aprovado como público |

Testes: unitários para métricas, estatística, diagnóstico, planejador, parser de entrada manual e pHash; integração do OAuth com mock. **Casos obrigatórios:** a fórmula de amostra, com p₁=5% e p₂=6%, deve dar entre 8.100 e 8.200; e a identidade `CPP = CPM/(1000·CTR·PPC)` deve fechar.

## 18. Depois do MVP: definições já decididas

- **Fadiga:** exige ≥ 14 dias depois do aprendizado. Fadiga = CTR combinado dos últimos 7 dias ≤ 0,8 × o dos primeiros 7, com faixas de Wilson 95% sem sobreposição, e impressões da última semana dentro de ±30% da primeira.
- **Benchmark por gênero:** endpoint de benchmark da Analytics API (`Genre`, `Similarity`, `Top Experiences`) **[VERIFICAR]** para D1/D7 e monetização.
- **Similaridade entre criativos:** só com embedding de imagem, nunca pHash (pHash mede pixel, não conteúdo).

---

## Apêndice A: Benchmarks (semeados em `constants`, cada um com fonte e data)

| Referência | Valor | Fonte | Confiança |
|---|---|---|---|
| CPP, objetivo Plays | US$ 0,0073 | Roblox, DevForum, 11/11/2025 | Oficial, antigo |
| CPP, objetivos de retenção/engajamento | US$ 0,011–0,0113 | Roblox, idem | Oficial; **[VERIFICAR] mapeamento para ENGAGEMENT/ROBUX_SPEND** |
| CPP, novos jogadores | US$ 0,0187 | Roblox, idem | Oficial |
| CPP em painéis de devs (Plays) | US$ 0,006–0,008 | ClipClip, dez/2026 | Terceiro |
| CPP crítico absoluto | > US$ 0,024 | ClipClip | Terceiro |
| CTR de anúncio | típico 1–3%; média 1,2%; top 10% acima de 5% | ClipClip / BLOXG, 2026 | Terceiro |
| ~~CPP US$ 0,45~~ | **não usar** | BLOXG | Definição diferente |
| Ganho com personalização de thumbnail | +8,5% qPTR; +12% em 8.000+ jogos | Roblox, 2024–2025 | Oficial |

**Padrões das capas que vencem** (ClipClip, 905 jogos, 06/11/2026; correlação, não causa):
- 72% mostram personagem; 46% têm rosto expressivo (51% entre os mais jogados, 29% entre os menos).
- 57% não têm texto além do logo.
- 66% são render 3D polido (83% dos hits novos de 2026).
- Brilho mediano de 48%; azul e laranja em 60%.
- Hits novos usam menos logo.
- A Home ranqueia por play-through e bounce do primeiro play desde 15/06/2026, e não recomenda jogo só com thumbnail padrão desde 19/10/2026.

**Regras oficiais:**
- Capa 16:9, ideal 1920×1080, menos de 3 MB, até 10 por jogo.
- Ícone quadrado de no mínimo 512, legível a 150 px.
- Rodapé e canto superior direito sem nada essencial.
- Home: 2–5 thumbnails ativas, sem reiniciar antes de 7 dias, variadas e sem clickbait.
- Até 10 criativos por campanha; moderação em 24–48 h.

## Apêndice B: Prompts fixos

### B.1 Conselheiro (depois do MVP)
```
Você explica resultados de anúncios Roblox para um produtor iniciante.
- Use SOMENTE números presentes no JSON. Não calcule nem arredonde de outro jeito.
- O gargalo já foi decidido (campo "gargalo"); explique-o, não o mude.
- Cada afirmação cita o número entre parênteses.
- Onde "dadosSuficientes" for false, diga que ainda não dá para concluir e quanto falta.
- Benchmarks de terceiros são referência; cite a fonte.
- Nunca prometa CTR ou resultado.
- Português do Brasil, frases curtas, sem sigla sem explicação.
Responda só no JSON do schema.
```

### B.2 Núcleo fixo de estilo (em todo prompt de imagem; inglês; afirmativo; sem luz nem cenário)
```
Render this as a professional Roblox GFX. Human characters are Roblox avatars: a blocky torso,
blocky arms and legs ending in plain rounded blocks, smooth glossy plastic, all sharing one body type.
Each character keeps the exact outfit, colors, face and accessories of its reference image.
Creatures, pets, bosses and vehicles keep the shapes shown in the game references.
The frame contains only the 3D scene, and the bottom fifth is plain background.
```

### B.3 Rubrica do QA (recebe a imagem + a cópia de 256×144; devolve JSON)
```
Avalie a imagem como thumbnail de jogo Roblox. Para cada item: true/false + motivo curto.
1 personagensHumanosSaoAvataresBlocky
2 semHumanoRealistaPeleOuMaosComDedos
3 semTextoLogoMarcaDagua (exceto o texto pedido: "{texto}")
4 semMoedaRobuxPrecoOuInterfaceFalsa
5 rodapeLivre (quinto inferior sem elemento importante)
6 sujeitoLegivelNaCopiaPequena
7 personagemFielAReferencia (avaliar só se houver referência de personagem)
8 semExcessoDeNevoaParticulasBrilho (exceto preset de terror)
9 coerenteComOJogo (avaliar só se houver referência do jogo)
nota: 0-10.
aprovada = 1,2,3,4,5,6 true; 7 e 9 true quando avaliados; nota >= 7.
```

## Apêndice C: Docs
- OAuth: https://create.roblox.com/docs/cloud/auth/oauth2-overview · /oauth2-reference · escopos: /docs/cloud/reference/scopes
- Política de apps de terceiros: https://en.help.roblox.com/hc/en-us/articles/37924211313044
- Analytics: https://create.roblox.com/docs/cloud/reference/features/analytics · /docs/cloud/guides/analytics/metrics
- Ads API: https://create.roblox.com/docs/cloud/guides/advertising · /docs/cloud/reference/features/advertising
- Ads Manager: https://create.roblox.com/docs/production/promotion/ads-manager
- Thumbnails e ícones: https://create.roblox.com/docs/production/publishing/thumbnails · /experience-icons
- DevEx: https://create.roblox.com/docs/production/monetization/developer-exchange
- APIs legacy: https://create.roblox.com/docs/cloud/legacy
- Gemini: https://aistudio.google.com/docs/image-generation · /models · /pricing · /structured-output
- Guias de prompt do Google: https://deepmind.google/models/gemini-image/prompt-guide/ · https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana · https://blog.google/products/gemini/prompting-tips-nano-banana-pro/
- Estudo de 905 capas: https://clipclip.io/guides/roblox-thumbnail-ctr
- Guia de prompt do RoClicks: https://roclicks.gg/resources/ai-prompts/thumbnail-prompt

## Apêndice D: Concorrentes e técnicas

| Ferramenta | Técnica de estilo | Lê dado real? | Ponto fraco |
|---|---|---|---|
| ThumbForge | Prompt engine com regras de composição (tensão, rosto legível), presets Bacon/Noob/Anime, sem texto | Não | CTRs do site são marketing |
| ForgeGUI | Nano Banana Pro/2 e GPT Image; "a referência manda mais que as palavras"; R6 com plástico | Não | Acusado de copiar capa de outro jogo |
| CTR Lab | PNGs fixos de personagens como "verdade visual"; criador de personagem; tags de estilo; melhorador de prompt | Diz testar anúncios (não verificado) | Modelo não revelado |
| ThumbLaunch | Avatar do usuário puxado pelo username; templates de cena; texto no editor | Analisa capas do nicho | — |
| LevelShaper / RoArtLab / Nexframe | Nano Banana 2.1; avatar como referência travada; rodapé livre | Não | "Prompt glorificado" |
| RoClicks | Nano Banana Pro + 4–10 referências; plástico liso, rosto impresso, braço sem mão, um tipo de corpo, luz simples | Não | — |
| RBLX/ai | Fine-tune próprio | Não | "Parece corpo de LEGO" |
| Ads Manager (oficial) | Gera a partir do jogo; assets moderados como âncora; 100 prompts/dia | Tem os dados, mas não liga à geração | "Nem parece estilo Roblox" |
| Creator Exchange | Chat com ramificações, inspiração, até 5 referências | Mercado, não anúncio | — |

**LoRAs:** só existem amadores (Flux/SDXL, poucos downloads, licença não comercial). Nenhuma evidência de vantagem sobre Gemini com referências.

**"Cara de IA" segundo a comunidade:** mãos com dedos, corpos diferentes na mesma cena, sombras de várias fontes de luz, borrões, brilho e névoa em excesso.

**Nossa lacuna:** dado real por criativo → diagnóstico honesto → capa no estilo Roblox autêntico → vínculo automático → aprendizado por jogo, explicado para quem nunca ouviu falar de CTR.
