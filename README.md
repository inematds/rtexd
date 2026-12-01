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

## O fluxo comum

Todos seguem a mesma linha. O que muda é a entrada, o formato e quais portões cada um tem.

```mermaid
flowchart LR
  subgraph E[Entrada]
    T[Tema ou tese do Nei]
    R[Vídeo de referência]
    P[Projeto, link ou notícia]
    N[Canais do nicho no YouTube]
    C[Dados do clima]
  end
  T --> RD[rtexd: só a fala]
  T --> RO
  R --> RO
  P --> RO
  N --> RO
  C --> RO
  RD -. fala pronta .-> RO
  RO[1. Pesquisa e roteiro] --> V[2. Validador automático]
  V --> CR[3. Crítico com nota]
  CR --> OK[4. OK do Nei]
  OK --> AV[5. Avatar ou voz]
  AV --> MT[6. Montagem e render]
  MT --> QA[7. QA técnico]
  QA --> RV[8. Revisor independente]
  RV --> EN[9. Entrega: v3, fila do canal, redes]
```

Etapas 2, 3, 7 e 8 são as **revisões** (seção própria abaixo). Nem todo sistema tem todas.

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
