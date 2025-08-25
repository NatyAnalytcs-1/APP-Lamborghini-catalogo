<h1 align="center"><strong>  App Mobile - Lamborghini</strong></h1>

<p align="center">
  Um aplicativo mobile desenvolvido como um estudo de caso para explorar conceitos de arquitetura de software, componentização e consumo de APIs no ecossistema React Native.
</p>

<div align="center">
  <img src="./assets/tela1.png" alt="Prévia da tela inicial" width="200">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/tela2.png" alt="Prévia do formulário" width="200">
</div>


## 🎯 Sobre o Projeto

 O objetivo principal não era apenas construir uma interface, mas também focar na **arquitetura do código**, na **separação de responsabilidades** e na **criação de componentes reutilizáveis**.

O aplicativo simula a visualização de um catálogo de carros de luxo, consumindo dados de uma API e permitindo a navegação entre os itens.

---

## ✨ Principais Conceitos Aplicados

Este projeto foi uma oportunidade para praticar e solidificar vários conceitos importantes de engenharia de software:

### 1. Arquitetura em Camadas
O código foi estruturado em camadas para separar as responsabilidades e facilitar a manutenção:
*   **`components/`**: Contém os componentes visuais reutilizáveis (como Botões, Cards, Dividers). Cada componente é agnóstico em relação às regras de negócio.
*   **`screens/`**: Responsável por montar as telas do aplicativo, organizando os componentes para criar o layout final.
*   **`api/`**: Camada de acesso a dados. Centraliza toda a lógica de comunicação com a API externa, usando a biblioteca `axios`.
*   **`actions/`**: Atua como um intermediário (controller/hook), conectando as telas (que disparam eventos) com a camada de dados e aplicando a lógica necessária.

### 2. Componentização Granular
Foram exploradas diferentes abordagens para criar subcomponentes, como as funções `renderLogoBox()` e `renderCarDetails()` dentro do `CardView`. Essa técnica ajuda a organizar o JSX de componentes complexos, tornando o código principal da função `return()` mais limpo e legível.

### 3. Consumo de API com Axios
Toda a comunicação com a API de dados dos carros foi feita utilizando a biblioteca `axios`. Foi implementada uma função assíncrona (`async/await`) para buscar os dados, com tratamento de erros (`try/catch`) para garantir que o aplicativo se comporte de maneira previsível em caso de falha na rede.

---

## 🚀 Tecnologias Utilizadas

*   **[React Native](https://reactnative.dev/ ):** Framework para desenvolvimento de aplicativos móveis multiplataforma.
*   **[Expo](https://expo.dev/ ):** Plataforma e conjunto de ferramentas que simplificam o desenvolvimento e a implantação de apps React Native.
*   **[TypeScript](https://www.typescriptlang.org/ ):** Superset do JavaScript que adiciona tipagem estática, aumentando a robustez e a manutenibilidade do código.
*   **[Axios](https://axios-http.com/ ):** Cliente HTTP baseado em Promises para realizar requisições a APIs externas.

---

<p align="center"> Feito com ☕ por Naty </p>