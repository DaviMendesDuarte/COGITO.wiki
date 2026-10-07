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
