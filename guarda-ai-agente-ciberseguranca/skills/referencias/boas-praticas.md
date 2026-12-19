# Boas Práticas de Segurança em Aplicações

A segurança de uma aplicação depende de diferentes cuidados durante seu desenvolvimento, configuração e manutenção.

## Recomendações

### 1. Validar entradas

Os dados recebidos devem ser verificados de acordo com o formato e o tipo esperado.

### 2. Utilizar consultas parametrizadas

Não construir consultas SQL por concatenação de dados fornecidos pelo usuário.

### 3. Proteger credenciais

Senhas, tokens e chaves de acesso não devem ser armazenados diretamente no código ou enviados para repositórios públicos.

### 4. Aplicar o menor privilégio

Cada usuário e componente deve possuir somente as permissões necessárias para realizar suas funções.

### 5. Tratar erros com cuidado

Mensagens apresentadas ao usuário não devem revelar consultas, caminhos internos ou detalhes sensíveis da infraestrutura.

### 6. Manter dependências atualizadas

Bibliotecas desatualizadas podem conter vulnerabilidades conhecidas.

### 7. Testar as correções

Depois de corrigir uma falha, é necessário verificar se o problema deixou de ocorrer e se a aplicação continua funcionando corretamente.

## Aplicação no GuardiAI

Essas recomendações devem orientar as respostas do agente e servir como referência durante os exercícios de análise de vulnerabilidades.