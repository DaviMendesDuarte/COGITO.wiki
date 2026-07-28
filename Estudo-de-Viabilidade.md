# Estudo de Viabilidade

O projeto consiste no desenvolvimento de um sistema mobile de análise financeira, construído em **Flutter (Dart)** para a interface e utilizando **MySQL** como sistema gerenciador de banco de dados. Este documento apresenta a viabilidade do projeto sob quatro perspectivas: operacional, técnica, econômica e de cronograma.

## Viabilidade Operacional

A equipe já possui conhecimento técnico prévio em SQL e modelagem de bancos de dados relacionais, o que garante domínio sobre a estruturação, normalização e manutenção das tabelas necessárias ao funcionamento do sistema. Por outro lado, para a construção da aplicação mobile será necessário um aprofundamento técnico em Flutter/Dart, principalmente nos pontos relacionados à criação de interfaces responsivas, ao gerenciamento de estado da aplicação, à integração com APIs externas e à conexão com o banco de dados remoto hospedado na nuvem.

Entre as ferramentas de apoio ao desenvolvimento estão o Visual Studio Code (ambiente de desenvolvimento), o HeidiSQL (administração do banco de dados), o Flutter SDK (desenvolvimento da aplicação) e o Microsoft Excel (organização e análise complementar dos dados financeiros). Com base nesse cenário, considera-se que o projeto é operacionalmente viável, já que a equipe parte de uma base técnica sólida e tem condições de adquirir os conhecimentos adicionais necessários dentro do período estimado de desenvolvimento.

## Viabilidade Técnica

A escolha das tecnologias se apoia em ferramentas amplamente consolidadas no mercado. O Flutter foi selecionado por permitir a criação de aplicações mobile multiplataforma com bom desempenho a partir de uma única base de código, enquanto o MySQL garante um armazenamento seguro e estruturado das informações financeiras processadas pelo sistema.

O banco de dados será hospedado em um servidor na nuvem, o que possibilita acesso remoto, maior segurança dos dados, realização de backups e a simulação de um ambiente profissional real, evitando que o sistema fique restrito a um ambiente local. Entre as opções de hospedagem consideradas estão serviços com suporte a MySQL, PostgreSQL e SQL Server, como o Cloud SQL da Google Cloud, além de alternativas como VPS (Servidor Virtual Privado) e a plataforma KingHost.

Para o versionamento do código e colaboração entre os integrantes da equipe, será utilizado o GitHub, garantindo controle de versões e backup do projeto. Já a administração do banco de dados ficará a cargo do HeidiSQL, ferramenta que permite a criação de tabelas, execução de consultas SQL, importação e exportação de dados e visualização estruturada das informações armazenadas.

Do ponto de vista de infraestrutura física, o projeto exige computadores para o desenvolvimento e dois smartphones para testes práticos da aplicação, sendo os dispositivos móveis indispensáveis para validar desempenho, compatibilidade e experiência do usuário em condições reais de uso. As máquinas de desenvolvimento precisam atender a requisitos mínimos de processador (1,6 GHz), memória RAM (1 GB, com recomendação de 4 GB ou mais) e espaço em disco (entre 200 MB e 1 GB). Os softwares utilizados possuem compatibilidade com Windows (7, 8, 10 ou 11, 64 bits), macOS (10.11 ou superior, 64 bits) e distribuições Linux como Debian, Ubuntu 20.04+, Red Hat Enterprise Linux 8+ e Fedora 36+, em arquiteturas ARM64 ou x64, o que amplia a flexibilidade de ambiente de trabalho da equipe.

Como funcionalidade adicional, está prevista a integração de um chatbot via API oficial do WhatsApp, o que ampliaria a acessibilidade do sistema ao permitir consultas financeiras e notificações automatizadas por meio de uma plataforma de mensagens amplamente utilizada no Brasil.

## Viabilidade Econômica

Os custos do projeto foram estimados considerando um cenário próximo ao de um desenvolvimento profissional, com atenção à qualidade técnica e à conformidade legal. A aquisição de dois smartphones, orçada em R$ 3.000,00, justifica-se pela necessidade de testes em ambiente real, permitindo validar desempenho, responsividade e compatibilidade entre diferentes dispositivos. A hospedagem em servidor na nuvem, com custo estimado de R$ 320,00 para oito meses, é essencial para disponibilizar o banco de dados remotamente, com armazenamento seguro e acesso contínuo.

A licença do Microsoft 365, no valor de R$ 359,00, será utilizada tanto para organização dos dados financeiros no Excel quanto para a formatação do TCC conforme as normas acadêmicas. O registro de domínio próprio, orçado em R$ 40,00, agrega credibilidade e profissionalismo ao projeto, simulando um produto com potencial real de mercado. As impressões físicas do trabalho, exigência institucional, foram estimadas em R$ 60,00, considerando cerca de 300 folhas a um custo médio de R$ 0,20 cada.

Por fim, a implementação do chatbot via API do WhatsApp foi orçada em R$ 1.200,00 para oito meses, valor que considera a mensalidade de uma plataforma intermediadora e as taxas cobradas por conversa. Somando todos os itens, o custo total estimado do projeto é de **R$ 4.979,00**. Vale destacar que parte dos equipamentos pode já pertencer aos integrantes do grupo, o que tende a reduzir significativamente o custo final — ainda assim, a estimativa apresentada reflete um cenário realista de implementação profissional do sistema.

## Cronograma e Planejamento

O desenvolvimento do projeto seguirá o modelo SDLC (Systems Development Life Cycle), que organiza o processo de criação de software em etapas estruturadas, garantindo maior qualidade no produto final e melhor controle de tempo e recursos, com o objetivo de atender às necessidades dos usuários dentro dos prazos estabelecidos.

Considerando que o projeto deve estar concluído até o início de outubro, o cronograma foi planejado com início em 1º de março, totalizando aproximadamente 214 dias de desenvolvimento (cerca de sete meses), distribuídos em seis etapas principais de duração média de 36 dias cada. Caso alguma etapa seja concluída antes do prazo, o tempo excedente pode ser redistribuído para outras fases que demandem mais desenvolvimento.

Na etapa de **Planejamento** (~21 dias), são definidos os objetivos do projeto, o público-alvo, os softwares e equipamentos necessários, além do próprio cronograma e da estimativa de custos, junto com a análise das funcionalidades exigidas pelos usuários. Em seguida, a fase de **Projeto** (~36 dias) trata da definição estrutural do sistema, incluindo o design da interface, o layout das telas, a modelagem do banco de dados e a criação de diagramas de fluxo de dados — uma base fundamental para que o desenvolvimento posterior siga uma organização lógica coerente com os requisitos definidos.

A etapa de **Implementação** (~100 dias) é a mais longa e concentra a codificação do sistema propriamente dita, com a criação dos componentes da aplicação, a integração das interfaces com o banco de dados e a construção das funcionalidades principais. Paralelamente, a fase de **Testes** ocorre de forma constante ao longo do projeto, com o objetivo de identificar erros, falhas ou inconsistências, avaliar a compatibilidade do sistema em diferentes dispositivos e verificar se as expectativas dos usuários estão sendo atendidas — podendo inclusive revelar oportunidades de melhoria ou novas funcionalidades.

Por fim, a **Implantação** (~10 dias) corresponde à disponibilização do sistema aos usuários finais, com os processos de instalação, configuração e liberação para uso real, garantindo que o software funcione corretamente no ambiente de produção. Já a **Manutenção** (~17 dias) ocorre após a implantação, sendo destinada a corrigir eventuais erros identificados durante o uso e a implementar atualizações e melhorias, assegurando que o sistema continue funcionando adequadamente e possa evoluir conforme novas necessidades dos usuários.