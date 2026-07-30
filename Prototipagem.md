# Prototipagem

##  Requisitos Funcionais

Esta seção lista tudo o que o sistema deverá fazer, com uma descrição clara de cada requisito. O sistema é uma plataforma de controle financeiro pessoal.

### RF01 – Cadastro
Permite o registro do usuário no sistema, coletando apenas os dados essenciais para identificação e funcionamento da plataforma.
- Dados coletados: nome ou nome de usuário, idade ou data de nascimento, e-mail, senha, objetivo financeiro (organizar gastos, controlar orçamento, planejar finanças) e faixa de renda aproximada;
- Segue o princípio de minimização de dados estabelecido pela LGPD;
- Não solicita dados sensíveis como CPF ou informações bancárias completas;
- Integrações futuras com bancos devem ocorrer por meios seguros e autorizados, como o Open Finance Brasil.

### RF02 – Login
Permite que o usuário acesse sua conta de forma segura por meio de e-mail e senha.
- Autenticação via e-mail e senha;
- Opção de "lembrar usuário": mantém o login salvo no dispositivo;
- Recuperação de senha: via link enviado ao e-mail cadastrado;
- Validações de segurança adicionais para proteger o acesso à conta.

### RF03 – Vinculação bancária
Permite conectar as contas financeiras do usuário ao sistema, possibilitando o acesso automatizado às movimentações bancárias.
- Integração seguindo o padrão do Open Finance Brasil, garantindo segurança e transparência no compartilhamento de dados;
- Seleção do banco pelo usuário;
- Autorização do usuário para o compartilhamento dos dados;
- Sincronização automática ou manual das transações;
- Indicação do status da conexão (conectada, desconectada ou aguardando autorização);
- Atualização das informações financeiras (entradas, saídas e histórico de movimentações).

### RF04 – Lançamentos
Permite o registro manual de movimentações financeiras, especialmente em casos não captados automaticamente pela integração bancária.
- Tipos de movimentação: receitas, despesas e transferências;
- Valor da transação;
- Categoria (alimentação, transporte, moradia, etc.);
- Data da transação;
- Recorrência (mensal, semanal);
- Descrição/observação opcional;
- Anexo de comprovante.

### RF05 – Dashboard
Funciona como a tela inicial do sistema, apresentando de forma rápida e visual a situação financeira atual do usuário.
- Saudação personalizada com nome do usuário e data atual;
- Saldo disponível, com opção de ocultar/exibir por privacidade;
- Resumo de receitas do período;
- Resumo de despesas do período;
- Indicador visual de saúde financeira, representando o equilíbrio entre entradas e saídas.

### RF06 – Metas financeiras
Permite ao usuário definir e acompanhar objetivos financeiros ao longo do tempo, como economizar um valor específico ou reduzir gastos.
- Nome da meta;
- Valor objetivo;
- Valor atual acumulado;
- Data limite;
- Progresso (indicador visual do quanto já foi alcançado);
- Descrição da meta.

### RF07 – Relatórios
Apresenta análises mais detalhadas do que o dashboard, transformando os dados registrados em gráficos e indicadores.
- Resumo financeiro do período;
- Gráfico de linha com a evolução das despesas ao longo do tempo;
- Gráfico circular com a distribuição de gastos por categoria;
- Lista detalhada de categorias com seus respectivos percentuais;
- Ranking de gastos, organizado da maior para a menor categoria.

### RF08 – Cogito AI
Assistente financeiro inteligente integrado ao sistema, acessível via chat, que auxilia o usuário na interpretação de suas informações financeiras.
- Acesso aos dados registrados (receitas, despesas, categorias, histórico);
- Identificação de padrões de comportamento financeiro;
- Sugestão de metas financeiras personalizadas;
- Sugestão de orçamentos;
- Apoio ao planejamento financeiro do usuário.

### RF09 – Notificação
Mantém o usuário informado sobre eventos importantes relacionados às suas finanças.
- Alertas de movimentações financeiras;
- Notificações de orçamento;
- Lembretes de lançamentos recorrentes;
- Atualizações de metas financeiras;
- Sugestões do assistente Cogito AI;
- Mensagens gerais do sistema.

##  Requisitos Não Funcionais
