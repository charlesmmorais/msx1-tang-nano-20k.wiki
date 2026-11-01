*[English](Getting-Started)*

# Primeiros Passos

Do clone do repositório até um MSX na tela. Cada passo aponta para uma página
com mais detalhes.

## O que você precisa

- Sipeed **Tang Nano 20K** e um cabo USB-C
- Monitor ou TV HDMI que aceite **720×480p** (quase todos aceitam)
- Um **teclado PS/2** (ou um teclado USB que suporte PS/2 com adaptador passivo)
- Alguns fios, dois resistores e capacitores para o áudio — veja [[Ligações|Ligacoes]]
- **Gowin EDA** (a edição Education, gratuita, é suficiente) — ou só o bitstream, se alguém compilou para você
- **Python 3**, para gerar a imagem da ROM
- **openFPGALoader** ou o Gowin Programmer, para gravar o bitstream

## 1. Baixar o código

```bash
git clone https://github.com/charlesmmorais/msx1-tang-nano-20k
cd msx1-tang-nano-20k
```

## 2. Gerar a imagem da ROM

A ROM não vem no repositório. Baixe o [C-BIOS](https://cbios.sourceforge.net/)
(BIOS de MSX livre, código aberto) e use os arquivos de MSX1:

```bash
python3 tools/make_rom.py cbios_main_msx1.rom cbios_logo_msx1.rom
```

Se você tiver a ROM de sistema original de um MSX1 (32 KB, BIOS + BASIC):

```bash
python3 tools/make_rom.py msx1.rom
```

Isso gera `bios/msx_rom.mem`. A ROM fica **dentro** do bitstream, então toda
vez que mudá-la é preciso compilar de novo.

## 3. Compilar o bitstream

```bash
gw_sh scripts/build.tcl
```

ou abra `msx1_tang20k.gprj` no Gowin IDE. Detalhes: [[Compilação|Compilacao]].

## 4. Ligar o teclado e o áudio

O HDMI e o slot microSD já estão na placa. O teclado PS/2 e a saída de áudio
precisam de alguns fios nas barras laterais: veja [[Ligações|Ligacoes]].

## 5. Gravar

```bash
openFPGALoader -b tangnano20k impl/pnr/msx1_tang20k.fs
```

Isso carrega no FPGA até desligar. Acrescente `-f` para gravar na flash e
iniciar sozinho toda vez que ligar.

## 6. Conferir se funciona

Siga o roteiro de [[Teste na placa|Teste-na-Placa]]: primeiro os LEDs, depois
HDMI, teclado e som.

> O projeto passa na síntese e na simulação do sistema inteiro, mas **ainda
> não foi testado numa placa**. Se algo não funcionar, a página
> [[Teste na placa|Teste-na-Placa]] lista o que verificar, e uma Issue com o
> que você encontrou ajuda todo mundo.
