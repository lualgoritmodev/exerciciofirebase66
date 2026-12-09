# Mensagens no Android com Firebase

Aplicativo de estudo em Kotlin com telas de cadastro, login e mensagens. O Firebase Authentication cuida da autenticação, e o Realtime Database armazena e sincroniza as mensagens.

## Onde começar no código

O módulo `app` organiza as telas em `ui/login`, `ui/register` e `ui/home`. Em `domain/repository` ficam as integrações de autenticação e mensagens.

## Como explorar localmente

Abra a raiz no Android Studio, sincronize o Gradle e use um emulador ou aparelho com Android API 24 ou superior. Para experimentar com sua própria base, configure Firebase Authentication por e-mail e senha e Realtime Database no seu projeto Firebase e use o `google-services.json` correspondente em `app/`.

## Origem do projeto

Este projeto foi desenvolvido originalmente na minha conta anterior, [`lualgoritmo`](https://github.com/lualgoritmo/ExercicioFirebase66). Trouxe o repositório para esta conta com o histórico de commits preservado.
