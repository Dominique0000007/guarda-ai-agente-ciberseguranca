# Funcionamento do GuardiAI

## Como o agente será utilizado

O GuardiAI será utilizado como um assistente para apoiar atividades de análise de segurança de aplicações.

A especialização será realizada por meio de instruções e arquivos de conhecimento em Markdown.

## Etapas de funcionamento

1. O usuário apresenta um cenário ou trecho de código.
2. O agente recebe as informações para análise.
3. As instruções de segurança orientam a avaliação.
4. O agente identifica possíveis problemas.
5. São apresentados os riscos e as recomendações de correção.
6. O usuário pode validar as recomendações em um ambiente controlado.

## Exemplo de utilização

Um usuário apresenta um trecho de código responsável pela autenticação de uma aplicação.

O GuardiAI deve verificar se os dados informados são incorporados diretamente à consulta SQL, explicar o risco de SQL Injection e recomendar a utilização de consultas parametrizadas.

## Limitações

As respostas do agente precisam ser verificadas. Uma recomendação gerada por inteligência artificial não substitui testes técnicos nem uma análise completa da aplicação.

O agente também não deve afirmar que encontrou uma vulnerabilidade sem evidências suficientes.