# Tools — avaliação preliminar

_Escrito em 2026-12-11 a partir do conhecimento do assistente, **sem pesquisa atualizada nem
testes**. Projetos open source mudam rápido: verifique o estado atual (último commit, issues,
README) antes de adotar qualquer um. Nada aqui é decisão; nada foi instalado._

## Visão geral: qual ferramenta responde a qual pergunta

| Pergunta | Tipo de análise | Ferramentas candidatas |
|---|---|---|
| "O que há dentro deste arquivo?" | estática, estrutural | visualizador hexadecimal, `readelf`/`objdump` |
| "O que este código faz?" | estática, semântica | Ghidra (+ plugin Emotion Engine) |
| "O que acontece quando o jogo roda?" | dinâmica | PCSX2 (debugger embutido) |
| "Como transformo isso em código nativo?" | tradução | PS2Recomp, ou um recompilador próprio |

## PS2Recomp

- **O que é:** projeto open source (GitHub `ran-j/PS2Recomp`, a confirmar) inspirado no
  N64Recomp. Lê o ELF de um jogo de PS2, traduz funções MIPS/R5900 para C++ e fornece um
  *runtime* que tenta fazer o papel do hardware.
- **Por que interessa:** é a abordagem exata que você quer estudar; ler o código dele é uma
  aula sobre o problema.
- **Limitações prováveis (verificar):**
  - Projeto experimental / em estágio inicial; poucos ou nenhum jogo completo rodando.
  - Recompilar a CPU principal (EE) é a parte "mais fácil". O difícil está em: **Vector Units**
    (microprogramas VU0/VU1 com ISA própria), **GS** (gráficos), **IOP** (I/O, som, disco),
    **DMA** e sincronização entre processadores.
  - Precisa descobrir todas as funções e alvos de saltos indiretos (*jump tables*, ponteiros
    de função); normalmente exige configuração manual por jogo.
  - Código carregado em tempo de execução (overlays, módulos) não aparece no ELF principal.
- **Recomendação atual:** **ler antes de usar.** Usá-lo como caixa-preta cedo demais esconderia
  justamente o que você quer aprender. Faz sentido depois de entender ELF, MIPS e o mapa de memória.

## Ghidra

- **O que é:** suíte de engenharia reversa da NSA (open source): disassembler, decompilador
  para pseudo-C, referências cruzadas, scripting em Java/Python.
- **Limitação crítica:** o suporte MIPS padrão **não entende** as extensões específicas do R5900
  (instruções MMI de 128 bits, instruções de VU0 em *macro mode*, registradores de 128 bits).
  Para PS2 usa-se um plugin da comunidade, `ghidra-emotionengine` (e o fork
  `ghidra-emotionengine-reloaded`) — confirmar compatibilidade com a versão atual do Ghidra.
- **Outras limitações:** decompilador gera pseudo-C aproximado (não compilável sem trabalho);
  interface pesada (muitos cliques — considerar atalhos e scripts por causa do túnel do carpo).
- **Alternativas:** IDA (comercial; versão Free não cobre MIPS, até onde sei), Binary Ninja (comercial),
  radare2/Cutter (gratuitos, suporte a R5900 limitado).
- **Recomendação atual:** provável ferramenta principal de análise estática, **mas só depois**
  de ler alguns bytes à mão — para que o que o Ghidra mostra não pareça mágica.

## PCSX2

- **O que é:** o emulador de PS2 de referência, open source. Versões recentes (Qt) incluem
  debugger: disassembly do EE e IOP, breakpoints, visualização de memória e registradores.
- **Por que interessa:** análise **dinâmica** — ver valores reais em registradores e memória,
  confirmar hipóteses da análise estática, e servir como *oráculo* de comportamento correto
  para comparar com um recompilado.
- **Limitações:** exige BIOS de um console seu (não pode ir ao repositório); o debugger é menos
  maduro que debuggers de PC; o código-fonte é grande para estudo, mas é ótima referência de
  como o hardware se comporta.
- **Recomendação atual:** útil já nas primeiras semanas, logo após o experimento 001.

## Debuggers e ferramentas de memória

- O debugger do PCSX2 cobre o essencial no início. Ferramentas de PC (x64dbg, Cheat Engine)
  analisam o **processo do emulador**, não o jogo diretamente — mais confuso que útil no começo.
- **Recomendação:** adiar.

## Ferramentas de ELF

- **Visualizador hexadecimal:** o PowerShell já tem `Format-Hex` (nada a instalar). Editores
  como HxD ou ImHex são mais confortáveis; ImHex tem linguagem de *patterns* que interpreta
  estruturas como o header ELF — útil **depois** de você ter feito isso à mão.
- **`readelf` / `objdump`** (GNU binutils): leem qualquer ELF; no Windows vêm via WSL, MSYS2 ou
  um toolchain MIPS. `objdump` padrão também não conhece todas as instruções do R5900.
- **Recomendação:** começar com `Format-Hex`; usar `readelf` depois para **conferir** suas conclusões.

## Ferramentas não mencionadas que valem conhecer

- **ps2sdk / toolchain `mips64r5900el`:** permite compilar programas *homebrew* próprios para PS2.
  Muito útil para experimentos controlados: você escreve 10 linhas de C, compila e estuda o binário
  resultante, sabendo exatamente o que ele deveria fazer.
- **splat** (ferramenta de projetos de decomp): divide binários em segmentos e funções; suporta PS2.
- **N64Recomp** e **XenonRecomp:** recompiladores estáticos mais maduros para outras plataformas;
  ótimos para estudar a arquitetura de um recompilador sem as complicações específicas do PS2.
