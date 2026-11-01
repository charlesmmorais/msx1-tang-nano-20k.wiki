*[English](Simulation)*

# Simulação

A máquina inteira pode ser simulada com o [Icarus Verilog](https://steveicarus.github.io/iverilog/):
CPU, ROM, controlador da SDRAM (com um modelo da SDRAM), VDP, PSG, PPI e o
teclado PS/2. O mesmo teste roda no GitHub Actions a cada push e pull request.

## Como rodar

Instale o Icarus Verilog (Linux: `apt install iverilog`; Windows:
`winget install Icarus.Verilog`) e o Python 3. Na raiz do repositório:

```bash
sh sim/run.sh
```

Leva cerca de um minuto e simula ~34 ms de tempo da máquina. Uma execução boa termina assim:

```
ok  : check 0 = 55
...
ok  : interrupt, VDP status = 80
info: 12 RAM accesses, 0 extra wait states (after SDRAM init)
PASS - frame written to sim/frame.ppm
```

## O que é verificado

`sim/make_test_rom.py` gera um pequeno programa Z80 montado à mão
(`sim/test_rom.mem`) que informa os resultados escrevendo em portas de I/O
observadas pelo testbench:

| Verificação | Testa |
|---|---|
| 55, AA | escrita e leitura na RAM (SDRAM, slot 3) |
| 77 | CALL/RET com a pilha na RAM |
| 3C, C3 | escrita na VRAM, endereço de leitura, buffer de leitura antecipada |
| B8 | escrita e leitura de registrador do PSG |
| FE | quadro PS/2 → mapa de teclas → porta B do PPI (ESPAÇO pressionado) |
| F0 | leitura da porta A do PPI (registrador de slots) |
| interrupção | interrupção de quadro do VDP, IM 1, flag de status |
| colisão | dois sprites sobrepostos ligam o flag de colisão |

Ele também monta uma tela em Graphics I (tabuleiro, uma fileira de caixas,
dois sprites sobrepostos) e salva um quadro HDMI em `sim/frame.ppm`. Abra com
qualquer visualizador que leia PPM (GIMP, IrfanView) ou converta:

```bash
python3 -c "from PIL import Image; Image.open('sim/frame.ppm').save('frame.png')"
```

## Arquivos

| Arquivo | Função |
|---|---|
| `sim/tb_top.v` | testbench: clock, estímulo PS/2, verificações, captura do quadro |
| `sim/sdram_model.v` | modelo simples de SDRAM (CAS 2, acusa comandos ilegais) |
| `sim/gowin_stubs.v` | substitutos de rPLL, CLKDIV, OSER10, ELVDS_OBUF |
| `sim/make_test_rom.py` | gera o programa de teste |
| `sim/run.sh` | compila e roda tudo |

## Como acrescentar um teste

1. Acrescente instruções em `sim/make_test_rom.py`; informe um valor com
   `OUT (10h),A`.
2. Acrescente o valor esperado em `expect[]` no `sim/tb_top.v` e ajuste a
   contagem verificada no final.
3. Rode `sh sim/run.sh`.

Ideias: cada modo do VDP comparado com uma imagem de referência, frequência
dos tons do PSG, boot do C-BIOS até ele escrever o logo na VRAM.
