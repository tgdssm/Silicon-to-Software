# PS2 Recompiled

Estudo de **recompilação estática** (*static recompilation*) de jogos de PlayStation 2.

## Objetivo de longo prazo

Compreender profundamente como um port nativo para PC de um jogo de PS2 pode ser construído,
tendo como alvo:

| | |
|---|---|
| Jogo | *Jackie Chan Adventures* |
| Plataforma | PlayStation 2 |
| Identificador | SCES-52412 (prefixo `SCES` = publicado pela Sony na região PAL) |

O objetivo é **entender**, não necessariamente terminar o port. Um port funcional seria
uma consequência, não a medida de sucesso.

## O que significa "recompilação estática" (visão geral)

Três formas de rodar (ou recuperar) um programa de outra plataforma:

| Abordagem | Ideia | Exemplo |
|---|---|---|
| **Emulação** | Em tempo de execução, um programa imita o hardware original e executa o código de máquina original (interpretando ou traduzindo *just-in-time*). | PCSX2 |
| **Descompilação** | Reconstruir código-fonte legível (C) a partir do binário; em projetos *matching*, o código recompilado gera o binário byte a byte idêntico. | Projetos de decomp de Mario 64, Ocarina of Time |
| **Recompilação estática** | Antes da execução, traduzir mecanicamente cada função de código de máquina para C/C++ equivalente, compilar isso para PC e ligar a um *runtime* que reimplementa o hardware. O código gerado não é "legível", mas é nativo. | N64Recomp (*Zelda: Majora's Mask Recompiled*), XenonRecomp (Xbox 360) |

Ponto importante desde já: **recompilar a CPU é só parte do problema.** O PS2 tem vários
processadores e hardware gráfico/sonoro próprios; o jogo recompilado ainda precisa de alguém
que faça o papel desse hardware. Entender essa fronteira é um dos objetivos do estudo.

## Restrições

- Nenhuma ROM/ISO, BIOS, executável comercial ou asset proprietário no repositório (ver `AGENTS.md` §7).
  O ELF do jogo e qualquer dump ficam numa pasta privada **fora** do repositório.
- Nenhuma linguagem ou arquitetura definitiva foi escolhida ainda.
- Nenhuma ferramenta foi instalada ainda. Avaliação preliminar em [`references/tools.md`](references/tools.md).

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `PROGRESS.md` | Diário de experimentos e ponto de retomada. |
| `KNOWLEDGE.md` | Conceitos do projeto e nível de domínio. |
| `QUESTIONS.md` | Dúvidas e lacunas abertas. |
| `ROADMAP.md` | Caminhos possíveis. |
| `HANDOFF.md` | Contexto resumido para outro assistente. |
| `references/` | Notas sobre ferramentas, documentação e links. Sem material protegido. |
| `experiments/` | Um diretório por experimento (`NNN-short-name/`), cada um com seu `README.md`. |
| `src/` | Código próprio do autor, quando houver. Vazio por enquanto. |
