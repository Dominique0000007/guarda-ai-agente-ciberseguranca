# Análise de Vulnerabilidades

## Objetivo

Documentar a abordagem utilizada pelo GuardiAI para avaliar possíveis falhas de segurança em aplicações.

## Identificação

A primeira etapa consiste em compreender o funcionamento da aplicação e identificar pontos que recebem ou processam informações externas.

## Avaliação de risco

Depois de identificar um possível problema, é necessário avaliar:

- Qual componente pode ser afetado.
- Quais informações estão em risco.
- Quais permissões estão envolvidas.
- Qual seria o impacto caso a falha fosse explorada.
- Quais condições são necessárias para que o problema aconteça.

## Recomendação de correção

A correção deve tratar a causa do problema, e não apenas seus sintomas.

No caso de SQL Injection, a recomendação é utilizar consultas parametrizadas e revisar a forma como a aplicação manipula os dados recebidos.

## Validação

A análise deve ser acompanhada de testes que confirmem o comportamento da aplicação depois da correção.

## Registro

As descobertas, correções e evidências devem ser documentadas para permitir a revisão do trabalho e facilitar a compreensão das decisões técnicas.