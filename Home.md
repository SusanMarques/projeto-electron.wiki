# Calculadora de Média

## Visão Geral

A Calculadora de Média é uma aplicação simples e intuitiva desenvolvida para facilitar o cálculo da média de notas escolares. Criada utilizando Electron, a aplicação combina tecnologias web modernas com a capacidade de ser executada como um aplicativo desktop.

## Motivação

A ideia para este projeto surgiu da necessidade de uma ferramenta prática e acessível para estudantes e professores que precisam calcular a média de notas de forma rápida e eficiente. Com uma interface amigável e fácil de usar, a Calculadora de Média permite que qualquer pessoa insira suas notas e obtenha o resultado da média instantaneamente.

## Objetivo

O objetivo deste projeto é criar uma aplicação em Electron que recebe quatro valores numéricos, representando notas, e calcula a média desses valores. A aplicação é simples e intuitiva, permitindo que os usuários insiram suas notas e obtenham rapidamente o resultado da média.

## Funcionalidades

1. **Inserção de Notas:** A aplicação permite que o usuário insira até quatro notas.
2. **Cálculo da Média:** Com um clique no botão, a aplicação calcula a média das notas inseridas.
3. **Exibição do Resultado:** O resultado da média é exibido em destaque em um card estilizado na interface.

## Tecnologias Utilizadas

- **Electron:** Framework que permite o desenvolvimento de aplicações desktop utilizando tecnologias web como HTML, CSS e JavaScript.
- **HTML e CSS:** Para estruturação e estilização da interface do usuário.
- **JavaScript:** Para a lógica de cálculo e manipulação do DOM.

## Requisitos

### Requisitos de Software

- Node.js
- npm (Node Package Manager)

### Requisitos de Hardware

- Não há requisitos de hardware específicos para este projeto.

## Instalação

1. Clone o repositório do projeto:
    ```sh
    git clone https://github.com/seu-usuario/calculadora-de-media.git
    ```

2. Navegue até o diretório do projeto:
    ```sh
    cd calculadora-de-media
    ```

3. Instale as dependências necessárias:
    ```sh
    npm install
    ```

4. Inicie a aplicação:
    ```sh
    npm start
    ```

## Uso

1. Abra a aplicação.
2. Insira até quatro notas nos campos apropriados.
3. Clique no botão "Calcular Média".
4. O resultado da média será exibido em destaque na interface.

## Estrutura do Projeto
```plaintext
calculadora-de-media/
├── assets/
│   ├── images/
│   │   └── calculadoralogo.png
│   └── style.css
├── js/
│   └── calcularmedia.js
├── index.html
├── main.js
├── package.json
└── README.md
```

## Contribuições

Contribuições são bem-vindas! Se você deseja contribuir com este projeto, siga os passos abaixo:

1. Faça um fork do projeto.
2. Crie uma nova branch para suas modificações:
    ```sh
    git checkout -b minha-nova-funcionalidade
    ```
3. Commit suas alterações:
    ```sh
    git commit -m 'Adiciona nova funcionalidade'
    ```
4. Envie para o branch original:
    ```sh
    git push origin minha-nova-funcionalidade
    ```
5. Abra um Pull Request.

## Licença

Este projeto está licenciado sob a Licença MIT. Consulte o arquivo [LICENSE](https://github.com/SusanMarques/projeto-electron/blob/master/LICENSE) para obter mais informações.

## Autores e Agradecimentos

- **Susan Marques:** Desenvolvedor principal do projeto.

Agradecimentos especiais a todos os contribuidores e à comunidade que ajudaram com feedbacks e sugestões.

## FAQ

- **Pergunta:** Como posso adicionar mais notas para o cálculo?
  - **Resposta:** Atualmente, a aplicação está configurada para calcular a média de quatro notas. Para adicionar mais notas, você precisará modificar o código no arquivo `index.html` para adicionar mais campos de entrada e ajustar a lógica de cálculo no arquivo `calcularmedia.js`.

## Roadmap

Planejamento de futuras funcionalidades e melhorias:

- Adicionar suporte para mais notas.
- Melhorar a interface do usuário.
- Adicionar testes automatizados.

## Changelog

- **v1.0.0**
  - Lançamento inicial da Calculadora de Média com funcionalidades básicas de inserção de notas e cálculo da média.