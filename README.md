# Lume: A Lamparina Perdida

Jogo de plataforma 2D estilo Super Mario World, com cores e arte próprias.

Um jogo de **Fabrício** — **FSV Studio**.

![Menu do jogo](lume-pc-menu.png)

## O jogo

- **26 fases** em 6 mundos, com mapa separado por mundos: clique no mundo e só então aparecem as fases dele
- **4 personagens jogáveis**: Buster, Tito, Toby e Reo
- Começa **pequeno e cresce** ao comer fruta, igual ao Mario
- **Fruta dourada secreta** transforma o herói no **Pino**, que plana, nada melhor e come inimigos pequenos
- Canos coloridos com **salinhas secretas** e cano preto super secreto
- Itens para **pegar e tacar nos vilões**: casco, bomba, pedra e estrela bumerangue
- Inimigos só nas fases do tema de cada um: musicais no Palco Musical, gelo no gelo, mar no mar
- **Caverna dos Ecos** e **Palco Musical**, com chão de teclas de piano e bloco musical
- Chefões com barra de vida, clima mudando na fase (chuva, vento, entardecer) e fundos dinâmicos
- Frutinha azul escondida em cada fase, checkpoint de lamparina e progresso salvo

## Como baixar

Na página de **Releases**, versão **1.0.50**:

- **Android**: `LumePlataforma-1.0.50.apk`
- **Windows (instalador)**: `LumePlataforma-1.0.50-Setup.exe` — instala com atalho na área de trabalho e no menu Iniciar
- **Windows (portátil)**: `LumePlataforma-1.0.50-PC.zip` — extraia e abra o `Lume.exe`

> O instalador não tem assinatura digital, então o Windows SmartScreen pode avisar na primeira abertura: clique em "Mais informações" e depois "Executar assim mesmo".

## Controles

### Celular

Botões na tela: mover, correr, pular (toque de novo no ar para pulo duplo), atacar, esquiva e cano.

Tamanho, transparência e tema dos botões são ajustáveis nas Configurações.

### Computador

- **Setas ou A/D** — andar
- **Espaço, W ou seta para cima** — pular (de novo no ar: pulo duplo)
- **Shift ou X** — correr
- **J ou C** — atacar / pegar e tacar item
- **K ou V** — esquiva
- **Seta para baixo ou S** — entrar no cano / agachar
- **Esc** — pausa
- **F11** — tela cheia / janela
- **Controle (gamepad)** também funciona: analógico ou direcional, A pula, X ataca, B esquiva, Y corre, Start pausa
- Mouse nos menus

## Personagens

- **Buster** — raposinha laranja de lenço vermelho e macacão azul; ataque de rabada e capa amarela
- **Tito** — camaleão azul de boné vermelho e capa amarela; linguada longa e estrela do boné
- **Toby** — lontra-texugo marrom de lenço laranja; redemoinho de água do cantil
- **Reo** — gato calico descalço; ataque de arranhão e especial giro de garras
- **Pino** — chinchila-coelho verde-água; transformação secreta pela fruta dourada

## Créditos

- **FSV Studio** — Um jogo de Fabrício
- Música do menu: **Epic Dramatic Adventure**
- **Pixel Drift** — Pecan Pie
- **Bit Shift** — Kevin MacLeod
- **Threshold** — Michael Grubb
- Trilhas das fases: pacote **PC-98 VN BGM**
- Pixel Adventure: **Pixel Frog**
- Four Seasons Tileset: **Analog Studios**
- Efeitos sonoros e trilhas das fases conforme os créditos dentro do jogo

## Código-fonte

O jogo é um HTML único (`lume-plataforma.html`, no ZIP de código-fonte da release), empacotado no Android via WebView e no Windows via Electron (arquivos em `pc/`).
