# Contador de Pessoas

Aplicativo em **Flutter** para controlar quantas pessoas estão em um local, com um limite de lotação de 20 pessoas.

Projeto desenvolvido durante os estudos de Flutter, colocando em prática o gerenciamento de estado com `setState` e a construção de interfaces com widgets do Material Design.

## Funcionalidades

- **Botões "Entrou" e "Saiu"** para incrementar e decrementar o contador de pessoas
- **Limite de lotação** de 20 pessoas: ao atingir o limite, a mensagem muda para "Está lotado!" e o número fica vermelho
- **Mensagem de boas-vindas** ("Seja bem-vindo!") exibida enquanto ainda há vagas
- **Botões desabilitados nos extremos**: "Saiu" é desativado com o contador zerado e "Entrou" é desativado quando o local está lotado, com o visual esmaecido para indicar o estado
- **Contador em destaque** em tamanho grande sobre uma imagem de fundo

## Tecnologias

- [Flutter](https://flutter.dev) / Dart

## Como rodar

Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.

```bash
git clone https://github.com/obrunobsilva/contador.git
cd contador
flutter pub get
flutter run
```

## Autor

Desenvolvido por **Bruno Silva** — Flutter Developer | AI Engineer.

- Instagram: [@obrunobsilva](https://instagram.com/obrunobsilva)
- LinkedIn: [@obrunobsilva](https://www.linkedin.com/in/obrunobsilva)
