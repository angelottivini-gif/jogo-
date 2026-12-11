# A Lenda do Cristal Magico — Android

Jogo Android offline. O jogo abre dentro de um app nativo e nao precisa de site, navegador ou conexao com a internet.

## Jogar no navegador

O jogo para navegador fica em `index.html`. Quando o GitHub Pages estiver habilitado para o repositorio, ele abrira em:
https://angelottivini-gif.github.io/jogo-/

## Novidades

- Objetivo com final de verdade: encontre todos os cristais para despertar o Guardiao das Sombras e depois derrote-o.
- Cinco pocoes espalhadas pelo mapa recuperam vida.
- Efeitos sonoros podem ser ativados ou silenciados pelo botao de alto-falante.
- O Guardiao aparece no minimapa depois que desperta.

## Instalar no Android

1. Baixe [`app-debug.apk`](https://github.com/angelottivini-gif/jogo-/releases/download/v1.0.0/app-debug.apk).
2. Abra o app **Arquivos** ou **Downloads** do celular e toque em `app-debug.apk`.
3. Se aparecer a opcao "Abrir com", escolha **Instalador de pacotes** ou **Instalador do Android**. O Acode e um editor de codigo; nao escolha essa opcao para instalar.
4. Se o Android bloquear a instalacao, permita que **Arquivos** instale apps dessa origem e tente novamente.

### Se o APK sempre abre no Acode

No Android, abra **Configuracoes > Apps > Acode > Abrir por padrao > Limpar padroes** (os nomes podem variar conforme o celular). Depois, encontre o APK no app **Arquivos/Downloads** e toque nele para abrir o instalador do Android.

## Controles

- Use as setas na tela ou um teclado conectado para se mover.
- Segure `Shift` enquanto se move para correr.
- Toque em **MAGIA** para atacar.

## Compilar

Abra a pasta `android` no Android Studio ou execute `gradle -p android assembleDebug` com Android SDK instalado.
