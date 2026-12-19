# SQL Injection

## O que é?

SQL Injection é uma vulnerabilidade que acontece quando uma aplicação trata dados fornecidos pelo usuário de maneira insegura na construção de consultas SQL.

Dependendo de como a consulta é construída, um usuário pode conseguir alterar sua lógica original e interferir na comunicação entre a aplicação e o banco de dados.

## Como o problema pode surgir?

Um cenário comum ocorre quando a aplicação concatena diretamente os dados de um formulário em uma instrução SQL.

Nesse caso, a aplicação não separa corretamente os dados recebidos da estrutura do comando.

## Possíveis impactos

- Acesso indevido a informações.
- Bypass de mecanismos de autenticação.
- Alteração ou exclusão de registros.
- Exposição de dados armazenados no banco.

O impacto depende das permissões disponíveis para a aplicação e da configuração do banco de dados.

## Como prevenir?

A principal medida é utilizar consultas parametrizadas.

Com esse recurso, os valores fornecidos pelo usuário são enviados separadamente da instrução SQL, evitando que sejam interpretados como parte da estrutura do comando.

Outras medidas importantes incluem:

- Validar entradas de acordo com o contexto.
- Aplicar o princípio do menor privilégio.
- Evitar exposição de erros internos.
- Manter bibliotecas e componentes atualizados.
- Realizar testes de segurança.

## Relação com o laboratório

O laboratório deste projeto utiliza um exemplo de autenticação para comparar uma implementação vulnerável com outra que utiliza consultas parametrizadas.