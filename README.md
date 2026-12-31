# Lume: A Lamparina Perdida

Jogo de plataforma 2D estilo Super Mario World, com cores e arte próprias.
Um jogo de **Fabrício** — **FSV Studio**.

![Menu do jogo](https://raw.githubusercontent.com/fsv95/lume-a-lamparina-perdida/main/lume-pc-menu.png)

## O jogo

- **245 fases** em 42 mundos, 6 fases por mundo temático com **chefão em castelo do tema na 6ª fase**: **Sonhos** e **Pesadelos** primeiro, depois **Doce**, **Aquário**, **Biblioteca**, **Circo**, **Natal**, **Espaço de Papelão**, **Praia de Vidro**, **Floresta de Cogumelos**, **Farol**, **Chuva de Papel**, **Demônios**, **Fantasmas**, **Fantasia**, **Papelão e Giz de Cera**, **Campo**, **Gelo**, **Planície**, **Pomar**, **Céu Estrelado**, **Vulcão**, **Deserto**, **Relógios**, o **Extra** (Caverna dos Ecos, Palco Musical e Castelo do Guardião) e os secretos
- **Mundo de Giz**: 17 mundos de papelão e giz de cera (Sonhos, Pesadelos, Natal, Fantasmas, Doce, Circo, Aquário, Espaço, Biblioteca, Demônios, Praia, Cogumelos, Fantasia, Farol, Chuva, Relógios e Papelão) — canos, blocos, moedas, estrelas, checkpoint, bandeira, castelo e chão de folha de caderno desenhados com giz
- **Menu de mundos organizado**: dois cards grandes, **MUNDO NORMAL** (25 mundos) e **MUNDO DE GIZ** (17 mundos)
- **Dois chefões secretos**: o **Rei Frutinha** (33 frutinhas) e o **Rei das Nuvens** (66 frutinhas)
- **Tudo no tema do mundo**: canos, blocos, nuvens, trampolim, esteira, árvores e inimigos combinando com cada mundo; castelos sem portas nem janelas, um fundo só opaco
- **Chuva de verdade** no Mundo da Chuva e **neve caindo** no Natal
- **Seleção de mundos e fases** em cards grandes em ordem alfabética, sem cadeado, primeira fase de cada mundo liberada
- **Menu e tela de carregamento** com fundo do castelo nas nuvens e botões de madeira em alta qualidade
- **Canos no toque**: um toque no botão CANO entra e sai, com salinhas secretas maiores de 40 moedas
- **5 personagens jogáveis**: Buster (raposa de macacão), Tito (camaleão de boné), Toby (lontra-texugo), Reo (gato calico descalço) e **Caio** (menino de papelão e giz de cera)
- Começa **pequeno e cresce** ao comer fruta; **fruta dourada secreta** transforma no **Pino**
- Grade escalável nos castelos, itens para tacar nos vilões perto dos chefões, frutinha escondida em cada fase e progresso salvo

## Como baixar

Na página de **Releases**:

- **Android**: `LumePlataforma-1.0.76.apk`
- **Windows (instalador)**: `LumePlataforma-1.0.76-Setup.exe` — instala com atalho na área de trabalho e no menu Iniciar
- **Código-fonte**: `LumePlataforma-1.0.76-fonte.zip`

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
- **Caio** — menino de papelão e giz de cera, chapéu de caixa e giz vermelho na mão
- **Pino** — chinchila-coelho verde-água; transformação secreta pela fruta dourada

## Créditos

- **FSV Studio** — Um jogo de Fabrício
- Música do menu: **"Epic Dramatic Adventure"**
- **"Threshold"** — Michael Grubb
- Músicas dos mundos: trilhas originais compostas para o jogo
- Pixel Adventure: **Pixel Frog**
- Four Seasons Tileset: **Analog Studios**
- Efeitos sonoros e trilhas das fases conforme os créditos dentro do jogo

## Código-fonte

O jogo é um HTML único (`lume-plataforma.html`, no ZIP de código-fonte da release),
empacotado no Android via WebView e no Windows via Electron (arquivos em `pc/`).
