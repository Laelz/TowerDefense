---
name: blank-pixel-game
description: Analisar, projetar e implementar o Blank Pixel Game no GameMaker usando GML e recursos .yy. Usar ao discutir o conceito do jogo, registrar decisões de design, criar ou alterar objetos, salas, sprites, scripts, controles, interfaces, sistemas, balanceamento, arquitetura e testes deste projeto.
---

# Blank Pixel Game

## Fluxo de trabalho

1. Ler `references/project-state.md` antes de planejar ou editar o jogo.
2. Inspecionar os arquivos reais afetados; não presumir que o estado documentado continua atual.
3. Separar claramente fatos já decididos, hipóteses e sugestões.
4. Atualizar `references/project-state.md` quando uma decisão estável do jogo ou uma mudança estrutural for confirmada.
5. Preservar alterações existentes e limitar cada edição ao pedido atual.
6. Manter arquivos `.yyp`, `.yy` e GML coerentes entre si.
7. Validar JSON dos recursos alterados e, quando as ferramentas estiverem disponíveis, executar ou compilar o projeto.

## Diretrizes

- Usar nomes de recursos consistentes: `obj_` para objetos, `spr_` para sprites, `rm_` para salas, `scr_` para scripts e `snd_` para sons, salvo convenção posterior registrada no projeto.
- Preferir sistemas pequenos e verificáveis, com responsabilidades claras.
- Não inventar arte, mecânicas ou requisitos como se já estivessem aprovados.
- Não editar arquivos gerados ou opções de plataforma sem necessidade concreta.
- Ao alterar recursos fora do GameMaker IDE, conferir referências, ordem de salas e caminhos no `.yyp`.

## Referência viva

Usar `references/project-state.md` como memória compacta do produto e da arquitetura. Manter somente informações úteis para futuras tarefas, evitando diário de alterações ou documentação redundante.
