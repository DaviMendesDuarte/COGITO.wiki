# Prototipagem

##  Requisitos Funcionais

Esta seção lista tudo o que o sistema deverá fazer. O sistema é uma plataforma de controle financeiro pessoal.

* O módulo de **Cadastro** permite o registro do usuário coletando apenas dados essenciais — nome, idade, e-mail, senha, objetivo financeiro e faixa de renda aproximada —, seguindo o princípio de minimização de dados da LGPD e sem solicitar informações sensíveis como CPF. Integrações futuras com bancos devem ocorrer por meios seguros, como o Open Finance Brasil.

* * O **Login** permite o acesso à conta por e-mail e senha, com opção de "lembrar usuário", recuperação de senha por link enviado ao e-mail cadastrado e validações de segurança adicionais.

* A **Vinculação bancária** conecta as contas financeiras do usuário ao sistema seguindo o padrão do Open Finance Brasil, com seleção do banco, autorização explícita do usuário, sincronização automática ou manual das transações e indicação do status da conexão.

* Os **Lançamentos** permitem o registro manual de movimentações não captadas automaticamente, com tipo (receita, despesa ou transferência), valor, categoria, data, recorrência, descrição opcional e anexo de comprovante.

* O **Dashboard** é a tela inicial, trazendo saudação personalizada, saldo disponível (com opção de ocultar por privacidade), resumo de receitas e despesas do período e um indicador visual de saúde financeira.

* As **Metas financeiras** permitem definir e acompanhar objetivos ao longo do tempo, com nome, valor objetivo, valor acumulado, data limite, progresso visual e descrição.

* Os **Relatórios** trazem análises mais detalhadas que o dashboard, com resumo do período, gráfico de linha da evolução de despesas, gráfico circular por categoria, lista de categorias com percentuais e ranking de gastos.

* O **Cogito AI** é o assistente financeiro via chat que acessa os dados registrados para identificar padrões, sugerir metas e orçamentos personalizados e apoiar o planejamento financeiro do usuário.

* As **Notificações** mantêm o usuário informado sobre movimentações, orçamento, lançamentos recorrentes, metas, sugestões do Cogito AI e mensagens do sistema.

##  Requisitos Não Funcionais

* As **Preferências do usuário** permitem personalizar o sistema conforme hábitos e necessidades: tema claro ou escuro, configurações de segurança, preferências de notificação, tamanho de fonte, idioma, moeda padrão e exportação de dados.

* O **Desempenho** garante respostas rápidas: inicialização em até 2 segundos, navegação em até 1 segundo, sincronização bancária em até 10 segundos e resposta do Cogito AI em até 3 segundos.

* A **Disponibilidade** garante acesso constante, com uptime mínimo de 99,5%, backup automático diário, retenção de dados por no mínimo 90 dias e modo offline para dados já carregados.

* A **Usabilidade** garante uma interação simples e intuitiva, seguindo as diretrizes WCAG 2.1 nível AA, com linguagem clara e principais ações realizáveis em até 3 interações.

* A **Compatibilidade** garante funcionamento em iOS 15+ e Android 10+, adaptação aos temas do dispositivo e suporte a fontes dinâmicas e configurações de acessibilidade do sistema operacional.

* A **Privacidade** garante o tratamento seguro dos dados conforme a LGPD, com consentimento explícito, exportação e exclusão de dados a qualquer momento e nenhum compartilhamento com terceiros sem autorização.

* A **Mensalidade** define o modelo de acesso: plano gratuito com funcionalidades essenciais e plano Plus com recursos avançados, como uso completo do assistente e relatórios mais completos, gerenciado via App Store e Google Play.

##  Personas

Personas representando os principais perfis de usuários do sistema.

**Larissa Almeida**, 32 anos, trabalha como assistente administrativa (CLT) e recebe cerca de R$ 4.000 por mês. Vive em contexto urbano, com rotina estável mas financeiramente apertada. Já acumulou R$ 40.000 em reserva, mas esse valor vem diminuindo aos poucos por gastos pequenos e recorrentes que passam despercebidos. Seu objetivo é juntar R$ 55.000 para dar entrada em um imóvel dentro de dois anos e financiar o restante a longo prazo. Entre suas dificuldades estão a sensação constante de que o dinheiro "desaparece", a falta de registro estruturado dos gastos, a mistura entre o dinheiro da reserva e o do dia a dia, e decisões financeiras baseadas em percepção e não em dados. Possui conhecimento tecnológico básico, com um controle financeiro mais reativo do que planejado. Precisa de clareza visual sobre para onde o dinheiro está indo, alertas quando os gastos saem do padrão, separação simples entre gasto, reserva e objetivo, e ajuda para transformar o plano da casa própria em algo realista.

**Lucas Ferreira**, 20 anos, cursa faculdade e concilia os estudos com um trabalho de meio período, recebendo cerca de R$ 1.600 por mês. Vive no limite do orçamento, sem reserva de emergência estruturada, e qualquer imprevisto já desestabiliza sua situação financeira. Seus objetivos são passar o mês sem aperto, evitar dívidas, começar a guardar dinheiro e conquistar mais independência financeira, com planos futuros de viajar, trocar de celular ou fazer intercâmbio. Enfrenta sensação constante de aperto financeiro, dificuldade em dizer "não" para gastos sociais, incerteza sobre quanto pode gastar e evita olhar para a própria situação financeira por ansiedade. Tem baixo conhecimento sobre organização financeira, mas está aberto a aprender de forma simples e prática. Precisa de um app simples e rápido de usar, com acompanhamento quase em tempo real do saldo disponível, alertas claros ao se aproximar do limite e funcionalidades diretas como "quanto ainda posso gastar hoje".

**Rafael Martins**, 28 anos, trabalha como vendedor em uma loja de eletrônicos e recebe em média R$ 2.800 por mês, variando conforme comissões. Não possui reserva consistente e frequentemente entra em ciclos de "ganhar mais e gastar mais". Seus objetivos são quitar dívidas acumuladas no cartão de crédito, construir uma reserva de emergência e, no médio prazo, comprar uma moto. A renda variável dificulta o planejamento, tem dificuldade em controlar o uso do crédito, acumula parcelas e sente ansiedade pela falta de previsibilidade. Acompanha o saldo bancário de forma superficial, sem registrar gastos ou planejar o mês. Precisa de um app que se adapte à renda variável, com cálculo automático de quanto pode gastar com base no que recebeu, previsão de gastos futuros, controle de parcelas, alertas de risco financeiro e sugestões automáticas de quanto guardar em meses bons.

**Camila Rocha**, 35 anos, é designer freelancer, com renda média de R$ 3.500 por mês, sem valor fixo garantido. Não possui separação clara entre dinheiro pessoal e profissional, o que gera confusão em seu controle financeiro. Seus objetivos são criar uma reserva de segurança que cubra pelo menos 6 meses de despesas e organizar melhor o fluxo de caixa para investir no próprio negócio, como cursos, equipamentos e marketing pessoal. Enfrenta falta de previsibilidade da renda, dificuldade em separar finanças pessoais das profissionais e um controle financeiro inconsistente, abandonando o registro rapidamente. Possui conhecimento básico sobre finanças, mas tem dificuldade em aplicá-lo na prática devido à instabilidade da renda. Precisa de um app que separe automaticamente finanças pessoais e profissionais, com projeção de renda, média mensal inteligente, planejamento com base em cenários e alertas ou recomendações para manter constância.

**Dona Neusa Carvalho**, 61 anos, é aposentada e recebe um benefício mensal de R$ 1.900. Vive sozinha, com rotina simples, e grande parte da renda é destinada a despesas essenciais como alimentação, contas da casa e medicamentos. Seus objetivos são manter independência financeira sem depender dos filhos, guardar um pequeno valor mensal para emergências de saúde e ter mais tranquilidade ao lidar com dinheiro. Seu orçamento é extremamente apertado, tem pouca familiaridade com tecnologia e ferramentas digitais, e faz seu controle financeiro de forma básica, "de cabeça". Possui baixa educação digital e pouca exposição a métodos modernos de organização financeira. Precisa de um app extremamente simples, com interface clara e letras grandes, registro fácil de gastos, resumo mensal automático, alertas de contas a pagar e lembretes.

## Fluxo de Interação de Dados

## Heurísticas de Nielsen

## Protótipo

## UI / UX