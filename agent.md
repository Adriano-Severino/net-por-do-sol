# Agent.md - net-por-do-sol

## Objetivo do projeto

O objetivo do projeto `net-por-do-sol` é criar um framework para o desenvolvimento de aplicações web com a linguagem "Por do Sol". A arquitetura e os conceitos são inspirados no ASP.NET Core, oferecendo uma experiência familiar para desenvolvedores .NET, mas totalmente adaptada para a sintaxe e o ecossistema da linguagem "Por do Sol".

Este projeto é escrito na própria linguagem "Por do Sol" e é compilado para os alvos já existentes do compilador, como o **bytecode próprio** (executado pelo `interpretador`) e **LLVM** (para executáveis nativos).

## Visão da linguagem

`net-por-do-sol` deve ser um framework moderno e produtivo, permitindo a criação de APIs REST e aplicações web de forma idiomática em português. Os princípios são:

- **Familiaridade com .NET Core**: A estrutura de `WebApplication`, `Middleware`, `Controllers` e injeção de dependência deve seguir o modelo mental do ASP.NET Core.
- **Português Primeiro**: Todas as classes, métodos e conceitos do framework são em português.
- **Execução Nativa ou Interpretada**: O framework não depende da CLR do .NET. Ele funciona sobre os backends de bytecode e LLVM do compilador `compilador-portugues`. A compatibilidade futura com alvos .NET (CIL) é uma possibilidade, mas não o foco atual.

## Estado atual do projeto

O framework está em desenvolvimento, com a estrutura de diretórios e as classes principais (como `Aplicacao`, `Servidor`, `Rota`) já definidas. O objetivo é construir um pipeline de requisições funcional, com roteamento e suporte a controladores.

## Relação com outros projetos

- **compilador-portugues:** Este projeto é um programa escrito em "Por do Sol". Ele é compilado pelo `compilador-portugues` como qualquer outro código da linguagem.
- **sistema-padrao:** O `net-por-do-sol` utiliza intensivamente a biblioteca `sistema-padrao` para funcionalidades base, como coleções, I/O e manipulação de texto. Ele serve como um exemplo de alto nível do que pode ser construído sobre a biblioteca padrão.

Para novas features ou refatorações, siga as boas práticas e padrões de projeto para obter performance, confiabilidade, rastreabilidade, manutenibilidade e escalabilidade. Isso facilitará a manutenção e a implementação de novas features, tornando a linguagem profissional e pronta para o mercado.
