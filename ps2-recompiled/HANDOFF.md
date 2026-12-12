# Handoff — PS2 Recompiled

_Para qualquer assistente que retome este projeto sem acesso a conversas anteriores.
Leia também `../AGENTS.md` (regras de colaboração). Última atualização: 2026-12-11._

## Objetivo atual
Começar a estudar recompilação estática de PS2 a partir dos fundamentos, usando como alvo
*Jackie Chan Adventures* (PS2, SCES-52412). Objetivo é **conhecimento**, não entregar um port.

## Contexto
- Autor: dev mobile sênior (Flutter/Android/iOS), ~7 anos. Forte em arquitetura; **iniciante**
  em Assembly, arquitetura de computadores e engenharia reversa; lacunas em matemática.
- Túnel do carpo bilateral: evitar tarefas manuais repetitivas.
- Prefere aprender fundamentos sob demanda. Não quer que a IA implemente por ele.
- O autor tem uma imagem ISO do jogo, mantida fora do repositório.

## O que foi realizado
- Estrutura do repositório e documentos criados (2026-12-11).
- Nenhum experimento executado ainda.

## Decisões e justificativas
| Decisão | Por quê |
|---|---|
| Nenhuma linguagem escolhida | Escolher só quando houver código a escrever (trilha [F] do ROADMAP), com alternativas comparadas. |
| Nenhuma ferramenta instalada | Ler bytes à mão primeiro, para que ferramentas não pareçam mágica. |
| PS2Recomp = objeto de estudo, não dependência | Usá-lo cedo como caixa-preta esconderia o que se quer aprender. |
| Binários do jogo fora do repositório | Legalidade; ver `AGENTS.md` §7. |

## Conceitos envolvidos agora
Hexadecimal, *endianness*, formato ELF (header), processo de boot do PS2 (`SYSTEM.CNF`).

## Dificuldades do autor
_Nenhuma observada ainda._

## Perguntas abertas
Ver `QUESTIONS.md`. Principais: o jogo carrega código além do ELF principal? Estado atual do PS2Recomp?

## Próximos passos possíveis
1. Experimento 001 — ler o header ELF do jogo à mão (`experiments/001-elf-header-by-hand/`).
2. Discutir emulação vs descompilação vs recompilação (pode ser por voz no ChatGPT).
3. Trilhas seguintes em `ROADMAP.md`.
