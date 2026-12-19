# Correção de SQL Injection com Consultas Parametrizadas

## Objetivo

Demonstrar uma forma segura de realizar consultas ao banco de dados, evitando que os valores recebidos do usuário sejam incorporados diretamente à instrução SQL.

## Problema identificado

Na implementação vulnerável, os dados recebidos são concatenados ao comando SQL.

Essa abordagem mistura informações externas com a estrutura da consulta e pode permitir a manipulação de sua lógica.

## Solução

A correção consiste em utilizar consultas parametrizadas.

Nesse modelo, a instrução SQL é definida separadamente dos valores que serão utilizados. O driver do banco de dados trata esses valores como dados, e não como partes da instrução.

## Benefícios

- Redução do risco de SQL Injection.
- Separação entre comandos SQL e dados externos.
- Maior previsibilidade na execução das consultas.
- Código mais seguro e organizado.

## Validação

Depois da implementação, devem ser realizados testes para verificar se:

- Credenciais válidas continuam funcionando.
- Credenciais inválidas são rejeitadas.
- Entradas que antes poderiam alterar a consulta não conseguem modificar sua estrutura.
- A aplicação apresenta o comportamento esperado.

## Resultado

**A preencher após a implementação e os testes.**