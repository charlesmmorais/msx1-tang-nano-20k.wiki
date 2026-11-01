*[English](Building)*

# Compilação

Você precisa antes do `bios/msx_rom.mem` ([[Primeiros passos|Primeiros-Passos]],
passo 2). A ROM fica dentro do bitstream, então compile de novo sempre que mudá-la.

## Linha de comando (recomendado)

Com o Gowin EDA instalado, na raiz do repositório:

```bash
gw_sh scripts/build.tcl
```

No Windows a ferramenta fica em `C:\Gowin\<versão>\IDE\bin\gw_sh.exe`. Um
build completo leva de um a dois minutos. O resultado:

| Arquivo | O que é |
|---|---|
| `impl/pnr/msx1_tang20k.fs` | bitstream para gravar na placa |
| `impl/pnr/msx1_tang20k.rpt.txt` | uso de recursos |
| `impl/pnr/msx1_tang20k_tr_content.html` | relatório de timing (veja *Max Frequency Summary*) |

## Gowin IDE

1. Abra `msx1_tang20k.gprj`.
2. *Project → Configuration → Dual-Purpose Pin*: marque **MSPI, SSPI, READY e
   DONE** como I/O comum (o script de build já faz isso).
3. Rode *Synthesize* e depois *Place & Route*.

## Como é um build bom

| Item | Esperado |
|---|---|
| Lógica | cerca de 5.200 LUT/ALU (26%) |
| BSRAM | 33 de 46 |
| Timing | Fmax em torno de 54 MHz para o clock de 27 MHz, sem slack negativo |

Estes avisos são normais e podem ser ignorados:

- `Generic routing resource will be used to clock signal 'sys_clk_d'`
- `'pll/div5/CLKOUT.default_gen_clk' was determined to be a clock but was not created`
- `Expression size 32 truncated to fit in target size ...`

## Erros comuns

| Mensagem | Causa | Solução |
|---|---|---|
| `$readmemh` não abre `bios/msx_rom.mem` | falta a imagem da ROM | rode `tools/make_rom.py` |
| `Not support ... DPB WRITE_MODE ...` | uma RAM editada usa "ler antes de escrever" | mantenha o estilo de escrita "normal" usado em `tms9918a.v` |
| pino "já usado" ou conflito de tensão no banco de I/O | o `.cst` foi alterado | use LVCMOS33 em todos os pinos do usuário |

## Gravar o bitstream

```bash
openFPGALoader -b tangnano20k impl/pnr/msx1_tang20k.fs      # até desligar
openFPGALoader -b tangnano20k -f impl/pnr/msx1_tang20k.fs   # na flash
```

O Gowin Programmer também funciona: dispositivo GW2AR-18C, operação *SRAM
Program* (até desligar) ou um dos modos de flash (permanente).

## Ferramentas open source

Yosys + nextpnr-himbaechel (Apicula) suportam a família GW2A, mas este projeto
**ainda não foi testado** com elas (SDRAM embutida, OSER10 e ELVDS_OBUF são as
partes que mais provavelmente precisarão de ajuste). Relatos são bem-vindos.
