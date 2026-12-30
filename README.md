# Lume: A Lamparina Perdida

Jogo de plataforma 2D estilo Super Mario World, com cores e arte próprias.
Um jogo de **Fabrício** — **FSV Studio**.

![Menu do jogo](https://raw.githubusercontent.com/fsv95/lume-a-lamparina-perdida/main/lume-pc-menu.png)

## O jogo

- **83 fases** em 22 mundos: **Sonhos**, **Pesadelos**, **Doce**, **Aquário**, **Biblioteca**, **Circo**, **Natal**, **Espaço de Papelão**, **Praia de Vidro**, **Floresta de Cogumelos**, **Farol** e **Chuva de Papel**, mais os **Mundos 1 a 8** (Campo, Mar e Gelo, Planície, Estações, Céu Estrelado, Vulcão, Deserto Dourado e Fábrica de Relógios) e o **Extra** (Caverna dos Ecos e Palco Musical)
- **Dois chefões secretos**: o **Rei Frutinha** e o **Rei das Nuvens**, abertos juntando as frutinhas escondidas
- **Inimigos em toda a fase**: nada de trecho vazio, cada mundo com os vilões do seu tema, incluindo voadores
- **A primeira fase de cada mundo já vem liberada**: escolha por onde começar, sem precisar destravar mundo por mundo
- **Mapa por mundos**: escolha o mundo e depois a fase, em cards grandes com progresso, moedas, estrela, coroa e frutinha
- **Plataformas novas em pixel art**, com visual próprio de cada mundo — nuvem, bolo, livro, coral, palco, pinheiro de neve, papelão, piano e muito mais — e trampolim novo
- **4 personagens jogáveis**: Buster (raposa de macacão), Tito (camaleão de boné), Toby (lontra-texugo) e Reo (gato calico descalço)
- Começa **pequeno e cresce** ao comer fruta, igual ao Mario
- **Fruta dourada secreta** transforma o herói no **Pino**, que plana, nada melhor e come inimigos pequenos
- Canos coloridos com **salinhas secretas** e cano preto super secreto
- Itens para **pegar e tacar nos vilões**: casco, bomba, pedra e estrela bumerangue
- Chefões com barra de vida, clima mudando na fase (chuva, vento, entardecer) e fundos dinâmicos
- Frutinha azul escondida em cada fase, checkpoint de lamparina e progresso salvo

## Como baixar

Na página de **Releases**:

- **Android**: `LumePlataforma-1.0.66.apk`
- **Windows (instalador)**: `LumePlataforma-1.0.66-Setup.exe` — instala com atalho na área de trabalho e no menu Iniciar
- **Código-fonte**: `LumePlataforma-1.0.66-fonte.zip`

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

- **Buster** — raposinha laranja de lenço vermelho e macacão azul; ataque de rabada
- **Tito** — camaleão azul de boné vermelho; linguada longa e estrela do boné
- **Toby** — lontra-texugo marrom de lenço laranja; redemoinho de água do cantil
- **Reo** — gato calico de macacão verde-azulado e bolsa, descalço; ataque de arranhão e giro de garras
- **Pino** — chinchila-coelho verde-água; transformação secreta pela fruta dourada

## Créditos

- **FSV Studio** — Um jogo de Fabrício
- Música do menu: **"Epic Dramatic Adventure"**
- **"Pixel Drift"** — Pecan Pie
- **"Bit Shift"** — Kevin MacLeod
- **"Threshold"** — Michael Grubb
- Músicas das fases: **PC-98 VN BGM Pack**
- Pixel Adventure: **Pixel Frog**
- Four Seasons Tileset: **Analog Studios**
- Efeitos sonoros e trilhas das fases conforme os créditos dentro do jogo

## Código-fonte

O jogo é um HTML único (`lume-plataforma.html`, no ZIP de código-fonte da release),
empacotado no Android via WebView e no Windows via Electron (arquivos em `pc/`).
