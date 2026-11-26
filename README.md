**Português** | [English](README.en.md)

# Clipoteca

Baixe vídeos do YouTube em **MP4** ou só o áudio em **MP3**, com fila de downloads e reprodutor embutido. Aplicativo para Windows,
gratuito.

## [⬇ Baixar a versão mais recente](https://github.com/adrianosantostreina/Clipoteca/releases/latest)

Na página que abrir, baixe o arquivo `Clipoteca-Setup-<versão>.exe`.

## O que ele faz

- Cola o link e mostra a prévia do vídeo: miniatura, título, canal e duração.
- **MP4** em **Melhor disponível** (a maior resolução em H.264, que no YouTube vai até 1080p) ou em 2160p, 1440p, 1080p, 720p,
  480p ou 360p, conforme o que o vídeo oferece. Para 1440p ou 2160p, escolha a resolução.
- **MP3** em 320, 192 ou 128 kbps.
- **Fila** com progresso, de 1 a 4 downloads ao mesmo tempo, com pausar, continuar, cancelar e tentar de novo.
- **Concluídos**: reproduzir dentro do app, abrir no Windows, mostrar na pasta.
- Escolha da pasta de destino (o padrão é `Downloads\Clipoteca`).
- Comando de terminal `clipo`, para automações e assistentes de IA.

Um vídeo por link: playlists e canais ainda não são suportados.

A interface e as mensagens do aplicativo são em **português**.

## Requisitos

- Windows 10 ou 11, 64 bits.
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

## Como usar

1. Em **Baixar**, cole o link do vídeo (botão **Colar**) e clique em **Analisar**.
2. Escolha **MP4** ou **MP3**, a qualidade e a pasta, e clique em **Baixar**.
3. Acompanhe em **Fila**. Quando terminar, o arquivo aparece em **Concluídos**.

### Reprodutor

Em **Concluídos**, **Reproduzir** toca o vídeo ou o áudio numa barra na base da janela, que continua tocando enquanto você muda
de tela. Clique no mini-vídeo para expandir.

| Tecla | Ação |
| --- | --- |
| Espaço | pausar ou continuar |
| ← / → | voltar ou avançar 5 segundos |
| M | tirar ou devolver o som |
| F | tela cheia |
| Esc | recolher |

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

## Desinstalar

**Configurações do Windows → Aplicativos → Aplicativos instalados → Clipoteca → Desinstalar** (no Windows 10: **Aplicativos →
Aplicativos e recursos**). Isso remove o app, o yt-dlp e o FFmpeg. Os seus vídeos e o histórico (`%APPDATA%\Clipoteca`) continuam
no computador.

## Conferir o arquivo baixado

A página da versão traz também o `SHA256SUMS.txt`. No PowerShell, na pasta do download:

```powershell
Get-FileHash .\Clipoteca-Setup-*.exe -Algorithm SHA256
```

O código mostrado deve ser igual ao do `SHA256SUMS.txt` (maiúsculas ou minúsculas não importam).

## Dúvidas e problemas

Abra uma [issue](https://github.com/adrianosantostreina/Clipoteca/issues), em português ou inglês. Informe a versão do Windows, o
que você fez e a mensagem que apareceu.

## Programas de terceiros

| Programa | Licença | Como chega ao seu computador |
| --- | --- | --- |
| [Electron](https://www.electronjs.org/), com o Chromium e as bibliotecas que o acompanham (inclusive o `ffmpeg.dll` do Chromium) | MIT e outras; textos em `LICENSE.electron.txt` e `LICENSES.chromium.html`, na pasta do app | dentro do instalador |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | código sob The Unlicense; o `yt-dlp.exe` distribuído é GPLv3+ | baixado da página oficial do projeto |
| Programas [FFmpeg](https://ffmpeg.org/) (`ffmpeg.exe` e `ffprobe.exe`) | GPL | baixados das [compilações do BtbN](https://github.com/BtbN/FFmpeg-Builds); não vão dentro do instalador |
| Fontes [Inter](https://rsms.me/inter/) e [Outfit](https://github.com/Outfitio/Outfit-Fonts) | SIL Open Font License | dentro do instalador |

## Uso responsável

Baixe apenas conteúdo que você tem direito de baixar. Respeite os Termos de Serviço do YouTube e dos demais sites e os direitos
autorais.

O Clipoteca é um projeto independente, sem vínculo, apoio ou autorização do YouTube ou do Google. YouTube é marca do Google LLC.

## Termos

Gratuito para uso. Todos os direitos reservados. O programa é fornecido como está, sem garantias.

© 2026 Adriano Santos
