* #Prototipação


##Requisitos Funcionais

Esta seção lista tudo o que o sistema deve fazer, com uma descrição clara de cada propósito. O sistema é uma plataforma de controle financeiro pessoal.


 01 – Cadastro 

Permite o registro do usuário no sistema, coletando apenas os dados essenciais para identificação e funcionamento da plataforma.
* - Dados coletados: nome ou nome de usuário, idade ou data de nascimento, e-mail, senhora, objetivo financeiro (organizar gastos, controlar orçamento, planejar finanças) e passagem de renda aproximada;
* -Segue o princípio de minimizacão de dados obsoletos pela LGPD;
* - Não solicita dados sensitivos como CPF ou informações bancárias completas;
* - Integrações futuras com bancos devem operar por meios seguros e autores, como o Open Finance Brasil.

 02 – Login

Permite que o usuário acesse sua conta de forma segura por meio de e-mail e senha.
* -Autenticação via e-mail e senha;
* - Opção de "lembrar usuário": mantém o login salvo no dispositivo;
* - Recuperação de senha: via link enviado ao e-mail cadastrado;
* -Validações de segurança adicionais para proteger o cesso à conta.

 03 – Vinculação bancária

Permite conectar as contas financeiras do usuário ao sistema, possibilitando o acesso automatizado às movimentos bancárias.
* - Integração seguindo o padrão do Open Finance Brasil, garantindo segurança e transparência no compartilhamento de dados;
* - Seleção do banco pelo usuário;
* - Autorizacão do usuário para o compartilhamento dos dados;
* - Sincronizacão automática ou manual das transações;
* -Indicação do status da conexão (conectada, descolectada ou aguardando autorização);
* - Atualizacão das informações financeiras (entradas, saídas e histórico de movimentos).

 04 – Lançamentos

Permite o registro manual de movimentos financeiros, especialmente em casos não captados automaticamente pela integração bancária.
* - Tipos de movimentação: contas recebidas, despesas e transferências;
* -Valor da transição;
* - Categoria (alimentação, transportes, moradias, etc)¡;
* -Dados da transição;
* - Recorrência (mensal, semanal);
* -Descriçao/observação opcional;
* - Anexo de comprovante.

 05 – Painel

Funciona como a tela inicial do sistema, apresentando de forma rápida e visual a situação financeira atual do usuário.
* - Saudação personalizada com nome do usuário e data atual;
* -Saldo disponível, com opção de ocultar/exibir por privacidade;
* -Resumo de contas a receber do período;
* -Resumo de despesas do período;
* - Indicador visual de saúde financeira, representando o equilíbrio entre entradas e saídas.

 06 – Metas financeiras

Permite ao usuário definir e acompanhar objetos financeiros ao longo do tempo, como economizar um valor específico ou reduzir gastos.
* -Nome da meta;
* -valor objetivo;
* -Valor atual acumulado;
* - Limite de dados;
* - Progresso (indicador visual do quanto já foi alcançado);
* -Descriçao da meta.

 07 – Relatórios

Apresenta análises mais detalhadas do que o dashboard, transformando os dados registrados em gráficos e indicadores.
* -Resumo financeiro do período;
* - Gráfico de linha com a evolução das despesas ao longo do tempo;
* - Gráfico circular com a distribuição de gastos por categoria;
* - Lista destacada de categorias com seus respeitos percentuais;
* - Ranking de gastos, organizado da maior para a menor categoria.

 08 – Cogito A.I
Assistente financeiro inteligente integrado ao sistema, acessível via chat, que auxilia o usuário na interpretação de suas informações financeiras.
* - Acesso aos dados registrados (receitas, despesas, categorias, histórico);
* - Identificação de padres de comportamento financeiro;
* - Sugestão de metas financeiras personalizadas;
* - Sugestão de orçamentos;
* - Apoio ao avião financeiro do usuário.

 09 – Notificação
 Mantém o usuário informado sobre eventos importantes relacionados às suas finanças.
* -Alertas de movimentações financeiras;
* -Notificações de orçamento;
* - Lembranças de lanços recorrentes;
* ¿ ¿ - Atualizacões de metas financeiras;
* - Sugestões do assistente Cogito AI;
* - Mensagens gerais do sistema.

## Requisitos Não Funcionais