# Classificador de Frutas com Teachable Machine

Este projeto usa um modelo treinado para identificar frutas em imagens enviadas pelo usuário. A interface foi adaptada para funcionar com upload de foto, sem webcam.

## O que o projeto faz

- Carrega o modelo treinado localmente
- Permite enviar uma imagem por upload ou arrastar e soltar
- Classifica a imagem em uma destas classes:
  - Morango
  - Uva
  - Banana
- Mostra a pré-visualização da imagem e as probabilidades de cada classe

## Arquivos do projeto

- [implementacao.html](implementacao.html)
- [model.json](model.json)
- [metadata.json](metadata.json)
- [weights.bin](weights.bin)

## Requisitos

- Um navegador moderno, como Google Chrome, Microsoft Edge ou Firefox
- Um servidor local simples para abrir a página

## Importante

Não é recomendado abrir o HTML com duplo clique diretamente no navegador. O ideal é servir a pasta localmente, porque o projeto carrega o modelo e os pesos a partir dos arquivos da pasta.

## Como rodar localmente

### Opção 1: Python

Se você tiver Python instalado, abra um terminal dentro desta pasta e execute:

```bash
python -m http.server 8000
```

Depois, abra no navegador:

```text
http://localhost:8000/implementacao.html
```

### Opção 2: VS Code Live Server

Se você usa VS Code, pode instalar a extensão Live Server e então:

1. Abra a pasta do projeto no VS Code
2. Clique com o botão direito em `implementacao.html`
3. Escolha **Open with Live Server**

## Como usar a página

1. Abra a página no navegador
2. Aguarde o modelo carregar
3. Clique em **Escolher arquivo** ou arraste uma imagem para a área indicada
4. O sistema fará a classificação automaticamente
5. Veja o resultado e as probabilidades

## Observações

- As imagens devem conter uma fruta compatível com o treinamento do modelo
- Se o resultado parecer incorreto, vale testar com uma imagem mais nítida e centralizada
- O arquivo `teste-fruta.svg` foi usado apenas para validação do projeto e pode ser removido se você não quiser mantê-lo

## Estrutura esperada

A pasta do projeto deve ficar assim:

```text
código/
├── implementacao.html
├── metadata.json
├── model.json
├── weights.bin
└── README.md
```
