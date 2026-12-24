# rtexd — roteiro direto de reel no jeito do Nei

[![Mapa dos vídeos INEMA](guia/assets/banner.jpg)](https://inematds.github.io/rtexd/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O rtexd é uma skill de **roteiro**, não um motor de vídeo. Ele recebe um tema ou uma opinião do Nei e escreve a fala de um reel que um leigo entende de primeira, seguindo uma lógica em três tempos:

1. **A novidade**: o que foi lançado e o que permite fazer (quem nunca ouviu falar entende antes da crítica).
2. **O problema concreto**: por que parece atraente, a virada e a consequência na vida de quem assiste (causa → efeito).
3. **A saída prática**: o que a pessoa pode fazer e um próximo passo, fechando com a posição ou a pergunta.

Nasceu em 29/11/2026, de uma crítica do Nei: um roteiro sobre os apps do Claude virou lista técnica. A crítica, a fala original e o texto aprovado estão em [references/estilo-nei.md](references/estilo-nei.md). As regras estão em [SKILL.md](SKILL.md).

Este repositório também guarda o **mapa dos sistemas de vídeo do INEMA**: o que cada um faz, as etapas e onde entram as revisões (abaixo).

## 📖 Guia de uso

Guia completo (o mapa dos 8 sistemas, com o fluxo animado de cada um e as conferências): **https://inematds.github.io/rtexd/guia/**

🎬 Vídeo: entra no guia quando o explicativo for publicado.

## Como começar

Abra o Claude Code ou o Codex numa pasta sua e cole:

> Leia o repositório https://github.com/inematds/rtexd (o README, o SKILL.md e a pasta references). Depois me pergunte que vídeo eu quero fazer, o que eu tenho na mão (ideia, opinião, link, projeto, vídeo de referência) e se quero um vídeo por vez ou todo dia. Me diga, em linguagem simples, qual dos oito sistemas do mapa serve, quais etapas ele tem e quais conferências o vídeo vai atravessar. Se eu quiser só a fala, escreva agora seguindo o SKILL.md do rtexd: a novidade, o problema concreto na minha vida e a saída prática, separando opinião de fato. Não instale nem mude nada no meu computador antes do meu sim.

Onde baixar: não há instalador. O repositório é https://github.com/inematds/rtexd.

## Quanto custa

O guia, o mapa e o rtexd são gratuitos. Para escrever a fala, você precisa da assinatura do Claude ou do ChatGPT, e o uso gasta o limite do plano. Vídeo é opcional: seis dos oito sistemas usam o HeyGen, pago à parte. Confira os preços nos sites oficiais.

- **🧠 IA:** Lê o mapa, indica o sistema, escreve a fala, confere os fatos e revisa a clareza. Tudo isso gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** O rtexd não traz programa: são só textos com regras. Baixar a pasta e ler o guia não gasta IA.
- **🔌 Serviço externo:** O rtexd não chama nenhuma. Se você quiser vídeo com avatar, o HeyGen é um serviço externo e gasta crédito.

## O que vem no kit

Este kit serve para escolher qual dos oito sistemas de vídeo do INEMA combina com a sua ideia e escrever a fala de um vídeo curto que um leigo entende de primeira. Para isso, você recebe:

**O que a sua IA usa para indicar o sistema e escrever**

- **[Mapa dos oito sistemas de vídeo](README.md)**: mostra o que entra e o que sai de cada sistema, as etapas e as conferências; a sua IA lê e indica qual serve ao seu vídeo.
- **[Receita da fala](SKILL.md)**: orienta a IA a contar a novidade, o problema na vida da pessoa e a saída prática, em tom de conversa.
- **[Regras de conferência](SKILL.md)**: manda separar opinião de fato, buscar fonte oficial e revisar a clareza; o que falta confirmar vira pendência.

**O que vem junto**

- **[Exemplo real de estilo](references/estilo-nei.md)**: mostra um texto criticado, a fala original e a versão aceita, com aviso do que corrigir antes de publicar.
- **[Orientação para virar vídeo](SKILL.md)**: explica como levar a fala a outro sistema de vídeo, sem mudar o texto à força; o kit não monta o vídeo.

---

## Instalação técnica

- Pré-requisito: Claude Code ou Codex. O rtexd é só texto (`SKILL.md` + `references/`), sem dependências.
- Instalar como skill no Claude Code: `git clone https://github.com/inematds/rtexd ~/projetos/rtexd && ln -s ~/projetos/rtexd ~/.claude/skills/rtexd`.
- Usar: `/rtexd <tema>`.
- Teste: não há suíte; a conferência é a revisão de clareza e a factual descritas no `SKILL.md`.

## Onde fica e como é carregado

- Projeto: `~/projetos/rtexd` (repo `inematds/rtexd`). A pasta inteira é a skill (`SKILL.md` na raiz).
- Claude Code: `~/.claude/skills/rtexd` → link para esta pasta.
- Bot v3: `~/projetos/openpcbotv3/skills/rtexd` → link para esta pasta. O catálogo aceita links desde o v3 3.44.25. Uma mudança aqui só aparece no bot depois que o serviço reiniciar.

## O processo, do início ao fim

🧠 = sessão com o Nei · ⚙️ = script · 🤖 = `claude -p`

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Pedido | `/rtexd <tema>` no Claude Code, ou `use a skill rtexd: <tema>` no v3 | 🧠 |
| 2 | Leitura | O agente lê `SKILL.md` e `references/estilo-nei.md` | 🧠 |
| 3 | Fala | Escreve a fala: novidade → problema concreto → saída prática → posição ou pergunta | 🧠 |
| 4 | Checagem factual | Separa opinião de fato. Preço, plano e funcionamento offline são conferidos em fonte oficial, e o que faltar vira pendência | 🧠 |
| 5 | Revisão de clareza | A pessoa precisa conseguir responder: o que foi lançado, qual é o problema para mim, o que eu faço | 🧠 |
| 6 | Entrega | Roteiro em `~/projetos/output/rtexd-<tema>/roteiro.txt`. O rtexd para aqui se o pedido for só texto | 🧠 |
| 7 | Vídeo (opcional) | A fala entra num motor que já existe: explicavideos v2 (padrão), ou r7ex/rtex quando o formato pedido for esse | 🧠 ⚙️ |

---

# Mapa dos sistemas de vídeo do INEMA

## Os oito, lado a lado

| Sistema | O que é | Entrada | Saída | Avatar | Quem dispara |
|---|---|---|---|---|---|
| **rtexd** | Só o roteiro: novidade → problema → saída | Tema ou opinião | Texto da fala | Nenhum (o vídeo sai de outro motor) | Nei |
| **r7ex** | Reel viral em 7 etapas de gatilho, acabamento de telejornal | Tese forte | 9:16, 40–50 s | Nei real (HeyGen) | Nei (sessão ou `/r7ex` no inemaccbot) |
| **rtex** | Reel de "N peças": gancho, prova, problema, os passos do método, ressalva, máxima, pergunta de opinião | Tema com método | 9:16, 60–90 s | Nei real (HeyGen) | Nei (sessão ou `/rtex`) |
| **rtexjp** | O esqueleto do rtex, ilustrado em azul-marinho, local e grátis | Tema → `roteiro.json` | 9:16 | Nei ilustrado + voz local | Nei (sessão ou `/rtexjp`) |
| **refazvideo** | Refaz um vídeo de terceiro como explicativo seu, sem citar a fonte | Assunto + URL da referência | Explicativo com as telas da referência | Nei real (HeyGen) | Nei (sessão) |
| **explicavideos** | Vídeo explicativo de projeto, guia ou notícia, com material real e capítulos | Fonte, projeto ou link | 16:9 e/ou 9:16, inclusive longo | Nei real (HeyGen) | Nei (sessão ou `/explicavideo`) e o radar-oportunidades |
| **radar-viral** | 5 radares de nicho (finanças, saúde, direito, contabilidade, futebol): o que os maiores canais disseram, com fonte | Vídeos dos canais do nicho | 1 vídeo 9:16 por dia por nicho; 16:9 longo no fim de semana | Nei real (HeyGen); se falhar, foto + voz local | Timer, sozinho |
| **eventosextremos** | Alerta de clima em "sala de crise": mapa 3D com dados reais e fonte na tela | INMET, satélite, Open-Meteo, vídeos do dia | 9:16 curto (lives10 + Instagram/TikTok) | Nei real (HeyGen); se falhar, versão só mapa | Timer, 6 rodadas por dia |

Repositórios: [r7ex](https://github.com/inematds/r7ex) · [rtex](https://github.com/inematds/rtex) · [rtexjp](https://github.com/inematds/rtexjp) · [refazvideo](https://github.com/inematds/refazvideo) · [explicavideos](https://github.com/inematds/explicavideos) · radar-viral = [finviral](https://github.com/inematds/finviral), [saudeviral](https://github.com/inematds/saudeviral), [advviral](https://github.com/inematds/advviral), [contaviral](https://github.com/inematds/contaviral), [futviral](https://github.com/inematds/futviral) (o orquestrador `radar-viral` é local) · [eventosextremospub](https://github.com/inematds/eventosextremospub).

## O fluxo comum: 8 fases

Todos seguem as mesmas 8 fases. O que muda é a entrada, o formato e quais conferências cada um tem. O laço tracejado é a nova tentativa; toda tentativa tem limite.

```mermaid
flowchart TD
  E["1. A entrada<br/>tema, link, vídeo ou o relógio"] --> F["2. A fala<br/>pesquisa e roteiro"]
  F --> C["3. Conferências antes do gasto<br/>validador e crítico"]
  C -- "reprovou: corrige (até 3)" --> F
  C --> A["4. O avatar<br/>estúdio HeyGen ou voz local"]
  A --> V["5. A espera e o vigia<br/>timer a cada 5 min; continua"]
  V --> M["6. A montagem<br/>imagens, legenda, som, render"]
  M --> Q{"7. Passou na<br/>conferência final?"}
  Q -- "Não" --> R["Registra a falha<br/>corrige e monta de novo"]
  R -.-> M
  R -- "passou do limite" --> L["Para e avisa no Telegram (v3)<br/>(--retomar)"]
  Q -- "Sim" --> P["8. Fila do canal e redes<br/>YouTube, INEMA.FREE, Instagram/TikTok"]
  P --> H["Histórico e notas<br/>revisor-nota, FALHAS, lições"]
```

### Onde ficam as tentativas

| Fase | Quem tenta de novo | Quantas vezes | Passou do limite |
|---|---|---|---|
| 3 | Validador da ficha (`checar`) | até 3 correções | o pedido para no bot |
| 3 | Crítico (`producao/rodadas_critico.py`, `TETO_RODADAS = 3`) | até 3 rodadas | segue a melhor versão sem bloqueio (`saida: sugestao`) ou para |
| 5 | Download do avatar (explicavideos, `bot/avatar.sh`) | 4, com 5 min entre elas | falha da fase `avatar` |
| 5 | Espera do avatar (r7ex, `TETO_AVATAR_H = 6`) | confere a cada 5 min | 6 h → `parado` + aviso no v3 |
| 5 | Vigia `continua` (`~/projetos/wifi/continua`) | 2 por passo; espera até 8 h | 🟥 FALHOU no v3 |
| 6 | Montagem (r7ex `producao.py`, `TENTATIVAS, ESPERA_S = 2, 600`) | 2, com 10 e 20 min | `parado` + aviso |
| 6 | Build estrito (explicavideos) | até 5 | falha da fase `visual` |
| 7 | Revisor que deu erro (r7ex) | até 3 | `parado`; reprovação para na hora |
| 7 | QA viral (explicavideos, `bot/entrega.sh`) | da 3ª em diante, nota ≥ 6 publica | publica e manda 🔵 ao v3 |
| 8 | Fila do canal (`fila/fila.py`, `MAX_TENTATIVAS = 2`) | 2 | item em `erro` |

No inemaccbot cada fase tem `max_tentativas: 1`: o bot não repete fases inteiras, as tentativas ficam dentro das etapas acima. `parado` só sai com `producao.py --retomar <pasta>`.

## Os dois bots

**inemaccbot** (`~/projetos/inemaccbot`): recebe `/r7ex`, `/rtex`, `/rtexjp`, `/explicavideo` e toca as fases do `flow.json` de cada repo.

```mermaid
flowchart TD
  T["Pedido no Telegram<br/>/r7ex, /rtex, /rtexjp, /explicavideo"] --> AU["Só chat autorizado<br/>(ALLOWED_CHAT_IDS)"]
  AU --> FL["Vira fluxo<br/>fases do flow.json, estado no SQLite"]
  FL --> FI["Fase ficha: claude -p<br/>roteiro, validador, crítico"]
  FI --> PR["Fase produção: timer<br/>avatar, espera, montagem, revisor"]
  PR --> Q{"Passou nas<br/>conferências?"}
  Q -- "Não" --> R["Tenta de novo<br/>dentro da etapa"]
  R -.-> FI
  R -- "limite" --> L["❌ falhou na fase X<br/>o fluxo para"]
  Q -- "Sim" --> EN["Vídeo no v3<br/>e fila do canal"]
  EN --> TE["Terminei no chat"]
  TE --> H["Histórico: revisor-nota,<br/>producao.log, banco"]
```

**openpcbotv3** (`~/projetos/openpcbotv3`, 3.44.25): conversa, recebe os vídeos prontos e os avisos de todos os sistemas.

```mermaid
flowchart TD
  M["Mensagem no Telegram<br/>(painel, HTTP ou cron)"] --> FQ["Fila da conversa<br/>cancela, junta ou separa"]
  FQ --> RO["Roteador (modelo local)<br/>direto ou agente"]
  RO --> MO["Motor e esforço<br/>config/agentes-ia.yaml"]
  MO --> AG["Agente: claude -p ou codex<br/>com skills"]
  AG --> Q{"Declarou<br/>RESULT?"}
  Q -- "Não" --> R["Repete 1 vez<br/>só se um hook barrou"]
  R -.-> AG
  R -- "limite" --> L["❌ Job falhou<br/>no chat"]
  Q -- "Sim" --> EN["Resposta no chat<br/>de origem"]
  EN --> H["Histórico e aprendizado<br/>memória e vault"]
```

O v3 não tem crítico nem revisor próprio: as conferências ficam nos sistemas de vídeo.

## As etapas de cada um

**rtexd** (7 passos): pedido → lê a skill → escreve a fala → checagem factual → revisão de clareza → entrega o texto → (se pedir vídeo) passa a fala a um motor.

**r7ex** (12 passos): pedido → pesquisa de fatos e de ganchos que funcionam no tema → ficha (gancho, 7 partes, painéis) → validador da ficha → crítico viral → OK do avatar e entrada na produção → envio ao estúdio HeyGen → espera o avatar → montagem (capa do Codex, imagens, prints, ritmo, render, QA) → revisor → entrega no v3 e na fila → o timer publica no canal.

**rtex** (15 passos): pedido → pesquisa e fontes com data → roteiro (`roteiro.json`) → validador → crítico → OK do avatar → estúdio → prints reais → capa chocante → prévia sem avatar (opcional) → avatar e ritmo → cena e render → QA → revisor independente → entrega (v3 + fila); comentários não exigem resposta.

**rtexjp** (14 passos): pauta → roteiro → validador → aprovação do roteiro → poses do avatar ilustrado (uma vez) → desenhos que faltarem → print real da fonte → voz local + tempos por palavra → cena → prévia → render → mixagem → QA + portão de beleza → revisor → publicar (v3 + fila).

**refazvideo** (12 passos): baixa e transcreve a referência → vê o vídeo em folhas de quadros → tira os prints → roteiro → storyboard para o Nei ("pode fazer") → configura o explicavideos → avatar no estúdio → render v1 (sincroniza fala) → visual v2 → render v2 estrito → confere a folha de quadros → entrega (v3 e/ou YouTube).

**explicavideos** (pelo bot, 4 fases): B1 entende o pedido, capta o material, escreve a chamada e o plano → B2 portões do plano e da chamada → B3 visual que executa o plano + portão do visual → B4 render por formato, som, QA viral e publicação. Pela sessão: fonte → roteiro → avatar com OK → render v1 → visual v2 → render final → idiomas.

**radar-viral** (6 passos por nicho): coleta e transcrição local dos vídeos do nicho → `claude -p` escreve base com trechos literais, roteiro e legenda → validador (`checar.py`) → avatar no estúdio (ou foto + voz local) → render do palco com fonte em toda cena → entrega na fila do x3, que publica no horário do canal. No fim de semana sai também o longo 16:9.

**eventosextremos** (10 passos): timer dispara a rodada → coleta da fonte (INMET, satélite, previsão ou vídeos do dia) → `claude -p` escreve roteiro, cena e versão só mapa → portões de tom → avatar (ou fica a versão mapa) → YouTube lives10 → v3 → Instagram + TikTok (só com avatar) → git → limpeza dos vídeos com mais de 10 dias.

## Revisões, validações e críticos (a etapa à parte)

São quatro tipos de conferência, em momentos diferentes. A regra que vale para todas: **quem escreveu não revisa**, e o que barra é diferente do que só sugere.

| Tipo | Quando | Quem faz | O que olha | Barra? |
|---|---|---|---|---|
| **Validador** | Logo depois do roteiro, antes de gastar avatar | Script (zero token) | Regras fixas do formato: tamanho, gancho, fonte, palavras proibidas, CTA | Sim. Reprovou, volta ao roteiro |
| **Crítico** | Depois do validador, ainda antes do avatar | IA (`claude -p`) com nota por bloco | Se o roteiro prende: força do gancho, da tese, de cada parte | Sim, por nota mínima, até 3 rodadas; depois sai marcado como sugestão |
| **QA técnico** | Depois do render | Script + folha de quadros | Tela vazia, vídeo parado, texto cortado, som, duração | Sim |
| **Revisor independente** | No fim, antes de entregar | IA nova (nunca a que escreveu) ou o Nei | O vídeo pronto como um espectador: pararia de rolar? entende? | Aprova, aprova com sugestão ou para com o motivo |

Onde cada sistema tem cada uma:

| Sistema | Validador | Crítico | OK do Nei | QA técnico | Revisor |
|---|---|---|---|---|---|
| **rtexd** | — | — | Opcional | — | Revisão de clareza + checagem factual, separadas |
| **r7ex** | `checar`: 7 partes, 620–900 caracteres, gancho válido, manchete ≤ 6 palavras | Nota por parte: gancho ≥ 8, média ≥ 7,5 | `APROVADO_HEYGEN` (o `/r7ex` já vale) | Folha de quadros na montagem | Revisor visual: aprova, aprova com sugestão ou para |
| **rtex** | `checar`: gancho, prova ≤ 20 s, "não é culpa sua", um tema | Tese ≥ 8, média ≥ 7,2, nenhum bloco < 6 | `APROVADO_HEYGEN` (o `/rtex` já vale) | `qa` + folha de 16 quadros | Revisor independente com a folha + `qa.json` |
| **rtexjp** | `checar` | — | Aprovação do roteiro (na sessão) | `qa` + portão de beleza + contact sheet | `claude -p` com nota 0–10 de "pararia de rolar?" |
| **refazvideo** | Render v2 estrito | — | Storyboard: "pode fazer" | Folha de 11 quadros (rosto alheio, texto cortado) | — |
| **explicavideos** | Portões do plano, da chamada e do visual | Crítico da chamada (barra desde 28/11); o do gancho ainda em modo sombra | O `/explicavideo` vale como OK | `qa_tecnico` (tela vazia, parada, tremida) | `qa_viral`: 3 leituras do apelo nos 3 primeiros segundos, reprova |
| **radar-viral** | `checar.py`: cada trecho existe na transcrição, números por extenso, CTA, "não é recomendação"; reprova duas vezes → não sai | — | — (automático) | — | — |
| **eventosextremos** | Portões de tom: "você", sem "segue o canal", sem a palavra morte, < 3 min | — | — (automático) | — | — |

O que a tabela mostra: os motores com pedido do Nei (r7ex, rtex, rtexjp, explicavideos) têm as quatro camadas. Os automáticos (radar-viral, eventosextremos) dependem do validador e da fonte na tela. Toda reprovação de revisor, e toda crítica do Nei, fica registrada em `~/projetos/wifi/revisor-falhas.md` pelo `revisor-nota.py`.
