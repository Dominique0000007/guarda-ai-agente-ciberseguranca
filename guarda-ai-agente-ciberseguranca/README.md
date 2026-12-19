# GuardiAI — Agente Inteligente para Cibersegurança

## Apresentação

O GuardiAI é um projeto desenvolvido durante o Bootcamp Santander Cibersegurança da DIO. A proposta é utilizar o DIO Agent como base para criar um agente especializado em segurança de aplicações (AppSec).

A ideia é fazer com que o agente consiga orientar uma análise de vulnerabilidades, explicar os riscos encontrados e apresentar formas de corrigir problemas de segurança.

O estudo prático tem como foco o SQL Injection, uma vulnerabilidade que pode ocorrer quando uma aplicação utiliza dados fornecidos pelo usuário diretamente em consultas ao banco de dados.

## Objetivos do projeto

- Conhecer a estrutura e o funcionamento do DIO Agent.
- Instalar e explorar o ambiente Hermes.
- Adaptar o agente para atuar como um mentor de segurança de aplicações.
- Criar uma skill personalizada para análise de vulnerabilidades.
- Estudar o funcionamento do SQL Injection.
- Demonstrar uma forma insegura de autenticação em ambiente controlado.
- Corrigir o problema utilizando consultas parametrizadas.
- Registrar as etapas e os resultados do desenvolvimento.

## Tecnologias e conceitos

- DIO Agent
- Hermes
- Inteligência Artificial
- Application Security (AppSec)
- SQL Injection
- Python
- Markdown
- Consultas parametrizadas

## Organização do repositório

```text
guardai-agente-ciberseguranca/
├── README.md
├── LICENSE
├── .gitignore
├── agente/
├── skills/
├── laboratorio/
├── documentacao/
└── evidencias/
```

A estrutura será preenchida conforme o desenvolvimento e a adaptação do projeto original.

## Laboratório de SQL Injection

O laboratório utiliza uma aplicação de autenticação de teste para demonstrar como uma consulta SQL construída de maneira insegura pode permitir a manipulação de comandos.

Depois da análise, será apresentada uma implementação corrigida com consultas parametrizadas, evitando que os dados informados pelo usuário sejam interpretados como parte do comando SQL.

Todos os testes serão realizados em ambiente local e controlado.

## Sobre a skill

A skill de análise de vulnerabilidades será construída com arquivos Markdown. Ela reunirá instruções para orientar o agente durante uma análise, explicar os riscos encontrados e recomendar medidas de correção.

## Evidências

A pasta `evidencias/` será utilizada para guardar capturas de tela das execuções, configurações e análises realizadas durante o desafio.

## Finalidade

Este projeto tem finalidade educacional e busca reforçar conhecimentos de segurança de aplicações por meio de um exercício prático de identificação e correção de vulnerabilidades.

## Referência

Desafio de Projeto: GuardiAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades.

Bootcamp Santander Cibersegurança — DIO.