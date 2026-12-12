# Knowledge — PS2 Recompiled

Conceitos específicos deste projeto. Conceitos gerais (hexadecimal, endianness...) ficam em
`../learning/KNOWLEDGE.md`.

Escala (ver `AGENTS.md`): `—` (não iniciado) → `apresentado` → `em estudo` → `compreendido` → `demonstrado`.
Promoções exigem evidência registrada.

| Conceito | Nível | Evidência | Notas |
|---|---|---|---|
| Emulação vs descompilação vs recompilação estática | apresentado | `README.md` (2026-12-11) | Só lido; não discutido. |
| Arquitetura geral do PS2 (EE, VUs, GS, IOP, SPU2) | — | | Ver resumo abaixo. |
| Emotion Engine / R5900 (base MIPS, extensões) | — | | |
| Registradores e instruções MIPS | — | | |
| Branch delay slot | — | | Armadilha clássica para recompiladores. |
| Mapa de memória do PS2 | — | | |
| Formato ELF (header, program headers, sections) | — | | Experimento 001. |
| SYSTEM.CNF e processo de boot | — | | Experimento 001. |
| Análise estática vs dinâmica | — | | |
| Fluxo de controle / CFG / descoberta de funções | — | | |
| Saltos indiretos e jump tables | — | | |
| Vector Units e microprogramas | — | | |
| GS e pipeline gráfico | — | | |
| IOP, módulos IRX, I/O | — | | |
| Runtime de um recompilador (papel do "hardware") | — | | |

## Resumo de referência: o hardware do PS2

_Mapa para orientação, não para memorizar. Números aproximados; confirmar em fontes primárias
quando forem importantes para um experimento._

- **Emotion Engine (EE):** CPU principal, núcleo **R5900** (~295 MHz). Baseado em MIPS III/IV,
  com extensões próprias: registradores de propósito geral de **128 bits** e instruções SIMD
  (**MMI**, *multimedia instructions*). *Little-endian*. Inclui FPU (precisão simples, **não**
  totalmente IEEE 754), 16 KB de *scratchpad* (memória rápida), controlador de DMA.
- **Vector Units (VU0, VU1):** coprocessadores vetoriais para matemática 3D. Executam
  **microprogramas** com ISA própria. VU0 também pode ser usado como coprocessador (COP2)
  direto pelo EE. VU1 normalmente alimenta o GS.
- **Graphics Synthesizer (GS):** rasterizador com 4 MB de memória de vídeo embutida (eDRAM).
  Não "executa programas"; recebe primitivas e registradores via GIF.
- **I/O Processor (IOP):** um processador MIPS R3000A (o mesmo da CPU do PS1). Cuida de disco,
  controles, memory card, USB e som; roda módulos **IRX**.
- **SPU2:** processador de som, controlado pelo IOP.
- **Memória principal:** 32 MB de RDRAM.

Por que isso importa para recompilação: o ELF do jogo contém principalmente código do **EE**.
Todo o resto (VU, GS, IOP, SPU2) precisa ser reimplementado, traduzido ou emulado pelo *runtime*.
