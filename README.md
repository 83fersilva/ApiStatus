# ApiStatus — API com ASP.NET Core e Docker

## Sobre o projeto

Projeto prático de desenvolvimento e containerização de uma API utilizando ASP.NET Core e Docker.

O objetivo é demonstrar a execução de uma aplicação .NET em ambiente containerizado, utilizando Docker Compose para facilitar sua inicialização e gerenciamento.

## Tecnologias utilizadas

- C#
- ASP.NET Core
- .NET 10
- Docker
- Docker Compose
- Linux (WSL Ubuntu)
- Git e GitHub

## Executando o projeto

### Pré-requisitos

- Docker instalado e em execução
- Docker Compose disponível

### Inicialização

Clone o repositório:

```bash
git clone https://github.com/83fersilva/ApiStatus.git
cd ApiStatus
```

Execute a aplicação:

```bash
docker compose up -d --build
```

Verifique os containers:

```bash
docker ps
```

### Acessando a API

Com o container em execução, acesse:

`http://localhost:8080/weatherforecast`

## Competências demonstradas

- Desenvolvimento de APIs com ASP.NET Core
- Containerização de aplicações com Docker
- Orquestração de containers com Docker Compose
- Execução e validação de aplicações em ambiente Linux
- Versionamento de código com Git e GitHub

## Status

Projeto desenvolvido para aplicação prática de conceitos de desenvolvimento de software e tecnologias relacionadas a Cloud & DevOps.
