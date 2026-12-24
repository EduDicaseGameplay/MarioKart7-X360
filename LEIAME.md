# MarioKart7-X360

*[English](README.md) | Português*

Port nativo e não oficial de **Mario Kart 7** (Nintendo 3DS) para Xbox 360, **em desenvolvimento**.

Não é um emulador de 3DS. O jogo é traduzido a partir da sua própria cópia para um `.xex` nativo, que roda direto no Xbox 360, com os gráficos, o som e o controle do próprio console. As duas telas do 3DS aparecem lado a lado na TV. Versão-base: a europeia, com a atualização oficial 1.2.

**Estado:** já dá para jogar bem num Xbox 360 de verdade, perto de 60 fps nas corridas. Também já jogamos em dois, pela internet, duas pistas inteiras, cada um no seu console. Ainda estou testando o resto do jogo. Por enquanto esta página só mostra o projeto: ainda não há código nem download aqui.

**Nenhum dado do jogo é ou será incluído:** nada de ROM, arquivos do jogo, chaves ou recursos da Nintendo. É preciso ter a sua própria cópia. Por favor, não me peça ROMs.

## Capturas

| | |
|---|---|
| ![Menu principal](screenshots/01-main-menu.jpg) | ![Maka Wuhu](screenshots/02-maka-wuhu.jpg) |
| ![Maple Treeway](screenshots/03-maple-treeway.jpg) | ![Mushroom Gorge](screenshots/04-mushroom-gorge.jpg) |
| ![DK Pass](screenshots/05-dk-pass.jpg) | ![Batalha de Balões](screenshots/06-balloon-battle.jpg) |

*A versão de Xbox 360 rodando em 720p no emulador Xenia.*

## Recursos

- Até 720p, com ajuste automático para manter o jogo fluido
- 9 idiomas, incluindo português do Brasil
- Multijogador entre consoles, em casa ou pela internet (feito para 2 a 8 jogadores; testado com 2 em consoles de verdade)

## Controles

- A = acelera, B = freia, RB/RT = derrapa, LT = item, analógico esquerdo = direção, Start = pausa.
- R3 troca a posição das telas. Segure LB para tocar na tela: o analógico direito move o cursor e o A toca.
- Segure por 2 segundos: Back + X muda a resolução e Back + Start sai do jogo. Segure Back + Y para trocar o idioma.

## Multijogador

Entre em **Multijogador Local** no jogo, mesmo pela internet. Em casa não precisa configurar nada. Pela internet, quem cria o grupo abre a porta UDP 47340, e os outros põem o IP público dele no `mk7_online.txt`. Todos precisam da mesma versão.

## Achou um defeito?

Abra uma [issue](../../issues) e conte o que estava fazendo. O arquivo `mk7.log`, ao lado do `default.xex`, ajuda muito. Se você jogou em rede, apague antes as linhas que começam com `online:`, porque elas têm endereços IP.

## Créditos

- [Clockwork](https://github.com/watchmakerers/clockwork), de watchmakerers (MIT): o recompilador e o runtime em que este port se baseia
- [New Super Mario Bros. 2 Recompiled](https://github.com/Okxmir/new-super-mario-bros-2-recompiled) e [Luigi's Mansion 2 Recompiled](https://github.com/Okxmir/luigis-mansion-2-recompiled), de Okxmir (MIT)
- Project Dark Moon, de ILIuIcIaI (MIT)
- [citra_system_archives](https://github.com/B3n30/citra_system_archives), de B3n30 (GPL-2.0): usado no PC na hora de montar o port
- [3dbrew](https://www.3dbrew.org), pela documentação dos formatos de arquivo

Mario Kart 7, Mario e Nintendo 3DS são marcas da Nintendo. Projeto de fã, sem vínculo com a Nintendo e sem o apoio dela.
