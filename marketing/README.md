# Equipe de Divulgação no Instagram

Esta pasta guarda o briefing, as métricas e as entregas da equipe de agentes de marketing
definida em `.claude/agents/insta-*.md`.

## A equipe

| Agente | Função | Entrega |
|---|---|---|
| `insta-estrategista` | Coordena a estratégia: pilares de conteúdo, metas, calendário editorial | `estrategia.md`, `calendario.md` |
| `insta-roteirista-reels` | Roteiros de Reels e Stories com gancho nos 2 primeiros segundos | `reels.md`, `stories.md` |
| `insta-diretor-arte` | Briefs visuais, layout slide a slide dos carrosséis, prompts de imagem, capas | `visual.md` |
| `insta-copywriter` | Legendas, CTAs, textos dos carrosséis, bio | `legendas.md` |
| `insta-hashtags-seo` | Hashtags por post, palavras-chave, alt text, otimização do perfil | `hashtags-seo.md` |
| `insta-community-manager` | Respostas a comentários/DMs, interação, collabs e contato com criadores | `comunidade.md` |
| `insta-analista` | Lê as métricas, diz o que funcionou e ajusta a próxima semana | `relatorio.md` |
| `insta-revisor` | Confere tudo antes de publicar: tom, ortografia, promessas falsas, regras do Instagram | `revisao.md` |

## Como usar

1. Preencha `marketing/briefing/jogo.md`.
2. No Claude Code, rode a skill:
   ```
   /divulgar-jogo semana
   ```
   Ela aciona a equipe na ordem certa e gera o pacote em `marketing/semanas/AAAA-Wsemana/`.
3. Revise o pacote, grave ou exporte os vídeos e imagens, e publique pelo app do Instagram
   ou agende no Meta Business Suite.
4. No fim da semana, salve as métricas em `marketing/metricas/` e rode:
   ```
   /divulgar-jogo relatorio
   ```

Outros modos: `/divulgar-jogo lancamento` (campanha de lançamento/atualização),
`/divulgar-jogo perfil` (auditoria de bio e destaques), `/divulgar-jogo collab` (lista de criadores e mensagens de contato).

Você também pode chamar um agente sozinho, por exemplo:
"use o insta-roteirista-reels para criar 5 ideias de Reels sobre o chefe final".

## Limites

- A equipe **não publica sozinha**. A publicação automática exige a API do Instagram Graph
  (conta profissional ligada a uma página do Facebook e um app da Meta). Dá para adicionar depois.
- Os agentes não veem o jogo rodando: eles trabalham a partir do briefing e dos assets que você descrever ou colocar no repositório.
