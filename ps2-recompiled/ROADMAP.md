# Roadmap — PS2 Recompiled

**Caminhos possíveis, não cronograma.** A ordem sugerida reflete dependências de conhecimento,
mas qualquer trilha pode ser explorada quando der vontade. Experimentos concluídos são
registrados em `PROGRESS.md`.

```
          [A] Bytes e ELF ──► [B] Mapa de memória ──► [D] Ghidra
                │                                        │
                ▼                                        ▼
          [C] Decodificar MIPS à mão ──► [F] Recompilador de brinquedo ──► [G] Estudar PS2Recomp
                                                         ▲
                                [E] PCSX2: análise dinâmica (oráculo)
```

## [A] Bytes e o formato ELF
Ler o header do ELF do jogo à mão. Base para todo o resto.
→ Experimento 001 (`experiments/001-elf-header-by-hand/`).

## [B] Program headers e mapa de memória
Descobrir em que endereços o código e os dados são carregados; relacionar com o mapa de
memória do PS2.

## [C] Decodificar instruções MIPS à mão
Pegar 4 bytes no *entry point* e decodificar a instrução manualmente (opcode, registradores,
imediato). Introduz formatos de instrução R/I/J e o *branch delay slot*.

## [D] Análise estática com Ghidra
Comparar o que você decodificou à mão com o disassembly; navegar pelo código a partir do
*entry point*; identificar funções da biblioteca padrão.

## [E] Análise dinâmica com PCSX2
Pôr um breakpoint no *entry point*, observar registradores e memória; confirmar hipóteses
estáticas.

## [F] Recompilador de brinquedo
Traduzir um subconjunto mínimo de MIPS para C, primeiro sobre um programa *homebrew* próprio
(você sabe o que ele deveria fazer). É aqui que uma linguagem precisará ser escolhida — com
as alternativas discutidas antes.

## [G] Estudar o PS2Recomp (e N64Recomp/XenonRecomp)
Ler o código com a experiência de [F]; identificar como resolvem descoberta de funções,
delay slots, saltos indiretos, e o que o *runtime* precisa fornecer.

## Trilhas laterais (quando surgir necessidade)
- Vector Units e microprogramas.
- GS e como traduzir para uma API gráfica moderna.
- IOP, módulos IRX e o que significa fazer *HLE* (*high-level emulation*) deles.
- Ponte para o `emulator-lab/`: um interpretador MIPS simples é o "irmão" do recompilador.
