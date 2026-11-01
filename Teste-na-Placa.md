*[English](Hardware-Testing)*

# Teste na Placa

O projeto passou na síntese e na simulação, mas **ainda não rodou numa
placa**. Esta página é o roteiro para colocá-lo para funcionar. Conte o que
você viu numa [Issue](https://github.com/charlesmmorais/msx1-tang-nano-20k/issues),
mesmo que tudo funcione.

## Antes de começar

- [ ] `bios/msx_rom.mem` gerado a partir do C-BIOS (ou de uma ROM de MSX1) **e
      o bitstream compilado depois disso**. Um bitstream compilado sem uma ROM
      de verdade inicia com lixo.
- [ ] Pinos de PS/2 e áudio conferidos na sua placa (veja [[Ligações|Ligacoes]]).

## Os LEDs

Os seis LEDs da placa indicam o estado (aceso = condição verdadeira):

| LED | Pino | Aceso quando |
|---|---|---|
| 0 | 15 | CAPS está ligado (LED de CAPS do MSX) |
| 1 | 16 | o cartão SD está selecionado |
| 2 | 17 | o Z80 está parado (instrução HALT) |
| 3 | 18 | a SDRAM **ainda não** está pronta |
| 4 | 19 | pisca a cada ~0,6 s: o clock de 27 MHz está rodando |
| 5 | 20 | a máquina está presa em reset |

## Passo a passo

### 1. Gravar o bitstream

```bash
openFPGALoader -b tangnano20k impl/pnr/msx1_tang20k.fs
```

**Esperado:** LED 4 pisca; LEDs 3 e 5 apagados; LED 2 apagado.

### 2. HDMI

**Esperado:** o monitor reconhece um sinal de 720×480. Com o C-BIOS aparece a
tela com o logo do C-BIOS dentro de uma borda.

### 3. Teclado

**Esperado:** apertar CAPS LOCK acende e apaga o LED 0 (o C-BIOS controla o
LED de CAPS). As teclas aparecem na tela onde a BIOS/BASIC aceita digitação.

### 4. Som

**Esperado:** um clique curto a cada tecla. Com uma ROM de MSX BASIC, `BEEP`
ou `PLAY "CDEFGAB"` tocam notas.

### 5. Reset

Aperte o S1. **Esperado:** o LED 5 acende enquanto o botão está apertado e a
máquina reinicia.

## Solução de problemas

| O que aparece | Causa mais provável | O que tentar |
|---|---|---|
| Nenhum LED pisca | bitstream não gravado, ou o PLL não trava | grave de novo; veja a saída do `openFPGALoader` |
| LED 5 sempre aceso | o botão de reset é lido como "apertado": na sua placa o S1 pode dar nível baixo quando apertado | em `src/top.v` troque `btn_sync <= {btn_sync[1:0], btn_s1}` para usar `~btn_s1` e compile de novo |
| LED 3 não apaga | o controlador da SDRAM travou na sequência de inicialização | relate numa Issue (informe a revisão da placa) |
| "Sem sinal" no monitor | o monitor não aceita 480p, cabo, ou pinos do HDMI | tente outro monitor/TV; confira os pinos 33–40 no relatório do build |
| Sinal, mas cor sólida ou lixo | ROM ausente ou errada | gere de novo o `bios/msx_rom.mem` e recompile o bitstream |
| Imagem, mas o LED 2 acende e nada acontece | a CPU executou HALT com interrupções desligadas: em geral ROM errada | confira os arquivos da ROM e a ordem no `make_rom.py` |
| Teclado não responde | pinos errados, teclado precisa de 5 V, ou não suporta PS/2 | veja [[Ligações|Ligacoes]], tente um conversor de nível ou outro teclado |
| Caracteres trocados | layout internacional do MSX | é o esperado: os símbolos seguem as teclas do MSX |
| Sem som | pino errado ou falta o filtro | confira o pino 75 com osciloscópio ou um LED; confira o filtro RC |
| Som com muito chiado | sem filtro passa-baixa | acrescente o filtro de 1 kΩ + 10 nF de [[Ligações|Ligacoes]] |

## O que incluir num relato

- Revisão da placa e como você gravou o bitstream
- Versão do Gowin EDA e qual ROM (versão do C-BIOS / modelo de MSX)
- O estado dos LEDs
- Uma foto da tela, se houver imagem
