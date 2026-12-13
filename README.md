# A Lenda do Cristal Magico

Jogo de exploracao em mundo aberto. Esta versao pode ser instalada como app Android ou servida localmente pelo app Web Server do celular.

## Usar no app Web Server do celular

1. [Baixe o pacote para Web Server](https://github.com/angelottivini-gif/jogo-/releases/download/v1.3.0/lenda-cristal-web.zip).
2. No app **Arquivos** do Android, extraia o ZIP.
3. Copie `index.html` para a pasta de arquivos do site indicada pelo seu app Web Server (normalmente `www`, `htdocs` ou `public`).
4. Inicie o servidor e abra no navegador o endereco local que o app mostrar, por exemplo `http://localhost:8080`.

O pacote web contem um unico `index.html`, sem bibliotecas ou imagens externas. O servidor precisa permitir acessar arquivos da pasta escolhida. O GitHub nao executa o jogo dentro do app GitHub.

## Novidades

- Objetivo com final de verdade: encontre todos os cristais para despertar o Guardiao das Sombras e depois derrote-o.
- Cinco pocoes espalhadas pelo mapa recuperam vida.
- Efeitos sonoros podem ser ativados ou silenciados pelo botao de alto-falante.
- O Guardiao aparece no minimapa depois que desperta.
- Mundo expandido com cinco biomas, lagos, caminhos, ruinas e santuarios de cristais.
- Cristais em grupos e uma batalha final contra o Guardiao, que desperta depois de encontrar todos os 24.
- Visual de aventura em pixel art, com controles direcionais, impulso, magia, pausa e ajuda para celular.
- A tela acompanha o personagem pelo mundo aberto; os controles se ajustam a telas estreitas.

## Instalar como app Android

1. Baixe [`app-debug.apk`](https://github.com/angelottivini-gif/jogo-/releases/download/v1.3.0/app-debug.apk).
2. Abra o app **Arquivos** ou **Downloads** do celular e toque em `app-debug.apk`.
3. Se aparecer a opcao "Abrir com", escolha **Instalador de pacotes** ou **Instalador do Android**. O Acode e um editor de codigo; nao escolha essa opcao para instalar.
4. Se o Android bloquear a instalacao, permita que **Arquivos** instale apps dessa origem e tente novamente.

### Se o APK sempre abre no Acode

No Android, abra **Configuracoes > Apps > Acode > Abrir por padrao > Limpar padroes** (os nomes podem variar conforme o celular). Depois, encontre o APK no app **Arquivos/Downloads** e toque nele para abrir o instalador do Android.

## Controles

- Use o direcional na tela ou as teclas de seta para se mover.
- Toque em **IMPULSO** para avançar rapidamente e em **MAGIA** para atacar.
- Use os botoes de ajuda e pausa no topo para consultar os controles ou pausar.

## Compilar

Abra a pasta `android` no Android Studio ou execute `gradle -p android assembleDebug` com Android SDK instalado.
