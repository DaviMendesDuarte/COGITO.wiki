##  Requisitos Funcionais

Esta seção lista tudo o que o sistema deverá fazer. O sistema é uma plataforma de controle financeiro pessoal.

* O módulo de **Cadastro** permite o registro do usuário coletando apenas dados essenciais — nome, idade, e-mail, senha, objetivo financeiro e faixa de renda aproximada —, seguindo o princípio de minimização de dados da LGPD e sem solicitar informações sensíveis como CPF. Integrações futuras com bancos devem ocorrer por meios seguros, como o Open Finance Brasil.

* O **Login** permite o acesso à conta por e-mail e senha, com opção de "lembrar usuário", recuperação de senha por link enviado ao e-mail cadastrado e validações de segurança adicionais.

* A **Vinculação bancária** conecta as contas financeiras do usuário ao sistema seguindo o padrão do Open Finance Brasil, com seleção do banco, autorização explícita do usuário, sincronização automática ou manual das transações e indicação do status da conexão.

* Os **Lançamentos** permitem o registro manual de movimentações não captadas automaticamente, com tipo (receita, despesa ou transferência), valor, categoria, data, recorrência, descrição opcional e anexo de comprovante.

* O **Dashboard** é a tela inicial, trazendo saudação personalizada, saldo disponível (com opção de ocultar por privacidade), resumo de receitas e despesas do período e um indicador visual de saúde financeira.

* As **Metas financeiras** permitem definir e acompanhar objetivos ao longo do tempo, com nome, valor objetivo, valor acumulado, data limite, progresso visual e descrição.

* Os **Relatórios** trazem análises mais detalhadas que o dashboard, com resumo do período, gráfico de linha da evolução de despesas, gráfico circular por categoria, lista de categorias com percentuais e ranking de gastos.

* O **CONRADO (AI)** é o assistente financeiro via chat que acessa os dados registrados para identificar padrões, sugerir metas e orçamentos personalizados e apoiar o planejamento financeiro do usuário.

* As **Notificações** mantêm o usuário informado sobre movimentações, orçamento, lançamentos recorrentes, metas, sugestões do Cogito AI e mensagens do sistema.

##  Requisitos Não Funcionais

* As **Preferências do usuário** permitem personalizar o sistema conforme hábitos e necessidades: tema claro ou escuro, configurações de segurança, preferências de notificação, tamanho de fonte, idioma, moeda padrão e exportação de dados.

* O **Desempenho** garante respostas rápidas: inicialização em até 2 segundos, navegação em até 1 segundo, sincronização bancária em até 10 segundos e resposta do CONRADO em até 3 segundos.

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


01 – Login

<img width="496" height="907" alt="login" src="https://github.com/user-attachments/assets/8496d2f8-b28a-4b4f-b4a5-37124cc6183c" />

Tela de entrada do sistema, permitindo que o usuário se autentique para acessar suas informações financeiras.
* Objetivo: autenticar o usuário no sistema;
* Funcionalidades: login por e-mail e senha, opção "Esqueci minha senha", login social via Google, atalho para Cadastro;
* Componentes utilizados: logo e nome do app (COGITO) com slogan "Seu assistente financeiro inteligente", campos de e-mail e senha (com ícones e opção de mostrar/ocultar senha), botão primário "Entrar", divisor "ou", botão secundário "Continuar com Google", texto de apoio "Não tem uma conta? Cadastre-se", banner "Powered by IA — Categorização automática e insights inteligentes";
* Fluxo de navegação: primeira tela do fluxo de entrada; leva à Recuperação de senha, ao Cadastro ou, após login bem-sucedido, à tela Início;
* Decisões de design: fundo em azul-marinho na parte superior (identidade visual) contrastando com o card branco arredondado do formulário; botão principal em laranja (cor de destaque da marca) para reforçar a ação primária da tela; reforço da proposta de valor do app (IA) já na tela de login.

02 – Cadastro

<img width="514" height="895" alt="cadastro2" src="https://github.com/user-attachments/assets/29f66b2c-88db-4f62-bb6c-ad658734d308" />
<img width="466" height="893" alt="cadastro 2" src="https://github.com/user-attachments/assets/ea785b7e-77c6-4b53-9448-3d250ee41912" />

Tela de criação de conta para novos usuários do sistema.
* Objetivo: coletar os dados essenciais para registrar um novo usuário na plataforma;
* Funcionalidades: preencher dados pessoais, definir senha, selecionar tipo de renda, aceitar termos de uso e política de privacidade, criar conta, cadastrar-se via Google;
* Componentes utilizados: logo e nome do app (COGITO) com chamada "Comece sua jornada financeira", campos de Nome completo, E-mail, Telefone (opcional), Idade (opcional) e Senha (com indicação de mínimo de caracteres e opção de mostrar/ocultar), campo de Confirmar senha, seleção de "Tipo de Renda" (Renda Fixa / Renda Variável, com destaque visual da opção selecionada), checkbox de aceite dos Termos de Uso e Política de Privacidade (com links), botão primário "Criar conta", divisor "ou", botão secundário "Continuar com Google", link "Já tem uma conta? Entrar";
* Fluxo de navegação: acessada a partir do link "Cadastre-se" na tela de Login; ao concluir o cadastro, o fluxo segue para a tela Início; o link "Entrar" retorna à tela de Login;
* Decisões de design: mesma identidade visual da tela de Login (fundo navy no topo, card branco arredondado), mantendo consistência entre as telas de autenticação; apenas Nome, E-mail e Senha são obrigatórios, enquanto Telefone e Idade são opcionais, reduzindo a fricção no cadastro; campo de Tipo de Renda já solicitado no cadastro, antecipando a personalização das recomendações do CONRADO desde o início do uso.

03 – Início (Home/Dashboard)

<img width="511" height="1030" alt="Home1" src="https://github.com/user-attachments/assets/3bcde24e-7e35-4514-8ba7-2fcd26c0c51a" />
<img width="506" height="1024" alt="Home2" src="https://github.com/user-attachments/assets/0917ebea-e472-402f-a3da-963856f88bc1" />


Tela principal do sistema, exibida logo após o login, reunindo uma visão geral das finanças do usuário.
* Objetivo: apresentar de forma rápida e visual a situação financeira atual do usuário;
* Funcionalidades: visualizar saldo total consolidado (com opção de ocultar/exibir via ícone de olho), navegar entre contas (carrossel), acessar insight gerado por IA com atalho direto para o CONRADO, acessar Planos Premium, acessar o Modo Freelancer, acesso rápido a Análise/Orçamentos/Contas, visualizar progresso das Metas Financeiras, visualizar transações recentes, adicionar novo lançamento (botão flutuante);
* Componentes utilizados: header com logo, nome do app e ícone de notificações (com badge de não lidas), card de saldo total, card de insight da IA, banner de Plano Premium, card de Modo Freelancer, grid de "Acesso Rápido" (ícone + label), cards de progresso das metas (com barra de progresso e valores), lista de transações recentes (ícone de categoria, badge "IA" para categorização automática, valor colorido por tipo), botão flutuante (FAB) de adicionar, tab bar inferior fixa (Extrato, Orçamentos, Início, CONRADO, Perfil);
* Fluxo de navegação: acessada após o Login; dá acesso à navegação principal (Extrato, Orçamentos, CONRADO, Perfil), ao modal de Novo Lançamento (via FAB), às Notificações (via sino) e às demais telas secundárias via "Acesso Rápido" e cards da tela;
* Decisões de design: hierarquia visual clara, com o saldo em destaque no topo em card escuro (navy); uso de badges "IA" nas transações categorizadas automaticamente para reforçar a proposta de assistente inteligente; cores semânticas para valores (verde para receita, vermelho para despesa).

04 – Extrato

Tela de consulta detalhada das movimentações financeiras, dividida em duas abas: Transações e Relatórios.

<img width="498" height="1024" alt="extrato" src="https://github.com/user-attachments/assets/b98e5371-4749-4195-a612-4418c2dcbf0a" />


Aba Transações:
* Objetivo: permitir consulta e busca detalhada de todas as transações registradas;
* Funcionalidades: buscar transação por texto, filtrar por categoria, alternar entre visualização em cards ou lista, exportar dados (Excel), navegar para Orçamentos/Metas/Análise;
* Componentes utilizados: cards de resumo (Receitas em verde, Despesas em vermelho), campo de busca, dropdown de categoria, botões de atalho coloridos (Orçamentos, Metas, Exportar, Análise), toggle de visualização (grid/lista), lista de transações com ícone, categoria, data, badge "IA" e valor;

<img width="502" height="1028" alt="extrato2" src="https://github.com/user-attachments/assets/b240aaad-15d1-40d6-93f5-bbca285e1174" />

Aba Relatórios:
* Objetivo: apresentar análises visuais consolidadas do período selecionado;
* Funcionalidades: selecionar período (dropdown de mês/ano), visualizar balanço do período, visualizar distribuição de despesas por categoria e comparativo mensal;
* Componentes utilizados: seletor de período, card de balanço (Receitas, Despesas, Saldo), gráfico de rosca (donut) de despesas por categoria com legenda percentual, gráfico de barras comparativo mensal;

* Fluxo de navegação: acessada a partir da tab bar inferior (ícone Extrato) ou de "Análise" na Home; a aba Relatórios é alcançada pelo toggle "Transações/Relatórios" dentro da própria tela;
* Decisões de design: separação clara entre dado bruto (Transações) e dado analisado (Relatórios) na mesma tela via abas, evitando duplicar telas; uso de cores consistentes por categoria entre o gráfico de rosca e a legenda.

05 – Orçamentos

<img width="499" height="1032" alt="orçamento" src="https://github.com/user-attachments/assets/654aa835-f0ac-4b7b-a921-efe3daf247cc" />

Tela de controle de gastos por categoria, com definição de limites mensais.
* Objetivo: permitir ao usuário definir e acompanhar limites de gastos por categoria;
* Funcionalidades: visualizar orçamento total consolidado, criar novo orçamento, editar orçamento existente, exportar dados;
* Componentes utilizados: card de orçamento total (limite mensal, gasto, restante, percentual usado, barra de progresso), lista de cards por categoria (ícone, valor gasto/limite, barra de progresso colorida, ícone de editar, status textual — "Crítico", "Atenção", "Seguro");
* Fluxo de navegação: acessada pela tab bar inferior ou pelo botão "Orçamentos" no Extrato; o botão "+ Novo" leva ao modal de Novo Orçamento;
* Decisões de design: sistema de cores semânticas nas barras de progresso e status (vermelho/"Crítico" acima de ~75% de uso, amarelo/"Atenção" em uso intermediário, verde/"Seguro" para uso baixo), permitindo leitura rápida da situação de cada categoria sem precisar interpretar números.

06 – CONRADO (Assistente Financeiro IA)

<img width="500" height="1027" alt="conrado" src="https://github.com/user-attachments/assets/4028fa3d-a9c0-4142-8f87-dbb4919a1407" />


Tela do assistente inteligente do sistema, que interpreta os dados financeiros do usuário e oferece insights e sugestões.
* Objetivo: oferecer suporte inteligente e conversacional para interpretação das finanças do usuário;
* Funcionalidades: visualizar dicas rotativas, visualizar insights automáticos (alertas, elogios por economia, metas atingíveis), acessar ações rápidas pré-definidas (Analisar meus gastos, Dicas de economia, Revisar orçamentos, Projeção futura), enviar pergunta livre por texto;
* Componentes utilizados: header com avatar, nome, indicador "Online", balão de fala com dica e botão "Outra dica", cards de insight com ícone e cor semântica (atenção em amarelo, positivo em verde, oportunidade em azul), grid de ações rápidas (ícone + label), campo de texto com botão de enviar;
* Fluxo de navegação: acessada pela tab bar inferior ou pelo atalho "Falar com CONRADO" na Home;
* Decisões de design: identidade visual própria para o assistente (coroa como símbolo, indicador de status "Online" para reforçar sensação de assistente ativo), uso de cores semânticas nos cards de insight para comunicar o tom da mensagem (alerta, elogio, oportunidade) rapidamente.

07 – Novo Lançamento:

<img width="524" height="665" alt="Novo lançamento" src="https://github.com/user-attachments/assets/523b067f-b2df-43fc-a2c5-eada5e7f6675" />

Formulário para registro manual de uma movimentação financeira.
* Objetivo: permitir o registro rápido de uma receita, despesa ou transferência;
* Funcionalidades: informar valor, descrição, data e categoria do lançamento;
* Componentes utilizados: campo numérico de valor (com prefixo R$), campo de descrição com placeholder de exemplo, seletor de data (com valor padrão "Hoje"), grid de seleção de categoria (ícone + label, com destaque visual da opção selecionada), botões "Cancelar" e "Continuar";
* Fluxo de navegação: acionado via botão flutuante (FAB) na Home; ao continuar, prossegue no fluxo de lançamento; "Cancelar" ou "X" fecham o modal sem salvar;
* Decisões de design: apresentado como modal (sobreposição) em vez de tela cheia, mantendo o contexto da tela anterior; grid de categorias com ícones ilustrativos para reconhecimento rápido, reduzindo a necessidade de leitura de texto.

08 – Perfil

<img width="500" height="1031" alt="perfil" src="https://github.com/user-attachments/assets/a12e2e0f-5dd7-4042-8696-7eed940540a9" />
<img width="504" height="1032" alt="perfil2" src="https://github.com/user-attachments/assets/6d9756bc-9347-4497-b414-b4e0771ba278" />


Tela de gerenciamento de dados pessoais, plano, preferências e configurações da conta.
* Objetivo: centralizar as informações da conta e as opções de configuração do usuário;
* Funcionalidades: visualizar dados pessoais, fazer upgrade de plano, ativar modo escuro, ajustar tamanho da fonte, ativar/desativar notificações push, definir tipo de renda (fixa ou variável), acessar contas vinculadas, acessar privacidade, acessar ajuda e suporte, excluir conta, sair da conta;
* Componentes utilizados: header com botão de editar, card de identificação (avatar, nome, e-mail, telefone), card de "Planos e Assinatura" com botão de upgrade, bloco de "Configurações" (toggle de modo escuro, seletor de tamanho de fonte em três opções, toggle de notificações), seletor de "Tipo de Renda" (dois cards clicáveis), lista de "Configurações Avançadas" (Minhas Contas, Vincular Contas, Privacidade, Ajuda & Suporte, cada uma com ícone, label, descrição e seta), bloco "Zona de Perigo" (Excluir Conta e Sair da Conta, com aviso "Esta ação não pode ser desfeita"), rodapé com versão do app;
* Fluxo de navegação: acessada pela tab bar inferior; "Sair da Conta" retorna o usuário à tela de Login; os itens da lista levam às respectivas telas secundárias (Vincular Contas, Privacidade, etc.);
* Decisões de design: separação visual clara da "Zona de Perigo" com borda e texto em vermelho, sinalizando risco antes de ações destrutivas (excluir conta); opções de acessibilidade (fonte, modo escuro) agrupadas e de fácil acesso, próximas ao topo da tela.

09 – Notificações

<img width="501" height="890" alt="notificação" src="https://github.com/user-attachments/assets/01c69296-0e02-4c01-ae76-15d3ded2eca1" />

Central de alertas e avisos do sistema.
* Objetivo: manter o usuário informado sobre eventos relevantes relacionados às suas finanças;
* Funcionalidades: visualizar notificações separadas por "Hoje" e "Anteriores", marcar todas como lidas;
* Componentes utilizados: banner de resumo ("X notificações novas"), botão "Marcar todas", cards de notificação com ícone, título, descrição, indicador de não lida (bolinha) e tempo relativo ("2h atrás", "1 dia");
* Fluxo de navegação: acessada pelo ícone de sino na Home; retorna à Home pela seta de voltar;
* Decisões de design: uso de cor na borda lateral esquerda de cada card para indicar o tipo de notificação (alerta em laranja/vermelho, positivo em verde, informativo em azul), permitindo leitura rápida do tom da notificação antes mesmo de ler o texto.

10 – Planejamento – Renda Variável (Modo Freelancer)

<img width="508" height="1027" alt="renda variavel" src="https://github.com/user-attachments/assets/cb750843-14a5-4f4e-b642-02b1859d1b77" />

Tela voltada a usuários com renda variável, com projeções e recomendações automáticas de orçamento.
* Objetivo: auxiliar usuários com renda instável (freelancers/autônomos) a planejar seus gastos com base no histórico de ganhos;
* Funcionalidades: visualizar média de renda dos últimos meses, visualizar evolução da renda ao longo do tempo, visualizar orçamento recomendado por categoria, acessar dicas específicas para renda variável;
* Componentes utilizados: card de destaque "Mês Bom Detectado!" com recomendação de quanto guardar, card de "Média de Renda" (com valores de menor e maior renda do período), gráfico de linha de "Evolução da Renda" com linha de média tracejada, bloco de "Orçamento Recomendado" com barras de progresso por categoria (Despesas Fixas, Fundo de Emergência, Poupança/Investimentos), seção de dicas;
* Fluxo de navegação: acessada pelo botão "Acessar Planejamento" no card "Modo Freelancer" da Home;
* Decisões de design: uso de insight automático em destaque (card verde) logo no topo para dar valor imediato ao usuário; recomendação de orçamento já pré-calculada nas proporções 70/15/15 (fixo/emergência/investimento), reduzindo a necessidade de planejamento manual.

11 – Planos e Assinatura

<img width="516" height="894" alt="Plano1" src="https://github.com/user-attachments/assets/04e7a4bf-cfc8-4fa6-b2de-4899cc7e2614" />
<img width="514" height="892" alt="Plano2" src="https://github.com/user-attachments/assets/bab9f9b1-25ea-4ecc-aceb-631e3eeee889" />
<img width="514" height="891" alt="Plano3" src="https://github.com/user-attachments/assets/92d33c8c-2831-4340-84f0-d2c4a4912ae3" />

Tela de comparação e upgrade de plano do sistema.
* Objetivo: apresentar os planos disponíveis e permitir upgrade do usuário;
* Funcionalidades: visualizar plano atual, comparar recursos entre planos (Gratuito e Pro), realizar upgrade;
* Componentes utilizados: banner de destaque com ícone de coroa e chamada "Desbloqueie todo o potencial do COGITO", card de "Plano Atual", cards de plano (Gratuito e Pro) com preço, selo "POPULAR" no plano Pro, lista de recursos com ícone de check, botão de ação por plano;
* Fluxo de navegação: acessada a partir da tela de Perfil (card "Planos e Assinatura") ou do banner "Plano Premium" na Home;
* Decisões de design: destaque visual (borda azul e selo "POPULAR") no plano pago para direcionar a atenção do usuário; comparação lado a lado dos recursos para facilitar a decisão de upgrade.

12 – Análise de Gastos

<img width="499" height="898" alt="analise de gastos" src="https://github.com/user-attachments/assets/80567bf8-3d51-4a66-af2a-5c49093fd8b7" />

Tela dedicada à visualização detalhada da distribuição de despesas por categoria.
* Objetivo: apresentar uma análise visual aprofundada dos gastos do usuário no período;
* Funcionalidades: visualizar distribuição percentual de gastos por categoria, consultar detalhamento de valores por categoria com variação em relação ao período anterior;
* Componentes utilizados: gráfico de pizza colorido por categoria (com percentuais), lista de "Detalhamento por Categoria" com ícone, valor, barra de progresso e indicador de variação (seta e percentual, em vermelho para aumento e verde para redução de gasto);
* Fluxo de navegação: acessada pelo atalho "Análise" no "Acesso Rápido" da Home ou pelo botão "Análise" no Extrato;
* Decisões de design: uso de setas e cores (vermelho/verde) para indicar rapidamente se o gasto da categoria aumentou ou diminuiu em relação ao período anterior, complementando o gráfico de pizza com contexto de tendência.

13 – Metas Financeiras

<img width="502" height="893" alt="meta finaceiras" src="https://github.com/user-attachments/assets/af8a0e63-af58-4680-9819-9fb1bbca122f" />

Tela de definição e acompanhamento de objetivos financeiros de médio/longo prazo.
* Objetivo: permitir ao usuário criar, acompanhar e gerenciar metas financeiras;
* Funcionalidades: criar nova meta, adicionar valor a uma meta existente, editar ou excluir meta, filtrar entre metas concluídas e em andamento, receber dica inteligente de quanto guardar por mês;
* Componentes utilizados: botão "+ Nova", cards de meta (ícone, nome, prazo, barra de progresso, valor atual/valor objetivo, percentual), botão "+ Adicionar" por meta, ícones de editar e excluir, card de "Dica Inteligente" (recomendação calculada), abas de filtro "Concluídas" / "Em andamento";
* Fluxo de navegação: acessada pelo atalho no Extrato ("Metas") ou por outras entradas do sistema; o botão "+ Nova" leva à criação de meta;
* Decisões de design: card de dica inteligente com cálculo automático (ex: "economizar R$ 542/mês"), reforçando o papel do sistema como assistente ativo e não apenas repositório de dados.

14 – Minhas Contas

<img width="502" height="894" alt="minha contas" src="https://github.com/user-attachments/assets/6fc5ed6f-b2b8-4b5e-aff4-f8b8a57d6a9a" />

Tela de visão consolidada das contas bancárias e cartões vinculados ao sistema.
* Objetivo: apresentar o panorama patrimonial do usuário a partir das contas conectadas;
* Funcionalidades: visualizar patrimônio total, visualizar dívidas totais, consultar saldo individual de cada conta/cartão, sincronizar dados manualmente, adicionar nova conta;
* Componentes utilizados: cards de resumo (Patrimônio, Dívidas), seção "Contas Bancárias" com cards individuais (nome, saldo, horário da última atualização, ícone de sincronização), seção "Cartões de Crédito" com card de fatura (valor negativo em vermelho), aviso de segurança sobre criptografia;
* Fluxo de navegação: acessada pelo atalho "Contas" no "Acesso Rápido" da Home; o botão "+ Adicionar" leva ao modal de Adicionar Conta Bancária;
* Decisões de design: separação visual clara entre "Contas Bancárias" (saldo positivo, cor navy) e "Cartões de Crédito" (saldo devedor destacado em vermelho), evitando que o usuário confunda patrimônio disponível com dívida; mensagem de segurança reforçando confiança na sincronização bancária (Open Finance).

15 –  Novo Orçamento:

<img width="512" height="523" alt="novo orçamento" src="https://github.com/user-attachments/assets/8526c670-48e7-4896-9af2-c71d7f988b74" />

Formulário para criação de um orçamento por categoria.
* Objetivo: permitir a criação de um limite de gasto mensal para uma categoria específica;
* Funcionalidades: selecionar categoria, definir limite mensal, salvar orçamento;
* Componentes utilizados: grid de seleção de categoria (ícone + label), campo numérico de limite mensal (prefixo R$), texto informativo sobre alerta automático em 75% do orçamento, botões "Cancelar" e "Salvar Orçamento";
* Fluxo de navegação: acionado pelo botão "+ Novo" na tela de Orçamentos; "Cancelar" ou "X" fecham o modal sem salvar;
* Decisões de design: aviso informativo integrado ao próprio formulário (não apenas depois de criado), antecipando ao usuário como funciona o sistema de alerta antes mesmo de ele salvar o orçamento — reforço de prevenção de erros e transparência.

16 – Modo Freelancer: Visão Geral

<img width="502" height="889" alt="modo freelande VG" src="https://github.com/user-attachments/assets/ea212e71-3237-471a-8dcd-a602b2005492" />

Aba inicial do Modo Freelancer, com panorama da atividade profissional do usuário.
* Objetivo: apresentar uma visão consolidada da atividade profissional (clientes e despesas) de usuários com o Modo Freelancer ativado;
* Funcionalidades: visualizar número de clientes ativos e projetos, visualizar distribuição de receita por cliente, consultar despesas profissionais por categoria;
* Componentes utilizados: selo "PREMIUM", abas internas (Visão Geral / Clientes / Separação), cards de indicadores (Clientes Ativos, Projetos), gráfico de pizza "Receita por Cliente", lista "Despesas Profissionais" por categoria;
* Fluxo de navegação: acessada pelo card "Modo Freelancer" na Home; navega internamente para as abas Clientes e Separação;
* Decisões de design: selo "PREMIUM" em destaque no topo, reforçando que a funcionalidade faz parte do plano pago; separação clara entre visão consolidada (Visão Geral), gestão individual (Clientes) e controle contábil (Separação) por meio de abas, evitando sobrecarregar uma única tela.

17 – Modo Freelancer: Clientes

<img width="495" height="902" alt="modo freelancer CL" src="https://github.com/user-attachments/assets/d97dbce3-9cb2-4284-bf1a-7dc728d43bf1" />

Aba de gestão individual dos clientes do usuário freelancer.
* Objetivo: permitir o acompanhamento financeiro por cliente/projeto;
* Funcionalidades: adicionar novo cliente, consultar total faturado por cliente e quantidade de projetos;
* Componentes utilizados: botão "+ Adicionar Novo Cliente", cards de cliente (ícone, nome, quantidade de projetos, valor total faturado, barra de progresso);
* Fluxo de navegação: acessada pela aba "Clientes" dentro do Modo Freelancer; o botão "+ Adicionar Novo Cliente" leva à criação de um novo cliente;
* Decisões de design: uso de ícones diferentes por tipo de cliente (empresa, startup, pessoa física, agência) para reconhecimento visual rápido dentro da lista.

18 – Modo Freelancer: Separação

<img width="504" height="889" alt="modo freelancer Sp" src="https://github.com/user-attachments/assets/ec009ed8-2e27-4f0e-bffe-b382a9555174" />

Aba de separação automática entre finanças pessoais e profissionais.
* Objetivo: evitar a mistura entre dinheiro pessoal e profissional, facilitando o controle financeiro e a declaração de impostos;
* Funcionalidades: visualizar total de receitas profissionais e despesas pessoais, consultar transações recentes já categorizadas automaticamente como pessoal ou profissional;
* Componentes utilizados: cards de resumo "Profissional" e "Pessoal" (cores azul e roxo, respectivamente), lista de "Transações Recentes" com identificação de origem (ícone de maleta para profissional, ícone de pessoa para pessoal), card informativo "Separação Automática";
* Fluxo de navegação: acessada pela aba "Separação" dentro do Modo Freelancer;
* Decisões de design: uso de cores distintas (azul para profissional, roxo para pessoal) consistentes em toda a tela para reforçar a separação visualmente, além da separação textual/categórica.

19 – Vincular Contas

<img width="483" height="895" alt="vincular conta" src="https://github.com/user-attachments/assets/4cd78e15-098f-4a22-92d7-e83ebf22965f" />

Tela de gerenciamento das conexões bancárias via Open Finance.
* Objetivo: permitir a vinculação e o gerenciamento de contas bancárias externas;
* Funcionalidades: visualizar contas já vinculadas, remover conta vinculada, adicionar nova conta a partir de bancos populares pré-listados;
* Componentes utilizados: aviso de "Sincronização Segura", lista de "Contas Vinculadas" (ícone do banco, tipo de conta, dígitos finais, ícone de excluir), grid de "Bancos Populares" (ícone + nome do banco) para vinculação rápida, botão "+ Nova";
* Fluxo de navegação: acessada a partir de "Vincular Contas" no Perfil; leva ao modal de "Adicionar Conta Bancária";
* Decisões de design: grid de bancos populares com ícones/cores reconhecíveis da marca de cada banco, reduzindo a fricção do processo de vinculação; mensagem de segurança logo no topo para gerar confiança antes de qualquer ação sensível.

20 –  Adicionar Conta Bancária:

<img width="508" height="538" alt="adiciona nova conta bancaria" src="https://github.com/user-attachments/assets/54c4f731-5536-4402-a8e1-f5ce20e7a228" />

Formulário para vinculação manual de uma conta bancária.
* Objetivo: coletar os dados necessários para vincular uma nova conta bancária ao sistema;
* Funcionalidades: informar nome do banco, tipo de conta, últimos 4 dígitos e tipo de renda associada à conta;
* Componentes utilizados: campos de texto (Nome do Banco, Últimos 4 Dígitos), dropdown (Tipo de Conta), seleção de Tipo de Renda (Renda Fixa / Renda Variável, com destaque visual da opção selecionada), botões "Cancelar" e "Adicionar";
* Fluxo de navegação: acionado pelo botão "+ Nova" na tela de Vincular Contas; "Cancelar" ou "X" fecham o modal sem salvar;
* Decisões de design: apenas os últimos 4 dígitos da conta são solicitados (não o número completo), reforçando privacidade e segurança dos dados bancários mesmo no cadastro manual.

21 – Privacidade

<img width="502" height="892" alt="privacidade 1" src="https://github.com/user-attachments/assets/e7b68ca0-e97e-452c-8d3f-c93d503bc4b9" />
<img width="502" height="897" alt="privacidade2" src="https://github.com/user-attachments/assets/cdc9cb64-f85d-46d5-8acb-7e71b05f50b5" />

Tela informativa sobre o tratamento de dados do usuário pelo sistema.
* Objetivo: comunicar de forma transparente como os dados do usuário são coletados, usados e protegidos;
* Funcionalidades: consultar informações sobre monitoramento de segurança, uso de dados pela IA, compromissos de privacidade da empresa, contato com a equipe de privacidade;
* Componentes utilizados: card "Monitoramento Contínuo", bloco "Como Usamos Seus Dados" (lista com tópicos: Categorização Inteligente, Insights Personalizados, Alertas Proativos), card "Nosso Compromisso" (lista de compromissos com ícones de check, incluindo conformidade com a LGPD), link de contato por e-mail, data da última atualização;
* Fluxo de navegação: acessada a partir de "Privacidade" no Perfil;
* Decisões de design: uso de card verde para o bloco "Nosso Compromisso", associando a cor a confiança e segurança; menção explícita à LGPD e ao direito de exclusão de dados, alinhando a interface aos requisitos legais já definidos nos Requisitos Não Funcionais (privacidade).

22 – Ajuda & Suporte

<img width="500" height="891" alt="ajuda   suporte" src="https://github.com/user-attachments/assets/8f51328d-1885-4bab-9e92-6ef86e38ba9e" />

Central de suporte e perguntas frequentes do sistema.
* Objetivo: oferecer autoatendimento e suporte ao usuário sobre o funcionamento do app;
* Funcionalidades: consultar perguntas frequentes (FAQ) em formato expansível (acordeão), enviar e-mail para a equipe de suporte;
* Componentes utilizados: banner "Central de Suporte", lista de perguntas frequentes em acordeão (com seta indicando expansão), bloco "Ainda precisa de ajuda?" com atalho de e-mail;
* Fluxo de navegação: acessada a partir de "Ajuda & Suporte" no Perfil;
* Decisões de design: perguntas frequentes cobrindo especificamente as funcionalidades mais complexas do sistema (categorização por IA, Modo Freelancer, diferença entre renda fixa e variável), antecipando as dúvidas mais prováveis dos usuários e reduzindo a necessidade de contato direto com o suporte.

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

A Tipografia utiliza duas famílias: **Gotham Bold** para o logotipo, mantendo consistência com a identidade visual da marca, e **Roboto** para os textos do sistema como um todo, escolhida por ser simples e profissional.

Acessibilidade

O app oferece opções de personalização de acessibilidade na tela de Perfil, incluindo alternância entre modo claro e escuro, e ajuste de tamanho da fonte.

Experiência do usuário (UX)

O teste de usabilidade com 4 testadores mostrou boa aceitação geral, com a maioria das funcionalidades avaliadas entre as notas 0 e 1 de dificuldade (numa escala de 0 a 10), reforçando que a interface é intuitiva e acessível. O item com maior percepção de dificuldade foi a Configuração de Orçamentos.