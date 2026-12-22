# VolumeTap 0.2.0

Projeto Android nativo em Kotlin. O APK é compilado automaticamente pelo GitHub Actions.

## Baixar e instalar

**[Baixar VolumeTap APK 0.2.0](https://github.com/marcosandrielsilva3-lab/subway-auto-pilot/releases/download/volumetap-apk/app-debug.apk)**

[Ver todas as Releases](https://github.com/marcosandrielsilva3-lab/subway-auto-pilot/releases)

## Atualizações desta versão

- Os pontos V+ e V− permanecem visíveis sobre outros aplicativos em uma camada de acessibilidade que não recebe toques.
- Modo de espera, ligado por padrão: quando o Android envia ao serviço os eventos de início/fim de interação por toque, o VolumeTap aguarda o usuário soltar o dedo antes de executar o comando.
- Se o Android não confirmar a soltura, o comando pendente é descartado por segurança após 30 segundos.

## Limitação técnica importante

A API oficial `AccessibilityService.dispatchGesture()` cancela gestos que já estejam em andamento. A espera pode evitar a interrupção apenas nos aparelhos que entregam os eventos de início/fim ao serviço sem alterar a experiência de toque. Isso precisa ser confirmado no aparelho: ao encostar na tela, o status deve mostrar **“Toque detectado”**; ao levantar o dedo, deve mostrar **“Dedo solto”**. Se esses eventos não forem entregues, a API de acessibilidade não consegue garantir multitouch simultâneo. Não foi feito teste físico nesta sessão.

## Permissões

O app requer que o usuário ative manualmente o serviço VolumeTap em Configurações → Acessibilidade. Não requer root, internet, armazenamento amplo, microfone, câmera ou localização.

## Instalação e teste

1. Baixe o APK e instale. Se o Android informar conflito de assinatura com a versão anterior, desinstale a versão antiga e instale esta.
2. Abra o app e ative o serviço VolumeTap em Acessibilidade.
3. Selecione a posição de V+ (e opcionalmente V−).
4. Os marcadores V+ e V− permanecem visíveis nos outros apps.
5. Ative o VolumeTap e teste primeiro em uma tela simples.
6. No jogo, verifique se o status detecta toque e soltura antes de usar o botão de volume enquanto arrasta.
