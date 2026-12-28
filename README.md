# Widget de barra de tarefas para Spotify

Controle o app desktop do Spotify direto da barra de tarefas do Windows 11. Não pede login e não usa a API do Spotify.

**[Baixar a versão mais recente](https://github.com/rdfonse-lab/widget-barra-spotify/releases/latest)**

> Projeto independente, sem vínculo com o Spotify. "Spotify" é marca da Spotify AB.

## O que ele faz

- Mostra a música, o artista e a capa.
- Toca, pausa, avança, volta, repete, liga o aleatório e curte.
- Em clipes, mostra o vídeo acima do widget, sem interromper o áudio.
- Aceita atalhos de teclado configuráveis.
- Aparece quando o Spotify tem uma música carregada e some quando ele fecha.

## Requisitos

- Windows 11 de 64 bits (x64).
- App desktop do Spotify. Não funciona com o Spotify no navegador.

Não precisa instalar o .NET.

## Instalar ou atualizar

1. Baixe `SpotifyDesktopWidget.zip` na [página de versões](https://github.com/rdfonse-lab/widget-barra-spotify/releases/latest).
2. Extraia a pasta inteira.
3. Execute `Instalar.bat`. O widget passa a abrir junto com o Windows.
4. Abra o Spotify e toque uma música.

O programa não tem assinatura digital, então o Windows pode mostrar um aviso do SmartScreen. O SHA-256 do zip está nas notas de cada versão, para você conferir o arquivo baixado.

Para remover, execute `Desinstalar.bat`.

## Como usar

Clique com o botão direito no widget para mudar o visual, os atalhos e a miniatura de vídeo.

## Limites conhecidos

- **Idioma:** testado com o Spotify em português. Em outros idiomas, a miniatura de vídeo pode não abrir.
- **Podcasts com vídeo:** ainda não testados.
- **Música já salva:** o coração abre a lista de playlists do Spotify, em vez de descurtir.
- **Spotify só na bandeja:** o botão de curtir fica desativado.
- **Atualizações do Spotify:** podem quebrar o botão de curtir e a miniatura.

## Créditos

Adaptado, com autorização, de um widget criado por um colega para o Spotify no navegador.

Este repositório contém apenas o instalador. O código-fonte não está publicado aqui.
