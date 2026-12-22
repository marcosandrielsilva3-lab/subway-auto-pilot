# VolumeTap

Projeto Android nativo em Kotlin para mapear os botões físicos de volume para toques virtuais na tela.

## Baixar o APK

Quando o fluxo de compilação terminar com sucesso, o APK estará disponível em **[Releases](https://github.com/marcosandrielsilva3-lab/subway-auto-pilot/releases)** com o nome `app-debug.apk`.

## Código-fonte

O arquivo `VolumeTap-source.tar.gz.b64` contém o projeto Android. O workflow deste repositório decodifica o arquivo, compila o projeto com Gradle e publica o APK como artefato e Release.

## Configuração

1. Instale o APK.
2. Abra o VolumeTap.
3. Ative o serviço **VolumeTap — comandos de volume** em Configurações → Acessibilidade.
4. Volte ao app e selecione a posição de toque.
5. Ative o VolumeTap e teste o botão de volume.

## Limitação conhecida

A API `AccessibilityService.dispatchGesture()` do Android cancela gestos que já estejam em andamento quando um gesto novo é enviado. Portanto, o toque virtual pode interromper um analógico ou outro dedo que já esteja pressionado. A compatibilidade em jogos precisa ser verificada em aparelho real.

Este projeto ainda não foi testado em um aparelho físico. O APK gerado é uma compilação de teste (debug), não uma versão final validada universalmente.
