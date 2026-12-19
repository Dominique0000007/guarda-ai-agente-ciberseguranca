# Análise de uma Autenticação Vulnerável a SQL Injection

## Descrição do cenário

Neste exercício, será analisado um sistema fictício de autenticação que consulta um banco de dados para verificar as credenciais informadas pelo usuário.

O problema está na maneira como a consulta SQL é construída. Quando os valores recebidos são inseridos diretamente no comando, existe o risco de que a estrutura original da consulta seja modificada.

## Causa da vulnerabilidade

A concatenação direta de informações fornecidas pelo usuário em uma instrução SQL permite que dados sejam interpretados como parte do comando.

Isso representa um risco principalmente em funcionalidades que recebem informações externas, como formulários de login e campos de pesquisa.

## Possíveis consequências

- Acesso não autorizado.
- Bypass da autenticação.
- Exposição de registros.
- Comprometimento da integridade dos dados.

## O que será observado

Durante o teste, será verificado se a aplicação diferencia corretamente os dados informados pelo usuário da estrutura da consulta SQL.

## Resultado

**A preencher após a execução do laboratório.**

Serão registrados o comportamento observado, as evidências e a análise realizada pelo GuardiAI.