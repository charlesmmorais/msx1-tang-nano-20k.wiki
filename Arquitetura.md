*[English](Architecture)*

# Arquitetura

```
            ┌──────────────────────────── clock do sistema 27 MHz ───────────────────────┐
 PS/2 ─► ps2_decoder ─► msx_keymap ─► PPI porta B      PPI porta A ─► slot_ctrl
                                         │                              │
                                   ┌─────┴──────┐   memória   ┌─────────┴─────────┐
                                   │  Z80 tv80  │◄───────────►│ ROM 48 KB (BSRAM) │ slot 0
                                   │ 3,58 MHz   │             │ RAM 64 KB (SDRAM) │ slot 3
                                   └─────┬──────┘             └───────────────────┘
                                         │ I/O
          ┌──────────────┬───────────────┼───────────────┬──────────────┐
       VDP 98h-99h    PSG A0h-A2h     PPI A8h-ABh     SD 40h-41h
     TMS9918A          AY-3-8910        i8255          porta SPI
   VRAM 16 KB            │                                 │
       │              DAC PDM ─► pino 75               slot microSD
   TMDS + OSER10 ─► HDMI
```

## Clocks

```
cristal 27 MHz ─► rPLL ─► 135 MHz ─────────────► serializadores OSER10 (HDMI)
                             └─► CLKDIV /5 ─► 27 MHz  clock de pixel = clock do sistema
```

- **Um único domínio de clock.** Tudo roda a 27 MHz; não há cruzamento entre
  domínios.
- **Clock enable da CPU** vindo de um acumulador de fase: em média exatamente
  27 MHz × 3579545 / 27000000 = 3,579545 MHz (pulsos a cada 7 ou 8 clocks).
- O **PSG** recebe um a cada dois pulsos da CPU: 1,789773 MHz.
- Os 27 MHz vêm do `CLKDIV` e não do cristal para ficarem alinhados em fase
  com os 135 MHz, como o `OSER10` exige.

## CPU

`src/cpu/tv80/` é o núcleo [tv80](https://github.com/hutch31/tv80) (porte em
Verilog do T80, licença MIT), sem modificações. `src/cpu/tv80_msx.v` é o
`tv80s` com o clock enable exposto. Como num MSX real, todo ciclo M1 (busca
de opcode) ganha um wait state.

## Memória e slots

A porta A do PPI (I/O A8h) escolhe o slot primário de cada página de 16 KB.

| Página | Slot 0 | Slot 1 | Slot 2 | Slot 3 |
|---|---|---|---|---|
| 0000–3FFF | ROM | – | – | RAM |
| 4000–7FFF | ROM | – | – | RAM |
| 8000–BFFF | ROM | – | – | RAM |
| C000–FFFF | – | – | – | RAM |

### Controlador da SDRAM

O GW2AR-18C tem uma SDRAM de 64 Mbit (2M × 32) dentro do encapsulamento,
acessada por portas de nome fixo (`O_sdram_*`, `IO_sdram_dq`).
`src/memory/sdram_ctrl.v`:

- mapeia o endereço do MSX em linha = A15–A10, coluna = A9–A2, byte = A1–A0, banco 0;
- faz um ACTIVATE + READ/WRITE com auto-precharge por acesso, CAS latency 2;
- usa o clock do sistema invertido como clock da SDRAM (os comandos são
  amostrados meio ciclo depois de enviados; o dado lido é capturado 3 clocks
  depois do READ);
- faz refresh a cada 384 clocks (14,2 µs);
- segura a CPU com WAIT até o acesso terminar. Na simulação isso nunca custa
  um wait state depois dos 0,3 ms de inicialização.

## VDP (TMS9918A)

- VRAM de 16 KB em BSRAM de duas portas: **porta A** para a CPU, **porta B**
  para o renderizador.
- **Renderizador por linha:** cada linha do TMS é desenhada numa memória de
  linha (2 × 256 × índice de cor de 4 bits) durante as duas linhas HDMI
  anteriores: 32 blocos (40 no modo texto) com leitura de nome, padrão e cor,
  depois os sprites. No pior caso cerca de 750 dos 1.716 clocks disponíveis.
- **Sprites:** percorre a tabela de atributos em ordem de prioridade; até 4
  por linha, liga o flag e o número do 5º sprite, liga o flag de colisão
  quando dois pixels de sprite se encontram; a cor 0 é transparente mas ainda colide.
- **Saída:** 720×480p (858 × 525 no total, 27 MHz). A imagem de 256×192 é
  dobrada para 512×384 na posição (104, 48); o resto mostra a cor de fundo (R7).
- **Interrupção de quadro** no fim da última linha do TMS.

## PSG (AY-3-8910)

Tons em ce/(16·TP), ruído de um LFSR de 17 bits em ce/(16·NP), envelope de 16
passos em ce/(256·EP) com todas as formas, tabela de volume logarítmica. A
porta A (R14) é entrada (retorna FFh: sem joysticks), a porta B (R15) é saída.

## PPI (i8255)

Porta A: slots. Porta B: colunas do teclado da linha indicada nos bits 0–3 da
porta C. O bit 6 da porta C acende o LED de CAPS (LED 0), o bit 7 é o clique.

## Teclado

`ps2_decoder.v` sincroniza e filtra as linhas PS/2, confere os bits de início,
paridade e parada, transforma os prefixos E0/F0 em flags e descarta um quadro
que pare por mais de ~1 ms. `msx_keymap.v` converte os códigos de
pressionar/soltar na matriz 9 × 8 do MSX (layout internacional).

## Resumo de I/O

| Porta | L/E | Função |
|---|---|---|
| 40h | E / L | SD: envia byte / último byte recebido |
| 41h | E / L | SD: bit 0 seleciona o cartão, bit 1 clock rápido / status |
| 98h | L/E | VDP: dados da VRAM |
| 99h | L/E | VDP: status / controle |
| A0h | E | PSG: endereço do registrador |
| A1h | E | PSG: escrita no registrador |
| A2h | L | PSG: leitura do registrador |
| A8h–ABh | L/E | PPI: portas A, B, C, controle |
