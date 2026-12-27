MUNDO SELVAGEM 3D — Projeto Android (Alpha 0.1)

O que inclui:
- Aplicativo Android nativo com WebView em tela cheia e orientação horizontal.
- Protótipo 3D em primeira pessoa usando Three.js.
- Texturas procedurais de grama, terra, madeira, pedra, folhas, frutas e blocos.
- Mundo gerado, árvores, mineração, plantio, rega, colheita e controles touch.

IMPORTANTE:
Este pacote é o PROJETO-FONTE Android, não um APK já compilado.
O ambiente em que foi preparado não possui Android SDK/Gradle instalado para compilar e assinar um APK.
O jogo carrega Three.js de um CDN, então precisa de internet na primeira abertura/uso.

Como gerar o APK:
1. Instale Android Studio em um computador.
2. Abra a pasta MundoSelvagemAndroid no Android Studio.
3. Aguarde a sincronização do Gradle e instale o Android SDK 35 se solicitado.
4. Conecte um Android ou selecione um emulador.
5. Use Build > Build Bundle(s) / APK(s) > Build APK(s).
6. O APK de depuração será gerado em app/build/outputs/apk/debug/app-debug.apk.

Para distribuir publicamente, gere um APK assinado em Build > Generate Signed Bundle / APK.

OPÇÃO SEM COMPUTADOR:
Consulte COMO_GERAR_PELO_CELULAR.txt. O workflow .github/workflows/android.yml compila o APK no GitHub Actions e disponibiliza o arquivo como Artifact.
