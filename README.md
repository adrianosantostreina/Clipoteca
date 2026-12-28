**Português** | [English](README.en.md)

# Clipoteca

Baixe vídeos do YouTube em **MP4** ou só o áudio em **MP3**, com fila de downloads, e ouça e assista no próprio app: pastas,
favoritos, playlists, letra das músicas e rádios. Aplicativo gratuito para Windows, com versão de teste para Mac.

![Clipoteca tocando um vídeo, com a lista de Baixados e a barra do reprodutor](imagens/topo.png)

## [⬇ Baixar a versão mais recente](https://github.com/adrianosantostreina/Clipoteca/releases/latest)

- **Windows:** na página que abrir, baixe o `Clipoteca-Setup-<versão>.exe`.
- **Mac com chip Apple (versão de teste):** o Mac continua na 2.7.0, sem as novidades das versões seguintes. Baixe o
  `Clipoteca-2.7.0-arm64.dmg` na [página da 2.7.0](https://github.com/adrianosantostreina/Clipoteca/releases/tag/2.7.0). Veja [como instalar no Mac](#no-mac-versão-de-teste).

## O que ele faz

- Cola o link e mostra a prévia do vídeo: miniatura, título, canal e duração.
- **MP4** em **Melhor disponível** (a maior resolução em H.264, que no YouTube vai até 1080p) ou em 2160p, 1440p, 1080p, 720p,
  480p ou 360p, conforme o que o vídeo oferece. Para 1440p ou 2160p, escolha a resolução.
- **MP3** em 320, 192 ou 128 kbps.
- **Fila** com progresso, de 1 a 4 downloads ao mesmo tempo, com pausar, continuar, cancelar e tentar de novo.
- **Baixados**: reproduzir dentro do app, abrir no Windows, mostrar na pasta.
- **Pastas**: toca tudo o que está na pasta de downloads, inclusive músicas e vídeos que você mesmo copiou para lá, com
  subpastas.
- **Favoritos** (♥) e **Playlists** com nome; **aleatório** e **repetir**, também na central de mídia do Windows.
- **Organizar**: completa nome, artista, álbum e capa das músicas, com opção de desfazer.
- **Listas** automáticas (mais tocadas, tocadas há pouco e adicionadas há pouco) e **Letra** que acompanha a música.
- **Rádios** ao vivo e a rádio da sua biblioteca, que toca músicas parecidas que já estão no computador.
- **Bandeja do Windows** e **mini player**, para ouvir ou assistir sem a janela grande na frente.
- **Equalizador** com estilos prontos e ajuste próprio, e **barrinhas do som** em várias cores.
- Escolha da pasta de destino (o padrão é `Downloads\Clipoteca`).
- Comando de terminal `clipo`, para automações e assistentes de IA.

Um vídeo por link: baixar playlists e canais do YouTube ainda não é suportado.

A interface e as mensagens do aplicativo são em **português**.

## Requisitos

- Windows 10 ou 11, 64 bits. Para Mac, veja [No Mac](#no-mac-versão-de-teste).
- Conexão com a internet.
- Cerca de 1,5 GB livres em disco para instalar; depois, o app ocupa cerca de 710 MB.
- Não precisa de senha de administrador.

## Instalar

1. Dê dois cliques em `Clipoteca-Setup-<versão>.exe`.
2. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso
   aparece porque o instalador não tem assinatura digital. Se quiser, [confira o arquivo](#conferir-o-arquivo-baixado) antes.
3. Siga o assistente. Duas opções vêm desmarcadas: atalho na Área de Trabalho e adicionar o comando `clipo` ao PATH.
4. No fim, o instalador baixa o [yt-dlp](https://github.com/yt-dlp/yt-dlp) e o [FFmpeg](https://ffmpeg.org/), que fazem o
   download e a conversão (cerca de **230 MB**; pode levar alguns minutos). Se falhar, ele pergunta se quer tentar de novo.
   Respondendo "Não", a instalação termina e o app oferece o botão **Baixar agora** na primeira abertura.

O app é instalado só para o seu usuário, em `%LOCALAPPDATA%\Clipoteca`.

## No Mac (versão de teste)

Para Mac com chip Apple (M1 ou mais novo) e macOS 13 ou mais novo. O app e os programas que ele baixa ocupam cerca de 510 MB.

1. Na [página da 2.7.0](https://github.com/adrianosantostreina/Clipoteca/releases/tag/2.7.0), baixe o arquivo `Clipoteca-2.7.0-arm64.dmg`, abra e arraste o **Clipoteca** para **Applications**
   (Aplicativos).
2. Abra o Clipoteca. O Mac vai bloquear, porque o app não tem a assinatura paga da Apple. Clique em **OK**, e não em **Mover para
   o Lixo**. Se quiser, [confira o arquivo](#conferir-o-arquivo-baixado) antes de continuar.
3. Vá em **Ajustes do Sistema → Privacidade e Segurança**, role até **Segurança** e clique em **Abrir Mesmo Assim**, ao lado do
   nome do Clipoteca. O botão fica ali por cerca de uma hora depois da tentativa.
4. Confirme e digite a senha do Mac. Das próximas vezes, o app abre normalmente; ao instalar uma versão nova, repita os passos 2
   a 4.
5. Na primeira abertura, clique em **Baixar agora** para o app baixar o yt-dlp e o FFmpeg.

Num Mac de empresa ou escola, o administrador pode ter desativado essa opção.

O que muda em relação ao Windows:

- O botão vermelho **esconde** a janela, e a música e os downloads continuam; clique no ícone do Dock para voltar. Para encerrar,
  use **Cmd+Q**.
- No lugar da bandeja, clique com o botão direito no ícone do Dock: **Reproduzir/Pausar**, **Anterior**, **Próxima** e **Mini
  player**.
- O comando `clipo` ainda não existe no Mac.
- O FFmpeg vem das [compilações de Martin Riedl](https://ffmpeg.martin-riedl.de/).

Para desinstalar, encerre o app e arraste o **Clipoteca** de Aplicativos para o Lixo. Para apagar também o histórico, os favoritos,
as playlists, o yt-dlp e o FFmpeg, apague a pasta `~/Library/Application Support/Clipoteca`. Os seus vídeos continuam em
`Downloads/Clipoteca`.

## Como usar

1. Em **Baixar**, cole o link do vídeo (botão **Colar**) e clique em **Analisar**.
2. Escolha **MP4** ou **MP3**, a qualidade e a pasta, e clique em **Baixar**.
3. Acompanhe em **Fila**. Quando terminar, o arquivo aparece em **Baixados**.

![Tela Baixar com a prévia do vídeo: miniatura, título, canal, MP4 ou MP3 e qualidade](imagens/baixar.png)

![Fila com um MP3 baixando](imagens/fila.png)

### Reprodutor

Em **Baixados**, **Reproduzir** toca o vídeo ou o áudio numa barra na base da janela, que continua tocando enquanto você muda
de tela. Clique no mini-vídeo para expandir. Quando a faixa termina, a próxima começa sozinha.

| Tecla | Ação |
| --- | --- |
| Espaço | pausar ou continuar |
| ← / → | voltar ou avançar 5 segundos |
| M | tirar ou devolver o som |
| F | tela cheia |
| Esc | recolher |

**Anterior** e **Próxima** (na barra, no mini player, na bandeja e nas teclas de mídia do teclado) andam pela lista de onde a
faixa veio: a pasta aberta, os favoritos, a playlist ou, em **Baixados**, os itens do mesmo tipo (música com música, vídeo com
vídeo). Na barra ficam também **aleatório** e **repetir** (desligado, todas ou uma).

### Pastas, favoritos e playlists

![Playlist aberta com três músicas](imagens/playlists.png)

- **Pastas** mostra a pasta de downloads e as subpastas dela: entre numa pasta com um clique e volte com **Voltar um nível**.
  Tocar um arquivo toca a pasta inteira, a partir dele. Formatos: MP3, M4A, AAC, FLAC, OGG, Opus e WAV (áudio), MP4 e WebM
  (vídeo).
- **Adicionar pasta** mostra outras pastas de música do computador sem copiar nada. O Clipoteca só lê essas pastas: não altera nem
  apaga os arquivos delas.
- O **♥** de cada faixa (e o da barra do reprodutor) guarda em **Favoritos**; **Tocar todos** toca a lista.
- O **+** adiciona a uma playlist. Em **Playlists**, crie, renomeie e apague as suas listas; apagar uma playlist não apaga os
  arquivos.
- Se um arquivo for movido ou apagado, ele some de Baixados e aparece como **Arquivo não encontrado** em Favoritos e Playlists,
  de onde sai com **Remover**.

### Organizar, listas e letra

- **Organizar** procura nome, artista, álbum e capa e grava dentro do arquivo; o som e o nome do arquivo não mudam. Você confere e
  escolhe o que gravar. **Corrigir downloads novos sozinho** vem ligado e só grava quando há certeza. **Completar as músicas que já estão na
  pasta** vem desligado e preenche só o que está vazio. O que foi gravado sozinho pode ser desfeito.
- **Listas** mostra as mais tocadas, as tocadas há pouco e as adicionadas há pouco.
- **Letra** mostra a letra da música que está tocando. Quando ela tem os tempos, a linha certa fica em destaque; clique numa linha
  para ir até ela.

### Rádios e músicas parecidas

- **Rádios** toca emissoras ao vivo, por nome ou estilo. O **♥** guarda em **Minhas rádios**.
- **Tocar parecidas com esta música**, no botão **⋯** de cada faixa, e a **Rádio da biblioteca** tocam só músicas que já estão no seu
  computador. O app não baixa as sugestões.
- O [ListenBrainz](https://listenbrainz.org/) é opcional e gratuito: registra na sua conta o que você ouve. Em **Configurações**, cole
  o código da sua conta.

### Bandeja

O Clipoteca fica **sempre na barra de tarefas** (janela grande, mini player ou minimizado). **Minimizar** é o minimizar normal
do Windows: o botão fica na barra e a música e os downloads continuam. Ao passar o mouse sobre o botão na barra, a miniatura
ganha **Anterior**, **Reproduzir/Pausar** e **Próxima**.

A **bandeja**, perto do relógio (no Windows 11 o ícone pode ficar na setinha **^**), segue ali o tempo todo: um clique no ícone
abre a janela, e o botão direito traz **Pausar/Reproduzir**, **Anterior**, **Próxima**, **Mini player**, **Abrir o Clipoteca** e
**Sair**. Só o **✕ do mini player** (ou Alt+F4 nele) esconde o app na bandeja, tocando; da primeira vez aparece um aviso. O **X**
da janela grande continua encerrando o app.

### Mini player

| Música | Vídeo |
| --- | --- |
| ![Mini player com música](imagens/mini-musica.png) | ![Mini player com vídeo](imagens/mini-video.png) |

O botão **Mini player** da barra do reprodutor transforma a janela numa janelinha, com a capa ou o vídeo. Arraste por qualquer
ponto que não seja botão. É compacto: capa quadrada ao lado do título e dos controles. O alfinete deixa a janelinha por cima
das outras (alguns jogos em tela cheia ficam por cima mesmo assim); as setas voltam à janela grande; o ✕ esconde na bandeja.

### Barrinhas e equalizador

![Equalizador no estilo Rock](imagens/equalizador.png)

As **barrinhas do som** aparecem na barra do reprodutor e no mini player. Clique nelas para trocar a cor (Coral, Ciano, Verde,
Roxo, Amarelo, Branco, **Pela capa** ou **Por altura**). Em **Configurações** dá para escolher a cor ou desligá-las.

Em **Equalizador**, escolha um estilo (Neutro, Pop, Rock, Jazz, EDM, Eletrônico, Clássico, R&B, Acústico) ou **Personalizado**,
com cinco faixas, **Grave** e **Surround**. Vale para músicas e vídeos tocados no app; os arquivos baixados não mudam.

### MP4 acima de 1080p

O YouTube oferece o codec H.264 só até 1080p. Em 1440p e 2160p o arquivo vem em outro codec (VP9 ou AV1), que pode não abrir em
aparelhos e programas mais antigos. O app avisa antes de baixar.

## Se um download parar de funcionar

O YouTube muda com frequência. Vá em **Configurações → Atualizar yt-dlp** e tente de novo. Depois de muitos downloads seguidos, o
YouTube pode recusar pedidos por um tempo: espere um pouco e repita.

## Usar pelo terminal

O `clipo.exe` fica na pasta do app. Se você não marcou a opção do PATH, use o caminho completo:
`& "$env:LOCALAPPDATA\Clipoteca\clipo.exe" doctor` (PowerShell).

| Comando | O que faz |
| --- | --- |
| `clipo info <link>` | mostra os dados do vídeo, sem baixar |
| `clipo download <link...>` | baixa um ou mais vídeos |
| `clipo update` | atualiza o yt-dlp |
| `clipo doctor` | confere os programas e mostra as versões |
| `clipo deps` | baixa o yt-dlp e o FFmpeg que faltarem |
| `clipo --help` | mostra a ajuda |

| Opção do `download` | Valores | Padrão |
| --- | --- | --- |
| `-f`, `--format` | `mp4` ou `mp3` | `mp4` |
| `-q`, `--quality` | mp4: `best`, `2160`, `1440`, `1080`, `720`, `480`, `360`; mp3: `320`, `192`, `128` | `best` (mp4) ou `192` (mp3) |
| `-o`, `--out` | pasta de destino | `Downloads\Clipoteca` |
| `-c`, `--concurrency` | de 1 a 4 downloads ao mesmo tempo | `2` |
| `--quiet` | não mostra o progresso | desligado |

Exemplo (ponha o link entre aspas, porque o terminal interpreta o `&`):

```powershell
clipo download "https://www.youtube.com/watch?v=jNQXAC9IVRw" --format mp3 --out C:\Musicas
```

A saída padrão traz só JSON, uma linha por resultado; o progresso vai para a saída de erro. Códigos de saída: `0` sucesso, `1`
falha, `2` uso incorreto, `3` faltam os programas, `130` interrompido.

## Atualizar

Baixe o instalador novo e execute por cima. O histórico, as configurações e os programas já baixados são mantidos.

Se o Clipoteca estiver aberto (a janela, o ícone na bandeja ou um `clipo` rodando no terminal), o instalador pergunta **"O Clipoteca está aberto.
Fechar e continuar?"**. Respondendo "Sim", um download em andamento é interrompido e volta como **Pausado** na próxima vez que
você abrir o app; um `clipo download` em execução é encerrado com erro. Numa instalação silenciosa (sem janelas de pergunta), o
app aberto é fechado sem perguntar. Se você responder "Não", a instalação fica como estava. Se o app não puder ser fechado, a
instalação também fica como estava, embora um download possa já ter sido interrompido: feche o app e tente de novo.

## Desinstalar

**Configurações do Windows → Aplicativos → Aplicativos instalados → Clipoteca → Desinstalar** (no Windows 10: **Aplicativos →
Aplicativos e recursos**). Isso remove o app, o yt-dlp e o FFmpeg. Os seus vídeos e o histórico (`%APPDATA%\Clipoteca`) continuam
no computador.

A partir da versão 2.4.0, se o Clipoteca estiver aberto, o desinstalador também oferece fechá-lo antes de continuar; numa
desinstalação silenciosa, fecha sem perguntar. Um download em andamento é interrompido e volta como **Pausado** se você instalar o
app de novo; um `clipo download` em execução é encerrado com erro. Se você responder "Não", nenhum arquivo é removido. Se o app não
puder ser fechado, nenhum arquivo é removido, embora um download possa já ter sido interrompido; na desinstalação silenciosa, ela
termina com erro e sem mensagem. Feche o app e tente de novo. Na 2.2.0, feche o app antes de desinstalar.

## Conferir o arquivo baixado

A página da versão mostra o código SHA-256 do instalador. No PowerShell, na pasta do download:

```powershell
Get-FileHash .\Clipoteca-Setup-*.exe -Algorithm SHA256
```

No Mac, use o Terminal: `shasum -a 256 ~/Downloads/Clipoteca-*.dmg`.

O código mostrado deve ser igual ao da página da versão (maiúsculas ou minúsculas não importam). Na 2.7.0, ele está no arquivo
`SHA256SUMS.txt`.

## Dúvidas e problemas

Abra uma [issue](https://github.com/adrianosantostreina/Clipoteca/issues), em português ou inglês. Informe a versão do Windows ou
do macOS, o que você fez e a mensagem que apareceu.

## Créditos das imagens

As telas mostram trechos e miniaturas destes vídeos do canal [Blender](https://www.youtube.com/@BlenderOfficial) no YouTube,
publicados ali com a [licença Creative Commons Atribuição](https://support.google.com/youtube/answer/2797468?hl=pt-BR):

- [Big Buck Bunny](https://www.youtube.com/watch?v=aqz-KE-bpKQ)
- [Caminandes 3: Llamigos](https://www.youtube.com/watch?v=SkVqJ1SGeL0)
- [Cosmos Laundromat](https://www.youtube.com/watch?v=Y-rmzh0PI3c)
- [Glass Half](https://www.youtube.com/watch?v=lqiN98z6Dak)
- [Hero](https://www.youtube.com/watch?v=pKmSdY56VtY)

## Serviços que o app consulta

Para completar os dados, mostrar a letra e encontrar rádios, o app consulta serviços gratuitos da internet, enviando só o necessário
para a busca, como o nome da música e do artista: [Deezer](https://www.deezer.com/), [iTunes](https://www.apple.com/itunes/),
[LRCLIB](https://lrclib.net/), [ListenBrainz](https://listenbrainz.org/), [MusicBrainz](https://musicbrainz.org/) e
[Radio Browser](https://www.radio-browser.info/). O que você ouve só é registrado no ListenBrainz se você conectar a sua conta.

## Programas de terceiros

| Programa | Licença | Como chega ao seu computador |
| --- | --- | --- |
| [Electron](https://www.electronjs.org/), com o Chromium e as bibliotecas que o acompanham (inclusive o `ffmpeg.dll` do Chromium) | MIT e outras; textos em `LICENSE.electron.txt` e `LICENSES.chromium.html`, na pasta do app | dentro do instalador |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | código sob The Unlicense; o `yt-dlp.exe` distribuído é GPLv3+ | baixado da página oficial do projeto |
| Programas [FFmpeg](https://ffmpeg.org/) (`ffmpeg.exe` e `ffprobe.exe`) | GPL | baixados das [compilações do BtbN](https://github.com/BtbN/FFmpeg-Builds); não vão dentro do instalador |
| Fontes [Inter](https://rsms.me/inter/), [Outfit](https://github.com/Outfitio/Outfit-Fonts) e [Space Grotesk](https://github.com/floriankarsten/space-grotesk) | SIL Open Font License | dentro do instalador |

## Uso responsável

Baixe apenas conteúdo que você tem direito de baixar. Respeite os Termos de Serviço do YouTube e dos demais sites e os direitos
autorais.

O Clipoteca é um projeto independente, sem vínculo, apoio ou autorização do YouTube ou do Google. YouTube é marca do Google LLC.

## Termos

Gratuito para uso. Todos os direitos reservados. O programa é fornecido como está, sem garantias.

© 2026 Adriano Santos
