*[English](Roadmap)*

# Roadmap

## Agora

1. **Dar boot no C-BIOS numa placa real** e corrigir o que aparecer
   ([[Teste na placa|Teste-na-Placa]]).
2. Confirmar na placa os pinos de PS/2 e áudio e atualizar a documentação.

## Em seguida

3. **Cartuchos:** carregar uma ROM (do microSD ou da flash) no slot 1, com os
   mappers de MegaROM mais comuns (ASCII 8/16, Konami, Konami SCC).
4. **Disco:** driver Nextor para a porta SPI do SD, para o MSX-DOS usar o cartão.
5. **Joystick:** porta DB9 nas portas A/B do PSG.
6. **Cassete:** entrada de áudio no bit 7 da porta A do PSG.

## Depois

7. Limites de temporização de acesso à VRAM no VDP, para software que depende deles.
8. Som SCC, FM (YM2413 / MSX-MUSIC).
9. MSX2 (VDP V9938, memory mapper, RTC).

## Testes

- Mais testes de simulação: cada modo do VDP comparado com uma imagem de
  referência, frequências do PSG, boot do C-BIOS até ele escrever o logo.
- Testar as ferramentas open source (Yosys + nextpnr-himbaechel).

Quer ajudar? Veja o
[CONTRIBUTING.md](https://github.com/charlesmmorais/msx1-tang-nano-20k/blob/main/CONTRIBUTING.md)
e rode `sh sim/run.sh` antes de enviar mudanças no RTL.
