##  Requisitos Funcionais

Esta seção lista tudo o que o sistema deverá fazer. O sistema é uma plataforma de controle financeiro pessoal.

* O módulo de **Cadastro** permite o registro do usuário coletando apenas dados essenciais — nome, idade, e-mail, senha, objetivo financeiro e faixa de renda aproximada —, seguindo o princípio de minimização de dados da LGPD e sem solicitar informações sensíveis como CPF. Integrações futuras com bancos devem ocorrer por meios seguros, como o Open Finance Brasil.

* O **Login** permite o acesso à conta por e-mail e senha, com opção de "lembrar usuário", recuperação de senha por link enviado ao e-mail cadastrado e validações de segurança adicionais.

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


<img width="1166" height="857" alt="COGITO_FluxoInteração jpg" src="https://github.com/user-attachments/assets/ecea5563-02b4-41c1-abe2-52ed0c60741e" />


O fluxo a cima representa a navegação e a interação de dados do C.O.G.I.T.O, desde o acesso do usuário até as principais seções do sistema. As telas foram categorizadas por cor conforme a legenda do diagrama: Fluxo de Entrada (lilás), Tela Principal (amarelo), Seções (vermelho), Telas Secundárias (azul-claro), Modais (roxo) e Navegação Principal (laranja).


Fluxo de entrada

O acesso ao sistema começa pelo bloco de autenticação, formado por três telas interligadas: Cadastro, Login e Recuperação de senha. Essas telas se comunicam entre si (o usuário pode ir do Login para o Cadastro, para a Recuperação de senha, e voltar), até que o Login seja concluído com sucesso, levando o usuário à tela Início.


Tela principal (Início)

A tela Início funciona como o hub central do sistema. A partir dela, o usuário pode:
* Acessar os modais de Novo Lançamento e Notificações diretamente;
* Navegar para as telas secundárias de Análise de Gastos, Rendas, Contas, Planos e Assinaturas e Metas Financeiras;
* Seguir para o bloco "Conectados pela Navbar", que centraliza o acesso às três áreas de navegação principal do app: Finanças, CONRADO e Perfil.


Navegação principal: Finanças

A partir de Finanças (área de navegação principal), o usuário acessa duas telas secundárias: Extrato e Orçamento. A tela de Orçamento, por sua vez, dá acesso ao modal de Novo Orçamento, onde o usuário cria um novo orçamento.


Navegação principal: CONRADO

O CONRADO é acessado diretamente a partir do bloco de navegação principal, funcionando como uma área isolada do sistema (o assistente inteligente de IA).


Navegação principal: Perfil

O Perfil concentra o maior número de conexões do fluxo, sendo o ponto de acesso às seções de Transações e Relatórios, além das telas secundárias de Modo Freelancer, Vincular Contas, Privacidade e Configurações, e das seções críticas Excluir Conta e Sair da Conta.
* A partir de Vincular Contas, o usuário é levado ao modal de Nova Conta Bancária, para conectar uma conta ao sistema (via Open Finance);
* Acima do Perfil, há um conjunto de seções (Visão Geral, Cliente e Separação) que levam ao modal de Novo Cliente — voltado ao contexto de usuários com o Modo Freelancer ativado, permitindo separar clientes/projetos dentro da gestão financeira;
* A ação de Sair da Conta fecha o ciclo do fluxo, retornando o usuário à tela de Login, reiniciando o processo de autenticação.


Resumo do percurso

Em síntese, o fluxo segue a lógica: Autenticação (Cadastro/Login/Recuperação) → Início (hub central) → Navegação Principal (Finanças, CONRADO ou Perfil) → Telas Secundárias e Seções específicas de cada área → Modais para ações de criação (Novo Lançamento, Novo Orçamento, Nova Conta Bancária, Novo Cliente) → possibilidade de retorno ao Login via Sair da Conta, fechando o ciclo de navegação.

## Heurísticas de Nielsen

Análise heurística do protótipo C.O.G.I.T.O 2.0, aplicativo mobile de assistente financeiro inteligente. Foram avaliadas 19 telas do protótipo (Login, Home/Dashboard, Extrato, Orçamentos, Análise de Gastos, CONRADO/assistente, Perfil, Notificações e os modais de Novo Lançamento e Novo Orçamento), com base nas 10 Heurísticas de Usabilidade de Jakob Nielsen.

01 – Visibilidade do status do sistema

O app apresenta bons indicadores de status em alguns contextos, mas falha em momentos críticos de interação.
* Pontos positivos: indicador "Online" no CONRADO, contador de notificações não lidas, badge de notificações na Home, badges "IA" nas transações categorizadas automaticamente;
* Problemas: orçamento com 83,3% consumido não muda a cor da barra de progresso (sem distinção visual de criticidade); tela de Login sem spinner ou feedback visual durante a autenticação; tooltip do gráfico de barras aparece em inglês;
* Melhorias sugeridas: usar semáforo de cores nas barras de progresso dos orçamentos (verde/amarelo/vermelho) e traduzir/personalizar os tooltips dos gráficos para o português.

02 – Correspondência entre o sistema e o mundo real

O app usa linguagem natural e familiar ao público brasileiro, com terminologia financeira acessível e ícones representativos.
* Pontos positivos: placeholders com linguagem cotidiana (ex: "Ex: Almoço com a família..."), avisos claros e preventivos sobre limite de orçamento, uso de expressões como "83,3% usado" de forma intuitiva;
* Melhorias sugeridas: personalizar o tooltip do gráfico para pt-BR; padronizar o nome do assistente em todo o app como "CONRADO"; revisar ícones de categoria com o público-alvo.

03 – Controle e liberdade do usuário

O app oferece saídas claras em alguns fluxos, mas apresenta falhas em ações destrutivas e fluxos sem reversão.
* Pontos positivos: botão "Cancelar" e ícone "X" no modal de Novo Lançamento, seta de voltar nas telas internas, botão "Marcar todas" nas notificações;
* Problemas: não há opção visível para editar ou excluir um orçamento existente; no modal de Novo Lançamento, após avançar não é possível voltar para editar sem reiniciar o fluxo;
* Melhorias sugeridas: adicionar opção de editar orçamento (ícone de lápis nos cards) e permitir retornar a passos anteriores do fluxo sem perder os dados preenchidos.

04 – Consistência e padrões

O app tem boa consistência visual geral (paleta laranja/navy, cards com radius consistente, tipografia hierárquica), com inconsistências pontuais.
* Pontos positivos: toggles visualmente consistentes entre telas, ícones de categoria repetidos nos mesmos formatos em diferentes telas, tab bar com layout e comportamento padronizados, botões primários sempre em laranja (#E8820C);
* Melhorias sugeridas: criar um Design System formal com componentes de alerta padronizados, customizar os tooltips dos gráficos para seguir o visual do app, revisar hierarquia visual dos cards de Orçamentos.

05 – Prevenção de erros

Vários fluxos permitem ações potencialmente danosas sem confirmação, e formulários aceitam submissão em estados inválidos.
* Pontos positivos: aviso preventivo em card amarelo quando o gasto atinge 80% do orçamento, toggle Semanal/Mensal evita erros de digitação, alertas de orçamento configuráveis;
* Problemas: botão "Criar Orçamento" fica ativo mesmo sem valor definido; ausência de confirmação antes de excluir a conta; sem mensagens de erro para login inválido, campo vazio ou falha de rede;
* Melhorias sugeridas: exibir notificação e badge visual quando o orçamento atingir 70% e 90% do limite; validar formato de e-mail ao sair do campo (onBlur) antes da submissão.

06 – Reconhecimento em vez de memorização

O app aplica bem o princípio de reconhecimento em toda a interface, com ícones consistentes, labels claros e contexto sempre visível.
* Pontos positivos: grid de categorias com ícone + label nos modais, dropdown de categorias com ícone + nome, seção "Acesso Rápido" na Home com ícones e labels, exibição de valores (ex: "R$ 850,50 de R$ 1.000,00") elimina cálculo mental;
* Melhorias sugeridas: adicionar tooltip explicativo ao badge "IA", incluir legenda inline nos gráficos de donut e barras, manter labels de categorias completos e visíveis no gráfico de pizza.

07 – Flexibilidade e eficiência de uso

O app oferece algumas funcionalidades que aumentam a eficiência, mas falta personalização para usuários avançados e atalhos para ações recorrentes.
* Pontos positivos: acesso rápido na Home, filtros no Extrato, ações rápidas no CONRADO, segmented control de tamanho da fonte e modo escuro, botão flutuante (FAB) para adicionar lançamento;
* Problemas: nenhuma opção de autenticação biométrica; sem filtro por período (data inicial/final) no Extrato; sem atalho de swipe para ações comuns;
* Melhorias sugeridas: implementar autenticação biométrica como login rápido e atalho de swipe para ações comuns (ex: excluir/editar transação, como em apps de e-mail).

08 – Estética e design minimalista

O app tem visual moderno e bem construído na maioria das telas, com algumas telas concentrando informação em excesso.
* Pontos positivos: modal de Novo Lançamento limpo e hierarquizado, "Zona de Perigo" destacada visualmente de forma proporcional ao risco, balanço do período em card visualmente eficiente;
* Melhorias sugeridas: corrigir o gráfico de pizza para exibir labels completos, mover o banner de "Plano Premium" para uma seção menos central, arredondar percentuais para números inteiros (ex: 83% em vez de 83,3%).

09 – Ajudar os usuários a reconhecer, diagnosticar e corrigir erros

Um dos pontos mais críticos do protótipo, junto com Prevenção de Erros.
* Pontos positivos: feedback positivo (ex: card verde "Parabéns! Economia em transporte"), notificações confirmando ações realizadas (conta atualizada, orçamento criado);
* Problemas: falta equivalente de feedback para erros; sem estado visual de erro para falha de sincronização bancária; sem opção de corrigir categoria de uma transação diretamente na lista; barras de orçamento não indicam claramente quando o limite é ultrapassado;
* Melhorias sugeridas: adicionar estado de erro com botão "Tentar novamente", permitir edição de categoria direto na lista, usar vermelho e texto "Limite estourado!" quando ultrapassar 100%, criar telas de estado vazio com ilustração e call-to-action.

10 – Ajuda e documentação

O app carece de canais de suporte e documentação contextual em pontos importantes.
* Pontos positivos: campo de chat do CONRADO funciona como suporte conversacional integrado, card de "Atenção" no Novo Orçamento explica o comportamento do alerta, ações rápidas pré-definidas funcionam como guia de uso;
* Problemas: tela de Perfil não possui opção de "Ajuda", "Fale conosco" ou "Central de suporte"; seleção entre "Renda Fixa" e "Renda Variável" não explica o impacto dessa escolha; badge "IA" não tem documentação inline;
* Melhorias sugeridas: criar fluxo de onboarding de 4 telas após o cadastro; adicionar item "Ajuda & Suporte" no menu de Configurações; adicionar tooltip explicativo na seleção de tipo de renda.

Problemas prioritários (ordenados por impacto)

* Alto impacto: tooltip do gráfico em inglês; botão "Criar Orçamento" ativo sem valor definido; ausência de confirmação antes de excluir conta; sem feedback de carregamento (login, salvar lançamento, sincronizar contas); orçamento em 83,3% sem alerta visual diferenciado; sem mensagens de erro para login inválido;
* Médio impacto: inconsistência de nome do assistente (corrigido para CONRADO em todo o app); texto cortado no gráfico de pizza; sem opção de editar/excluir transação no Extrato; sem atalho biométrico ou "lembrar login";
* Baixo impacto: badge "IA" sem explicação do que significa; ausência de central de ajuda/FAQ.

Conclusão

O C.O.G.I.T.O 2.0 é um protótipo bem estruturado visual e funcionalmente, com fluxo principal (Home → Extrato → Orçamentos → Análise → CONRADO) logicamente organizado e identidade visual consistente. O app atende com qualidade às heurísticas de Correspondência com o Mundo Real e Reconhecimento em vez de Memorização. Os pontos críticos estão concentrados em Prevenção de Erros e Recuperação diante de Erros — falhas relevantes para um app que lida com dados financeiros sensíveis. Recomenda-se, após as correções prioritárias, um teste de usabilidade com 5 a 8 usuários reais do perfil-alvo para validar as melhorias.

## Protótipo


## UI / UX

Teste de usabilidade

Foi aplicado um formulário de avaliação com 4 testadores, no qual cada funcionalidade recebeu uma nota de dificuldade (0 a 10) — quanto maior a nota, maior a dificuldade percebida pelo usuário.
* Primeiro Acesso: 100% das respostas em nota 0 (nenhuma dificuldade);
* Configuração inicial da conta: 100% das respostas em nota 0;
* Login Recorrente: 100% das respostas em nota 0;
* Configuração de Orçamentos: 50% nota 0 e 50% nota 1 — maior percepção de dificuldade entre os itens avaliados;
* Registro de Lançamentos (uso diário): 50% nota 0, 25% nota 1 e 25% nota 3;
* Acompanhamento Financeiro: 50% nota 1, 25% nota 2 e 25% nota 3;
* Análise de Gastos: 75% nota 0 e 25% nota 1;
* Gestão de Orçamentos: 100% das respostas em nota 0;
* Uso do CONRADO (assistente IA): 75% nota 0 e 25% nota 1;
* Gestão de Perfil e Configurações: 50% nota 0 e 50% nota 1;
* Ações Destrutivas (com confirmação obrigatória): 75% nota 0 e 25% nota 1;
* Recuperação de Acesso: 50% nota 0 e 50% nota 1.

Depoimentos dos testadores
* Testador 1: relatou ser "muito bom, fácil e interativo";
* Testador 2: considerou boas as funcionalidades, mas apontou leve confusão em algumas ações;
* Testador 3: destacou fácil acesso, navegação satisfatória e boa acessibilidade, especialmente útil para pessoas com dificuldade de estabilização financeira;
* Testador 4: considerou o protótipo bom e intuitivo, sem dificuldades durante o teste.

Conclusão do teste de usabilidade

A maioria das respostas se concentrou entre as notas 0 e 1, indicando que a interface foi considerada intuitiva, acessível e de fácil compreensão. Os comentários qualitativos reforçam essa percepção, destacando facilidade de navegação, interatividade e utilidade do app para o controle financeiro. Devido ao número reduzido de participantes (4 testadores), recomenda-se ampliar a amostra em testes futuros para validar e aumentar a confiabilidade dos resultados.


Identidade visual e paleta de cores

O aplicativo utiliza uma paleta baseada em laranja e azul-marinho (navy), com os botões primários sempre em laranja (#E8820C) e texto branco, mantendo o padrão visual em todo o app. Cards possuem radius consistente e tipografia hierárquica bem definida.

Tipografia

!!!!!!!!!!!HAVER!!!!!!!!!!!!!!!

Acessibilidade

O app oferece opções de personalização de acessibilidade na tela de Perfil, incluindo alternância entre modo claro e escuro, e ajuste de tamanho da fonte.

Experiência do usuário (UX)

O teste de usabilidade com 4 testadores mostrou boa aceitação geral, com a maioria das funcionalidades avaliadas entre as notas 0 e 1 de dificuldade (numa escala de 0 a 10), reforçando que a interface é intuitiva e acessível. O item com maior percepção de dificuldade foi a Configuração de Orçamentos.