# SOFTWARE DELIVERY

## REQUISITOS FUNCIONAIS
    1. O software deve permitir a opção de multiplas formas de pagamento
    2. O software deve permitir o pedido de um ou mais itens do catalogo.
    3. O software deve ter cadastro de usuário
    4. O software deve ter cadastro de lojas
    5. O software deve ter cadastro de entregadores
    6. O software deve permitir o rastreamento pelo usuário do seu pedido
    7. O software deve permitir cancelar o pedido pelo usuário
    8. O software deve bloquear automaticemnte para que o usuário não possa realizar pedidos com a loja fechada
    9. O software deve ter uma validação de id único de loja, usuário e entregador
    10. O software deve permitir que o usuário adicione e remova itens do carrinho antes de finalizar o pedido
    11. O software deve permitir que o usuário visualize o histórico de pedidos realizados
    12. O software deve permitir que a loja aceite ou recuse pedidos
    13. O software deve permitir que a loja defina seu horário de funcionamento
    14. O software deve permitir que a loja cadastre, edite e remova itens do catálogo
    15. O software deve permitir que o entregador aceite ou recuse entregas disponíveis
    16. O software deve permitir que o entregador atualize o status da entrega (em rota, entregue, etc.)
    17. O software deve permitir que o sistema notifique o usuário sobre mudanças no status do pedido
    18. O software deve permitir que o usuário avalie a loja e o entregador após a entrega
    19. O software deve permitir que a loja visualize pedidos em andamento e concluídos
    20. O software deve permitir que o usuário informe endereço de entrega
    21. O software deve calcular automaticamente o valor total do pedido (itens + taxa de entrega)
    22. O software deve permitir que o usuário escolha o tipo de entrega (retirada ou delivery)
    23. O software deve permitir que o sistema atribua automaticamente um entregador ao pedido
    24. O software deve permitir que o usuário acompanhe o status do pedido em tempo real
    25. O software deve permitir que o usuário edite seus dados cadastrais
    26. O software deve permitir que a loja pause temporariamente o recebimento de pedidos
    27. O software deve permitir que o sistema valide estoque antes de confirmar o pedido
    28. O software deve permitir que o usuário aplique cupons de desconto
    29. O software deve permitir que a loja defina taxas de entrega baseadas em distância ou região
    30. O software deve permitir que o usuário entre em contato com a loja ou entregador (chat ou telefone)
    
## REQUISITOS NÃO FUNCIONAIS
    1. O sistema deve garantir alta disponibilidade, evitando indisponibilidade em horários de pico
    2. O tempo de resposta das requisições deve ser inferior a 2 segundos em operações comuns (ex: criar pedido, listar catálogo)
    3. O sistema deve ser escalável, suportando aumento de usuários, pedidos e lojas sem perda de performance
    4. Os dados sensíveis (como senha e pagamento) devem ser armazenados de forma segura (criptografada)
    5. O sistema deve possuir autenticação e autorização, garantindo que cada tipo de usuário acesse apenas o que é permitido
    6. O sistema deve manter logs de operações importantes (criação de pedido, cancelamento, login, etc.)
    7. O sistema deve ser compatível com dispositivos móveis e desktop (responsivo ou app)
    8. O sistema deve permitir integração com APIs externas, como meios de pagamento e mapas (para rastreamento)
    9. O sistema deve garantir consistência dos dados, evitando duplicidade ou perda de informações
    10. O sistema deve possuir backup automático dos dados
    11. O sistema deve ser de fácil manutenção, com código organizado e documentado
    12. O sistema deve suportar concorrência, permitindo múltiplos usuários realizando pedidos simultaneamente
    13. O sistema deve garantir usabilidade, com interface intuitiva para usuários, lojas e entregadores
    14. O sistema deve estar preparado para tratamento de erros, exibindo mensagens claras ao usuário

# TESTES FUNCIONAIS

## TESTES DO CADASTRO DE USUÁRIO
    1. Deve ser possível cadastrar um usuário com dados válidos
    2. Não deve permitir cadastro com campos obrigatórios vazios
    3. Não deve permitir cadastro com identificador já existente (e-mail, CPF, etc.)
    4. Deve exibir mensagem de sucesso ao cadastrar corretamente
    5. Deve exibir mensagem de erro ao inserir dados inválidos

## TESTES DO MOVIMENTO DE ENTREGA
    1. Deve permitir que o entregador altere o status da entrega
    2. Deve registrar cada mudança de status do pedido
    3. Deve atualizar o status do pedido para o usuário em tempo real
    4. Deve permitir a finalização da entrega com status “a caminho”
    5. Não deve permitir alteração de status após a entrega finalizada 
    6. Deve garantir que apenas o entregador responsável altere o status 
    7. Deve refletir corretamente o status da entrega no sistema da loja e do usuário