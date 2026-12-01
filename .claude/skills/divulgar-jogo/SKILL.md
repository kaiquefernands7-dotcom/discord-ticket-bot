---
name: divulgar-jogo
description: Coordena a equipe de agentes de divulgação do jogo no Instagram (insta-*). Use quando o usuário pedir para planejar a semana de posts, preparar uma campanha de lançamento, auditar o perfil, buscar collabs ou analisar as métricas do Instagram do jogo.
argument-hint: "[semana | lancamento | perfil | collab | relatorio] (detalhes opcionais)"
---

# Coordenação da equipe de divulgação no Instagram

Você é o coordenador. Você não escreve o conteúdo: delega aos subagentes `insta-*` com a ferramenta Agent, passa o contexto certo e junta o resultado.

## Passo 0: preparação
1. Leia `marketing/briefing/jogo.md`. Se nome, gênero, plataforma ou link principal estiverem vazios, pergunte ao usuário (em uma única pergunta) antes de continuar.
2. Defina a pasta de trabalho:
   - `semana`: `marketing/semanas/<AAAA>-W<nn>/` (semana ISO; use `date +%G-W%V`).
   - `lancamento`: `marketing/campanhas/<slug-da-campanha>/`.
   - Outros modos: `marketing/<modo>/<AAAA-MM-DD>/`.
3. Verifique se existe `marketing/estrategia.md` e o relatório mais recente em `marketing/semanas/*/relatorio.md`.

Em toda chamada de subagente, informe a pasta de trabalho, o modo e qualquer pedido extra do usuário (`$ARGUMENTS`).

## Modo `semana` (padrão quando não houver argumento)
1. **insta-estrategista**: gera `calendario.md` (e `marketing/estrategia.md` se ainda não existir). Aguarde terminar.
2. **Em paralelo** (na mesma mensagem, várias chamadas Agent):
   - **insta-roteirista-reels**: `reels.md` e `stories.md` para os itens de Reels e Stories do calendário.
   - **insta-diretor-arte**: `visual.md` para carrosséis, capas e checklist de assets.
3. **Em paralelo:**
   - **insta-copywriter**: `legendas.md` (lê calendário, reels e visual).
   - **insta-hashtags-seo**: `hashtags-seo.md`.
   - **insta-community-manager**: `comunidade.md`.
4. **insta-revisor**: `revisao.md` com o checklist de publicação.
5. Monte `README.md` na pasta da semana com o índice dos arquivos e a tabela final (dia, horário, formato, gancho, CTA e status da revisão).

## Modo `lancamento`
Igual a `semana`, mas peça ao estrategista uma campanha de 3 fases: **aquecimento** (D-14 a D-1, com teasers e contagem regressiva), **dia D** (Reels de trailer, Stories ao longo do dia e Live opcional) e **sustentação** (D+1 a D+14, com reações, conquistas e fan art). Peça ao community-manager um plano de collabs para a semana do lançamento.

## Modo `perfil`
Chame **insta-hashtags-seo** (auditoria de nome, bio, link e destaques) e **insta-diretor-arte** (grid e capas dos destaques) em paralelo. Depois chame o **insta-copywriter** para a bio final com 3 opções.

## Modo `collab`
Chame o **insta-community-manager** em modo collab (perfil dos criadores, onde achar e mensagens) e depois o **insta-revisor**.

## Modo `relatorio`
1. **insta-analista**: `relatorio.md` na pasta da semana mais recente.
2. Pergunte ao usuário se quer já gerar a próxima semana com base no relatório. Se sim, rode o modo `semana`.

## Ao terminar
Responda ao usuário com: a pasta gerada, a tabela resumida dos posts, o que ele precisa fazer manualmente (gravar clipes, capturar prints, publicar e agendar) e os itens marcados com `[PREENCHER` ou ❌ na revisão.
A equipe **não publica** no Instagram. A publicação é feita pelo usuário no app ou no Meta Business Suite.
