# Experiment 001 — Reading the ELF header by hand

**Status:** proposto (não iniciado)
**Esforço estimado:** 30–60 min, quase nenhuma digitação.
**Ferramentas:** nenhuma instalação. Explorador do Windows + PowerShell (`Format-Hex`) + um navegador.

## Pergunta central

> Antes de qualquer ferramenta "inteligente": o que o próprio arquivo executável do jogo diz
> sobre si mesmo, e consigo ler isso diretamente dos bytes?

## Objetivos de aprendizado

- Ler bytes em hexadecimal e convertê-los para valores e texto.
- Entender *endianness* na prática (você vai precisar dela para ler um endereço).
- Entender o que é um *header* de arquivo binário e como uma especificação descreve *offsets*.
- Descobrir como o PS2 sabe qual programa executar ao ligar o disco.

## Preparação (importante: fora do repositório)

1. Use o **seu** disco original de *Jackie Chan Adventures* (ou uma imagem que você mesmo fez dele).
   O disco do PS2 é um DVD com sistema de arquivos comum: o Windows lê direto no drive, e uma
   imagem `.iso` pode ser montada com duplo clique.
2. Crie uma pasta privada **fora** deste repositório (ex.: `C:\ps2-private\jca\`).
3. Copie para lá apenas dois arquivos da raiz do disco: `SYSTEM.CNF` e o executável que ele indicar.

Nada disso entra no Git. O `.gitignore` bloqueia os nomes mais comuns, mas a regra é sua.

## Passos

### 1. Como o console sabe o que executar?
Abra `SYSTEM.CNF` em um editor de texto.
- Qual linha aponta para o executável? Qual é o nome do arquivo?
- O nome tem alguma relação com o identificador SCES-52412?
- O que você acha que significam as outras linhas?

### 2. Os primeiros bytes
No PowerShell, mostre os primeiros 64 bytes do executável (cada linha do `Format-Hex` tem 16 bytes):

```powershell
Format-Hex -Path "C:\ps2-private\jca\<executável>" | Select-Object -First 4
```

### 3. Leia o header com a especificação ao lado
Use como referência a tabela de campos do header ELF em
<https://en.wikipedia.org/wiki/Executable_and_Linkable_Format> (seção *File header*) ou `man 5 elf`.
Responda, **anotando o offset e os bytes de onde tirou cada resposta**:

1. Quais são os 4 primeiros bytes? O que eles formam em ASCII?
2. O arquivo é 32 ou 64 bits?
3. É *little-endian* ou *big-endian*?
4. Para qual arquitetura de máquina ele foi compilado? (o valor é um número; procure-o na especificação)
5. Qual é o **entry point** — o endereço da primeira instrução? Escreva-o em hexadecimal.
6. Onde começam os *program headers* e quantos são?

### 4. Reflexão (o mais importante)
- Por que um recompilador precisaria de cada uma dessas informações?
- O *entry point* parece um endereço plausível para um console com 32 MB de RAM? Por quê?
- O que ainda **não** dá para saber só olhando o header?

## Pistas (abra só se travar)

<details><summary>Pista para a pergunta 3</summary>
O header tem um byte específico só para isso, dentro dos primeiros 16 bytes (o bloco chamado
<code>e_ident</code>).
</details>

<details><summary>Pista para a pergunta 5</summary>
O entry point é um número de 4 bytes. A ordem em que eles aparecem no arquivo depende da
resposta da pergunta 3. Leia os bytes como aparecem e depois pense em qual ordem formam o número.
</details>

<details><summary>Pista para conferir o resultado</summary>
Se você tiver Ghidra, <code>readelf</code> ou PCSX2 no futuro, todos mostram o entry point.
Use-os para <strong>conferir</strong>, não para responder.
</details>

## Por que este experimento

É pequeno, usa o binário real do alvo, não exige instalar nada nem escolher linguagem, e
toca em quase todos os fundamentos (hex, endianness, formato ELF, boot) que todo o resto do
projeto pressupõe. O header ELF é exatamente o que um recompilador lê primeiro: você estará
fazendo à mão o passo zero do PS2Recomp.

## Resultados

_A preencher pelo autor._

| Pergunta | Offset | Bytes | Resposta |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |

## Observações e dúvidas que surgiram

_A preencher._
