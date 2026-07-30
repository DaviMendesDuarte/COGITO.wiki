# Prototipagem

## Requisitos Funcionais

Esta seção lista tudo o que o sistema deverá fazer. O sistema é uma plataforma de controle financeiro pessoal.

01 – Cadastro

Permite o registro do usuário no sistema, coletando apenas os dados essenciais para identificação e funcionamento da plataforma.
* Dados coletados: nome ou nome de usuário, idade ou data de nascimento, e-mail, senha, objetivo financeiro (organizar gastos, controlar orçamento, planejar finanças) e faixa de renda aproximada;
* Segue o princípio de minimização de dados estabelecido pela LGPD;
* Não solicita dados sensíveis como CPF ou informações bancárias completas;
* Integrações futuras com bancos devem ocorrer por meios seguros e autorizados, como o Open Finance Brasil.

02 – Login

Permite que o usuário acesse sua conta de forma segura por meio de e-mail e senha.
* Autenticação via e-mail e senha;
* Opção de "lembrar usuário": mantém o login salvo no dispositivo;
* Recuperação de senha: via link enviado ao e-mail cadastrado;
* Validações de segurança adicionais para proteger o acesso à conta.

03 – Vinculação bancária

Permite conectar as contas financeiras do usuário ao sistema, possibilitando o acesso automatizado às movimentações bancárias.
* Integração seguindo o padrão do Open Finance Brasil, garantindo segurança e transparência no compartilhamento de dados;
* Seleção do banco pelo usuário;
* Autorização do usuário para o compartilhamento dos dados;
* Sincronização automática ou manual das transações;
* Indicação do status da conexão (conectada, desconectada ou aguardando autorização);
* Atualização das informações financeiras (entradas, saídas e histórico de movimentações).

04 – Lançamentos

Permite o registro manual de movimentações financeiras, especialmente em casos não captados automaticamente pela integração bancária.
* Tipos de movimentação: receitas, despesas e transferências;
* Valor da transação;
* Categoria (alimentação, transporte, moradia, etc.);
* Data da transação;
* Recorrência (mensal, semanal);
* Descrição/observação opcional;
* Anexo de comprovante.

05 – Dashboard

Funciona como a tela inicial do sistema, apresentando de forma rápida e visual a situação financeira atual do usuário.
* Saudação personalizada com nome do usuário e data atual;
* Saldo disponível, com opção de ocultar/exibir por privacidade;
* Resumo de receitas do período;
* Resumo de despesas do período;
* Indicador visual de saúde financeira, representando o equilíbrio entre entradas e saídas.

06 – Metas financeiras

Permite ao usuário definir e acompanhar objetivos financeiros ao longo do tempo, como economizar um valor específico ou reduzir gastos.
* Nome da meta;
* Valor objetivo;
* Valor atual acumulado;
* Data limite;
* Progresso (indicador visual do quanto já foi alcançado);
* Descrição da meta.

07 – Relatórios

Apresenta análises mais detalhadas do que o dashboard, transformando os dados registrados em gráficos e indicadores.
* Resumo financeiro do período;
* Gráfico de linha com a evolução das despesas ao longo do tempo;
* Gráfico circular com a distribuição de gastos por categoria;
* Lista detalhada de categorias com seus respectivos percentuais;
* Ranking de gastos, organizado da maior para a menor categoria.

08 – Cogito AI

Assistente financeiro inteligente integrado ao sistema, acessível via chat, que auxilia o usuário na interpretação de suas informações financeiras.
* Acesso aos dados registrados (receitas, despesas, categorias, histórico);
* Identificação de padrões de comportamento financeiro;
* Sugestão de metas financeiras personalizadas;
* Sugestão de orçamentos;
* Apoio ao planejamento financeiro do usuário.

09 – Notificação

Mantém o usuário informado sobre eventos importantes relacionados às suas finanças.
* Alertas de movimentações financeiras;
* Notificações de orçamento;
* Lembretes de lançamentos recorrentes;
* Atualizações de metas financeiras;
* Sugestões do assistente Cogito AI;
* Mensagens gerais do sistema.

## Requisitos Não Funcionais

01 – Preferências do usuário

Permite que cada pessoa personalize o funcionamento do sistema de acordo com suas necessidades e hábitos de utilização, tornando a experiência mais confortável, segura e adaptada ao perfil de cada usuário.
- Tema da interface: modo claro ou escuro;
- Configurações de segurança: alteração de senha e outros ajustes de proteção da conta;
- Preferências de notificação: definição de quais alertas o usuário deseja receber;
- Tamanho da fonte;
- Idioma do sistema;
- Moeda padrão para exibição de valores financeiros;
- Exportação de dados: possibilidade de exportar informações financeiras para arquivos ou relatórios externos.

02 – Desempenho

Garante que o sistema responda de forma rápida e eficiente às ações do usuário, mantendo a usabilidade e evitando lentidão ou frustrações no dia a dia.
- Tempo de inicialização do aplicativo: até 2 segundos;
- Tempo de resposta das telas: carregamento e navegação em até 1 segundo;
- Sincronização bancária: atualização de dados financeiros em até 10 segundos;
- Resposta do assistente "Cogito AI": retorno das interações em até 3 segundos.

03 – Disponibilidade

Garante que o sistema permaneça acessível e operacional na maior parte do tempo, permitindo que o usuário consulte suas informações financeiras sempre que necessário.
- Tempo de disponibilidade (uptime): mínimo de 99,5%;
- Backup automático: cópias de segurança diárias;
- Retenção de dados: armazenamento dos backups por, no mínimo, 90 dias;
- Modo offline: acesso a dados previamente carregados mesmo sem conexão com a internet.

04 – Usabilidade

Garante que o usuário consiga interagir com o sistema de forma simples, intuitiva e eficiente, independentemente do seu nível de conhecimento tecnológico.
- Acessibilidade: interface desenvolvida conforme as diretrizes WCAG 2.1 nível AA;
- Linguagem: textos simples, claros e motivadores;
- Fluxo de navegação: principais ações realizáveis em no máximo 3 interações (toques ou cliques).

05 – Compatibilidade

Garante que o sistema funcione corretamente em diferentes dispositivos e ambientes tecnológicos, permitindo que o maior número possível de usuários tenha acesso à aplicação.
- Sistemas operacionais: suporte a iOS 15+ e Android 10+;
- Integração com o sistema: adaptação aos temas definidos no dispositivo (claro/escuro);
- Acessibilidade do dispositivo: suporte a fontes dinâmicas e configurações de acessibilidade do sistema operacional.

06 – Privacidade

Garante a proteção dos dados do usuário, assegurando que informações pessoais e financeiras sejam tratadas de forma segura, transparente e em conformidade com a LGPD.
- Consentimento de dados: autorização explícita para coleta e uso das informações;
- Exportação de dados: possibilidade de exportar as informações a qualquer momento;
- Exclusão de dados: opção de apagar completamente os dados do usuário;
- Compartilhamento de dados: não compartilhamento com terceiros sem autorização.

07 – Mensalidade

Define o modelo de acesso aos recursos do sistema, disponibilizando funcionalidades conforme o plano escolhido pelo usuário.
- Plano gratuito: acesso às funcionalidades essenciais;
- Plano Plus: acesso a recursos avançados, como uso completo do assistente inteligente, histórico detalhado e relatórios mais completos;
- Gerenciamento de assinatura: realizado por meio das plataformas App Store e Google Play.