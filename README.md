# canal-dark-ia

Skill gratuita para **Claude Code** que ensina um agente de IA a produzir vídeos para um **canal Dark de inteligência artificial** — canal no YouTube em que o criador **não aparece**: quem apresenta é um avatar gerado por IA, com o mesmo rosto em todos os vídeos.

É o fluxo de produção real do canal **[iaoculta oficial](https://www.youtube.com/@iaocultaoficial-e4i)**, organizado como skill para qualquer pessoa montar o seu próprio canal Dark com o mesmo padrão de qualidade.

## O que a skill ensina

- **Avatar consistente** — o apresentador é sempre o mesmo homem (mesmo rosto, cabelo e barba) em todos os vídeos e Shorts; só a camisa e a cor do cenário mudam. Clipe com rosto diferente é descartado e refeito.
- **Legenda karaokê** — legenda grande, queimada no vídeo, palavra por palavra, com a palavra falada destacada na cor do tema.
- **Cores por tema** — cada IA/ferramenta tem sua cor, que domina cenário, HUDs, números e legenda (ex.: Claude = laranja, ChatGPT = verde-água, Gemini = azul/roxo, tema geral = verde neon).
- **Estrutura que segura o público** — gancho com o resultado na tela nos 2 primeiros segundos, lista numerada **01–07** com progresso visível, **+4 bônus**, recapitulação, CTA de comentários e end screen.
- **Motion graphics premium** — HUDs luminosos, números gigantes, cards com easing elástico, tracking de rosto/mãos e uma mudança visual relevante a cada ~5 segundos, sem repetir imagem, clipe ou card no mesmo vídeo.
- **Modelagem de conteúdo** — títulos no padrão *número + resultado + ferramenta famosa*, capas com 3–4 palavras gigantes na cor da IA, série-curso por ferramenta e comparação semanal.
- **Cadência sustentável** — 1 vídeo longo + 2 Shorts por dia: o Short das 12h é o gancho do longo das 18h, e o Short das 20h é a descoberta do dia.
- **Honestidade editorial** — nada de fato, preço ou resultado inventado; o que não está confirmado entra rotulado como provável/exemplo/especulação, e toda publicação marca a divulgação de uso de IA.

## Como instalar

1. Clone ou baixe este repositório.
2. Copie a pasta da skill (a pasta que contém o `SKILL.md`) para a pasta de skills do seu projeto ou para `~/.claude/skills/canal-dark-ia/`.
3. Abra o **Claude Code** no seu projeto e peça, por exemplo:

   > "Usa a skill canal-dark-ia e produz o próximo vídeo do meu canal: curso de ChatGPT grátis em 8 minutos."

A skill começa com uma entrevista curta (nome do canal, tema do vídeo, ferramenta, cor do tema) e conduz a produção por etapas — roteiro, avatar, clipes, motion, legenda, capa, pacote de publicação e conferência final — sempre pedindo sua aprovação antes de publicar.

## Estrutura do repositório

| Arquivo | O que é |
|---|---|
| `SKILL.md` | A skill em si: entrevista inicial e o fluxo de produção por etapas |
| `guias/modelo-de-video.md` | O modelo oficial de vídeo longo e de Shorts |
| `guias/modelagem-de-conteudo.md` | Títulos, capas, cadência e séries que funcionam no nicho de IA |
| `guias/checklist-de-qualidade.md` | Conferência obrigatória antes de publicar qualquer vídeo |

## Feito por

**iaoculta oficial** — tudo sobre IA, sem enrolação e sem aparecer.
📺 Canal: https://www.youtube.com/@iaocultaoficial-e4i
🐙 GitHub: https://github.com/iaoculta

## Licença

[MIT](LICENSE) — use, adapte e compartilhe. Se a skill te ajudar, um crédito ao canal é muito bem-vindo. 🙂
