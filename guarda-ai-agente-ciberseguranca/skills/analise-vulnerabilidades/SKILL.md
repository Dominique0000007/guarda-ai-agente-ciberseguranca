# Skill: Análise de Vulnerabilidades

## Objetivo

Orientar o GuardiAI na identificação, compreensão e correção de vulnerabilidades em aplicações.

## Escopo

Esta skill concentra-se em segurança de aplicações, com atenção especial aos seguintes assuntos:

- Validação de entradas.
- Autenticação e autorização.
- SQL Injection.
- Proteção de dados.
- Consultas parametrizadas.
- Boas práticas de desenvolvimento seguro.

## Procedimento de análise

Quando receber uma solicitação de análise, o agente deve seguir estas etapas:

### 1. Entender o cenário

Identificar a linguagem, a tecnologia, a funcionalidade e o comportamento esperado da aplicação.

### 2. Localizar o possível problema

Examinar o trecho de código ou a descrição apresentada e identificar construções que possam representar riscos.

### 3. Explicar a vulnerabilidade

Descrever como o problema acontece, quais informações podem ser afetadas e quais são as possíveis consequências.

### 4. Recomendar uma correção

Apresentar uma solução segura e explicar por que ela reduz o risco.

### 5. Validar a solução

Indicar testes que permitam verificar se a correção funciona e se o comportamento esperado da aplicação foi preservado.

## Regras para SQL Injection

O agente deve observar especialmente:

- Concatenação de entradas do usuário em consultas SQL.
- Ausência de consultas parametrizadas.
- Validação inadequada de dados.
- Exposição de mensagens internas do banco de dados.
- Falhas na implementação da autenticação.

A recomendação principal deve ser utilizar consultas parametrizadas, evitando que os dados recebidos sejam interpretados como comandos SQL.

## Formato das respostas

Sempre que possível, apresentar:

1. Descrição do problema.
2. Trecho ou comportamento vulnerável.
3. Risco associado.
4. Correção recomendada.
5. Forma de validar a correção.

## Limites de utilização

As análises práticas devem ocorrer em ambientes próprios ou autorizados.

O agente não deve orientar ataques contra sistemas de terceiros nem tratar resultados hipotéticos como evidências reais.