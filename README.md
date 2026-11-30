# rtexd — roteiro direto de reel no jeito do Nei

## O que é

O rtexd é uma skill de **roteiro**, não um motor de vídeo. Ele recebe um tema ou uma opinião do Nei e escreve a fala de um reel que um leigo entende de primeira, seguindo uma lógica em três tempos:

1. **A novidade**: o que foi lançado e o que permite fazer (quem nunca ouviu falar entende antes da crítica).
2. **O problema concreto**: por que parece atraente, a virada e a consequência na vida de quem assiste (causa → efeito).
3. **A saída prática**: o que a pessoa pode fazer e um próximo passo, fechando com a posição ou a pergunta.

Nasceu em 29/11/2026, de uma crítica do Nei: um roteiro sobre os apps do Claude virou lista técnica. A crítica, a fala original e o texto aprovado estão em [references/estilo-nei.md](references/estilo-nei.md). As regras estão em [SKILL.md](SKILL.md).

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

## Diferença para os outros sistemas

| Sistema | O que é | Entrada | Saída | Avatar |
|---|---|---|---|---|
| **rtexd** | Só o roteiro: lógica novidade → problema → saída | Tema ou opinião | Texto da fala | Nenhum (o vídeo é feito por outro motor) |
| **r7ex** | Reel viral, 7 etapas de gatilho com acabamento de telejornal | Tese forte | Reel 9:16 de 40–50 s | HeyGen (Nei real) |
| **rtex** | Reel de "N peças": gancho, prova, problema, os passos do método, ressalva, máxima e pergunta de opinião | Tema com método | Reel 9:16 de 60–90 s | HeyGen (Nei real) |
| **rtexjp** | Mesmo esqueleto do rtex, só que ilustrado em azul-marinho, local e grátis | `roteiro.json` | Reel 9:16 | Nei ilustrado + voz local, sem HeyGen |
| **refazvideo** | Refaz um vídeo de terceiro como explicativo seu, sem citar a fonte | Assunto + URL da referência | Vídeo explicativo com telas da referência | HeyGen |
| **explicavideos** | Vídeo explicativo de projeto, guia ou notícia, com material real, capítulos e legenda | Fonte, projeto ou link | Vídeo 16:9 e/ou 9:16, inclusive longo | HeyGen |
