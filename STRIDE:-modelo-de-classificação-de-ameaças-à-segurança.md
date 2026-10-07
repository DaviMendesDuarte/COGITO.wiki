**# O que é o STRIDE**

O STRIDE é uma metodologia de modelagem de ameaças (threat modeling) criada na Microsoft, no final da década de 1990, por Loren Kohnfelder e Praerit Garg. Seu objetivo é ajudar equipes de desenvolvimento a identificar, ainda na fase de projeto, o que pode dar errado em termos de segurança em um sistema, antes que ele esteja pronto e exposto a ataques reais.

O nome é um acrônimo formado pelas iniciais, em inglês, de seis categorias de ameaças: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service e Elevation of Privilege. Na prática, funciona como uma lista de verificação: a equipe analisa cada componente do sistema (telas, banco de dados, APIs, comunicação entre serviços) e se pergunta, para cada categoria, "isso poderia acontecer aqui?". Dessa forma, a segurança deixa de ser um remendo feito no final e passa a fazer parte do projeto desde o início.

Cada categoria do STRIDE se relaciona com uma propriedade de segurança que deveria ser garantida. Isso conecta o modelo à Tríade CIA (Confidencialidade, Integridade e Disponibilidade), além de incluir também a autenticidade, o não repúdio e a autorização.

**# O significado de cada letra**

## S: Spoofing (Falsificação de identidade)

Ocorre quando um atacante se passa por outra pessoa ou sistema para obter acesso indevido. É o caso de quem usa a senha roubada de um usuário, forja um token de autenticação ou cria uma página falsa imitando o site original (phishing).

- Propriedade violada: autenticidade.

- Exemplo no C.O.G.I.T.O.: alguém acessar a conta financeira de outro usuário usando credenciais vazadas.

- Defesas comuns: senhas fortes, autenticação multifator (MFA), tokens seguros (como JWT com expiração) e verificação de identidade.

## T: Tampering (Adulteração de dados)

Refere-se à alteração não autorizada de dados ou códigos, seja armazenados, seja em trânsito pela rede. O atacante modifica informações para obter vantagem ou causar prejuízo.

- Propriedade violada: integridade.

- Exemplo: alterar o valor de um lançamento financeiro, mudar o saldo de uma meta ou interceptar e modificar uma requisição entre o aplicativo e o servidor.

- Defesas comuns: criptografia na comunicação (HTTPS/TLS), assinaturas digitais, validação de dados de entrada e controle de permissões de escrita no banco de dados.

## R: Repudiation (Repúdio)

Acontece quando um usuário nega ter realizado uma ação e o sistema não tem como provar o contrário. Sem registros confiáveis, é impossível saber quem fez o quê.

- Propriedade violada: não repúdio (irretratabilidade).

- Exemplo: um usuário apagar um lançamento ou alterar uma configuração e depois afirmar que nunca o fez, sem que exista histórico para comprovar.

- Defesas comuns: logs de auditoria protegidos, registro de data, hora e identificação do usuário em ações sensíveis e assinaturas digitais.

## I: Information Disclosure (Divulgação de informações)

É a exposição de dados a quem não tem autorização para vê-los. Pode ocorrer por falhas de configuração, vazamentos, mensagens de erro que revelam detalhes internos ou falta de criptografia.

- Propriedade violada: confidencialidade.
- Exemplo: vazamento de CPF, saldos e dados bancários dos usuários, algo especialmente grave em um aplicativo financeiro e sujeito à LGPD.
- Defesas comuns: criptografia de dados em repouso e em trânsito (como AES-256), controle de acesso, minimização de dados coletados e mensagens de erro genéricas.

## D: Denial of Service (Negação de serviço)

Consiste em tornar o sistema indisponível para usuários legítimos, normalmente sobrecarregando-o com um volume excessivo de requisições ou explorando falhas que o façam parar de funcionar.

- Propriedade violada: disponibilidade.
- Exemplo: milhares de requisições falsas derrubarem o servidor do aplicativo, impedindo os usuários de consultar suas finanças.
- Defesas comuns: limitação de requisições (rate limiting), balanceamento de carga, monitoramento, backups e uso de serviços de hospedagem com proteção contra ataques.

## E: Elevation of Privilege (Elevação de privilégio)

Ocorre quando alguém obtém um nível de acesso maior do que o permitido. Um usuário comum, por exemplo, consegue executar ações reservadas a administradores.

- Propriedade violada: autorização.
- Exemplo: um usuário do plano gratuito acessar funcionalidades restritas ao plano pago, ou um usuário comum ver dados de outros usuários explorando uma falha de permissão.
- Defesas comuns: princípio do menor privilégio, verificação de permissões no servidor (e não apenas na tela), separação de papéis e revisões de código.

#** Como o STRIDE é aplicado**

O STRIDE costuma ser usado junto com um diagrama de fluxo de dados (DFD), que mostra como a informação circula entre usuários, aplicação, banco de dados e serviços externos. Sobre esse diagrama, a equipe examina cada elemento e cada fluxo, aplica as seis categorias, registra as ameaças encontradas, avalia o risco de cada uma e define as medidas de proteção. Esse processo é repetido sempre que o sistema muda.

#** Relevância para o C.O.G.I.T.O.**

Por lidar com dados financeiros e pessoais sensíveis, como contas bancárias vinculadas via Open Finance, lançamentos, metas e CPF, o C.O.G.I.T.O. está exposto a todas as seis categorias. Aplicar o STRIDE permite antecipar riscos como acessos indevidos, vazamentos e indisponibilidade, e demonstra alinhamento com a LGPD e com os princípios da segurança da informação estudados no curso.
