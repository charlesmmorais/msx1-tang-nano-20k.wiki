*[English](Wiring)*

# Ligações

HDMI e microSD usam os conectores da placa. Só o **teclado PS/2** e a **saída
de áudio** precisam de fios.

> ⚠️ **Confira os números dos pinos antes.** Os pinos de PS/2 e áudio (76, 77,
> 75) foram escolhidos como GPIOs livres de 3,3 V nas barras laterais, mas
> **não foram verificados numa placa real**. Compare com a pinagem da Sipeed
> para a revisão da sua placa. Se usar outros pinos, troque em
> `constraints/tang_nano_20k.cst` e compile de novo.

## Pinos usados

| Sinal | Pino do FPGA | Onde |
|---|---|---|
| Clock 27 MHz | 4 | na placa |
| Botão de reset S1 | 88 | na placa |
| LEDs 0–5 | 15–20 | na placa (veja [[Teste na placa|Teste-na-Placa]]) |
| HDMI | 33–40 | conector da placa |
| microSD (CLK, CMD, DAT0, DAT3) | 83, 82, 84, 81 | slot da placa |
| PS/2 clock | 76 | barra lateral |
| PS/2 dados | 77 | barra lateral |
| Áudio (PDM) | 75 | barra lateral |

## Teclado PS/2

Conector mini-DIN 6 fêmea, visto **de frente** (onde o plugue entra):

```
      6 [] 5            1  DADOS  -> pino 77 do FPGA
     4      3           3  GND    -> GND
      2    1            4  +5 V   -> 5 V da barra de pinos
                        5  CLOCK  -> pino 76 do FPGA
                        2, 6  sem ligação
```

**Tensão.** O teclado PS/2 é um dispositivo de 5 V e os resistores de pull-up
dele podem colocar 5 V nas linhas de CLOCK e DADOS. Os pinos do FPGA são de
3,3 V. Opções seguras, da melhor para a pior:

1. Um pequeno **conversor de nível bidirecional** (o módulo comum de 4 canais
   com BSS138): lado HV no 5 V e no teclado, lado LV no 3,3 V e no FPGA.
2. Alimentar o teclado com **3,3 V** em vez de 5 V. Muitos teclados funcionam
   assim; alguns não.

Os pinos do FPGA já têm pull-up interno ligado, então não são necessários
resistores extras do lado de 3,3 V.

**Teclados USB:** só funcionam os que ainda falam PS/2, com um adaptador
passivo USB→PS/2 (normalmente teclados mais antigos que vinham com esse adaptador).

### Mapa de teclas

As teclas seguem o **layout internacional do MSX**: os símbolos vêm das teclas
do MSX, não das do PC.

| Tecla do PC | Tecla do MSX |
|---|---|
| Alt esquerdo | GRAPH |
| Alt direito | CODE |
| F1–F5 | F1–F5 |
| F6 | SELECT |
| F7 ou End | STOP |
| Page Up | tecla DEAD |
| Home / Insert / Delete | HOME / INS / DEL |
| Setas | teclas de cursor |

## Áudio

O som sai do pino 75 como um fluxo de 1 bit (PDM). Um filtro RC passa-baixa
transforma isso em áudio, e um capacitor tira o nível DC:

```
pino 75 ──[ 1 kΩ ]──┬──────[ 1 µF ]────► amplificador / entrada de linha (ponta)
                    │
                  [10 nF]
                    │
GND ────────────────┴─────────────────► amplificador / entrada de linha (terra)
```

- 1 kΩ + 10 nF dá um corte em torno de 16 kHz.
- Use caixinhas amplificadas ou uma entrada de linha. **Não ligue fone de
  ouvido direto.**
- A saída leva os três canais do PSG e o clique das teclas.

## microSD

O cartão vai no slot da placa. O FPGA oferece só uma porta SPI simples
(portas de I/O 40h–41h); ainda não há driver de disco, então por enquanto o
cartão não é usado pelo MSX-DOS.
