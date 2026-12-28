# Widget de barra de tarefas para Spotify

Controle o app desktop do Spotify direto da barra de tarefas do Windows 11. Não pede login e não usa a API do Spotify.

![Widget do Spotify na barra de tarefas, com um vídeo aberto logo acima dele](imagens/principal.png)

**[Baixar a versão mais recente](https://github.com/rdfonse-lab/widget-barra-spotify/releases/latest)**

> Projeto independente, sem vínculo com o Spotify. "Spotify" é marca da Spotify AB.

## O que ele faz

- Mostra a música, o artista e a capa.
- Toca, pausa, avança, volta, repete, liga o aleatório e curte.
- Em clipes, mostra o vídeo acima do widget, sem interromper o áudio.
- Aceita atalhos de teclado configuráveis.
- Atualiza sozinho quando sai uma versão nova.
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

![Botões do widget: aleatório, anterior, tocar ou pausar, próxima, repetir, curtir, áudio ou vídeo, mostrar ou esconder vídeo](imagens/botoes.png)

Os dois últimos botões só aparecem quando a música tem vídeo.

Clique com o botão direito no widget para mudar o visual, os atalhos, a miniatura de vídeo e as atualizações.

![Menu do botão direito com as opções da miniatura de vídeo](imagens/menu.png)

### Estilos

![Os cinco estilos visuais do widget](imagens/estilos.png)

As imagens mostram o widget real com uma música fictícia, em um fundo ilustrativo. A cena do vídeo é um desenho.

## Atualizações e privacidade

O widget consulta o GitHub um minuto depois de abrir e a cada 6 horas. Se houver uma versão nova, ele confere a assinatura, instala e reabre, sem interromper a música. Essa é a única conexão que ele faz com a internet, e nenhum dado sobre você ou suas músicas é enviado. Como em qualquer download, o GitHub vê o seu endereço IP.

Para desligar, use botão direito > Atualizações. Quem tem a versão 1.1.0 precisa instalar a versão mais recente manualmente uma vez.

## Limites conhecidos

- **Idioma:** testado com o Spotify em português. Em outros idiomas, a miniatura de vídeo pode não abrir.
- **Podcasts com vídeo:** ainda não testados.
- **Música já salva:** o coração abre a lista de playlists do Spotify, em vez de descurtir.
- **Spotify só na bandeja:** o botão de curtir fica desativado.
- **Atualizações do Spotify:** podem quebrar o botão de curtir e a miniatura.

## Créditos

Adaptado, com autorização, de um widget criado por um colega para o Spotify no navegador.

Este repositório contém apenas o instalador. O código-fonte não está publicado aqui.
