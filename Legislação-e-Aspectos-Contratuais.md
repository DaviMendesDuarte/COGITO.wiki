<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Legislação, Normas ISO e ABNT — C.O.G.I.T.O.</h1>
<h2>1. LGPD — Lei Geral de Proteção de Dados (Lei nº 13.709/2018)</h2>
<p><strong>Princípios Gerais (Art. 6º):</strong> boa-fé, finalidade, adequação, necessidade, livre acesso, qualidade, transparência, segurança, prevenção, não discriminação e responsabilização. O C.O.G.I.T.O. aplica esses princípios em autenticação, sincronização Open Finance e categorização por IA, com política de privacidade clara, coleta mínima de dados, criptografia AES-256/TLS 1.3 e logs de auditoria.</p>
<p><strong>Consentimento Explícito (Art. 7º, I; Art. 8º; Art. 11, I):</strong> exige manifestação livre, informada e inequívoca, sendo específica e destacada para dados sensíveis. O sistema exige consentimento granular no cadastro, autenticação, vinculação bancária e notificações, com checkboxes separados, revogação pelas configurações e registro auditável.</p>
<p><strong>Dados Sensíveis e Biometria (Art. 5º, II; Art. 11, II, g):</strong> biometria e dados bancários só podem ser usados para prevenção de fraude e segurança. O C.O.G.I.T.O. armazena apenas hashes biométricos (nunca dados brutos), com AES-256, MFA, detecção de fraudes e exclusão imediata via PIN alternativo.</p>
<p><strong>Vinculação Bancária e Open Finance (Art. 7º, V e IX; Art. 16):</strong> exige base contratual/interesse legítimo e proíbe armazenamento de credenciais. O sistema usa tokens OAuth efêmeros e exclui automaticamente as transações após revogação do consentimento.</p>
<p><strong>Processamento por IA (Art. 20; Art. 6º, VII-IX):</strong> decisões automatizadas que afetem interesses precisam de revisão humana e transparência. O Cogito AI conta com botão "explicar decisão", logs anonimizados e possibilidade de override manual.</p>
<p><strong>Direitos dos Titulares (Art. 9º; Art. 18):</strong> confirmação, acesso, correção, eliminação, portabilidade e revogação, sem custo ou negativa injustificada. O sistema oferece exportação em CSV/JSON (em até 15 dias), exclusão completa (inclusive backups) e uma seção "Meus Dados", além de contato direto com o DPO.</p>
<p><strong>Segurança (Art. 46-49; Art. 6º, VII):</strong> exige medidas técnicas contra acessos indevidos, RIPD e notificação à ANPD em 72h para incidentes. O C.O.G.I.T.O. implementa TLS 1.3, AES-256, MFA, RIPD pré-lançamento e testes de penetração anuais.</p>
<p><strong>Vedação ao Compartilhamento (Art. 7º, §5º; Art. 26):</strong> exige consentimento específico para compartilhamento de dados. O sistema usa opt-in granular para notificações e possui cláusula contratual que veda a venda de dados.</p>
<p><strong>Riscos Jurídicos (Art. 42; Art. 52):</strong> multas de até 2% do faturamento, ações por danos morais e responsabilização solidária em caso de falhas. As funcionalidades de segurança e transparência do C.O.G.I.T.O. mitigam esses riscos.</p>
<hr>
<h2>2. Leis Municipais (Mogi Guaçu)</h2>

Lei | Exigências | Aplicação ao C.O.G.I.T.O.
-- | -- | --
Lei nº 2.993/1992 — Código Tributário Municipal | Cadastro fiscal, declaração e pagamento de tributos (IPTU, ISSQN, ITBI), emissão de documentos fiscais | Não se aplica — o app é apenas ferramenta de controle financeiro pessoal, sem cobrança, intermediação ou integração com sistemas da prefeitura
Lei nº 1.037/1973 — Código de Posturas do Município | Licença municipal, taxas de funcionamento, normas para atividades no município | Não se aplica — serviço 100% digital, sem local físico ou anúncios públicos
Lei nº 5.217/2019 — Acesso à Informação Municipal | Disponibilizar/responder pedidos de informações públicas | Aplicável apenas se o app usar dados públicos da prefeitura — nesse caso, a origem é sempre indicada com transparência
Lei nº 5.544/2021 — Diário Oficial do Município | Publicação de atos, contratos e legislação municipal | O sistema pode usar o Diário Oficial como fonte para incorporar mudanças legais que afetem as finanças dos usuários


<hr>
<h2>4. Leis Federais (Brasil)</h2>
<p><strong>LC nº 105/2001 — Sigilo Bancário:</strong> exige sigilo absoluto de operações bancárias. O C.O.G.I.T.O. não é instituição financeira e não acessa dados bancários diretamente — usa APIs Open Finance com tokens OAuth efêmeros, sem armazenar credenciais.</p>
<p><strong>Lei nº 8.078/1990 — Código de Defesa do Consumidor:</strong> exige informação clara, reparação de defeitos e proibição de práticas abusivas. O sistema conta com dashboard transparente, termos claros, suporte 24/7 e revogação gratuita de consentimento.</p>
<p><strong>Lei nº 12.965/2014 — Marco Civil da Internet:</strong> exige privacidade, sigilo de comunicações e manutenção de logs por 6 meses. O sistema mantém logs criptografados com anonimização de IP, MFA obrigatória e comunicações via TLS 1.3.</p>
<p><strong>Resolução Conjunta CMN/BCB nº 1/2020 — Open Finance:</strong> exige consentimento específico por tipo de compartilhamento. O C.O.G.I.T.O. atua apenas como cliente final, com consentimento granular por meio de checkboxes separados.</p>
<p><strong>Resolução BCB nº 400/2024 — Governança Open Finance:</strong> exige governança definitiva com comitês. O sistema segue os padrões como usuário final voluntário, sem obrigações de instituição regulada.</p>
<p><strong>Resolução BCB nº 295/2023:</strong> exige participação obrigatória para instituições com contas de clientes (PF/ME/MEPP). Não se aplica — o C.O.G.I.T.O. não gerencia contas bancárias.</p>
<p><strong>Resolução Conjunta CMN/BCB nº 10/2024:</strong> exige participação obrigatória para instituições de grande porte (Segmento 1/2 ou 5M+ clientes) e iniciação Pix. Não se aplica — o sistema não possui base de clientes regulada.</p>
<p><strong>Resolução Conjunta CMN/BCB nº 15/2025 — Portabilidade de Crédito:</strong> exige processos formais de portabilidade via sistema do BCB. O C.O.G.I.T.O. não intermedia essas operações, apenas planeja suporte visual futuro via API.</p>
<p><strong>Resolução Conjunta CMN/BCB nº 16/2025 — Banking as a Service (BaaS):</strong> exige governança e responsabilidade solidária para provedores de BaaS. Não se aplica — o sistema não oferece nem terceiriza serviços bancários.</p>
<p><strong>Decreto nº 9.637/2018 — Política Nacional de Segurança da Informação:</strong> exige a tríade CIA (confidencialidade, integridade e disponibilidade). O C.O.G.I.T.O. adota essa tríade via AES-256, TLS 1.3 e MFA, com auditorias independentes e RIPD pré-lançamento.</p>
<hr>
<h2>5. Normas ISO Aplicáveis</h2>
<p><strong>ISO/IEC 27001 — Segurança da Informação:</strong> norma internacional de gestão de segurança, essencial dado que o sistema lida com dados financeiros, credenciais e Open Finance. Aplicada via criptografia, autenticação por senha/biometria, controle de acesso, backups periódicos e monitoramento de riscos.</p>
<p><strong>ISO/IEC 27701 — Privacidade de Dados:</strong> complementa a ISO 27001 e está alinhada à LGPD. Se traduz em consentimento prévio, exportação/exclusão de dados pelo usuário, não compartilhamento com terceiros e transparência sobre o uso das informações.</p>
<p><strong>ISO 9001 — Gestão da Qualidade:</strong> foco na qualidade dos processos e melhoria contínua, aplicada por meio de atualizações constantes, correção de erros reportados, padronização dos processos e foco na satisfação do usuário.</p>
<p><strong>ISO/IEC 25010 — Qualidade de Software:</strong> modelo (não certificação) que avalia desempenho, usabilidade, segurança, compatibilidade, confiabilidade, manutenibilidade e portabilidade — critérios ligados diretamente aos requisitos não funcionais já definidos para o C.O.G.I.T.O.</p>
<hr>
<h2>6. Normas ABNT Aplicáveis</h2>
<p><strong>ABNT NBR ISO/IEC 25010:2023 — Qualidade de Software:</strong> a norma que mais se encaixa no projeto. O C.O.G.I.T.O. atende a:</p>
<ul>
<li><strong>Adequação funcional:</strong> organiza receitas, despesas, metas, relatórios e integra contas bancárias.</li>
<li><strong>Desempenho:</strong> abertura em menos de 2s, telas em menos de 1s, sincronização rápida.</li>
<li><strong>Compatibilidade:</strong> Android e iOS.</li>
<li><strong>Usabilidade:</strong> interface simples, intuitiva e acessível.</li>
<li><strong>Confiabilidade:</strong> backups automáticos e alta disponibilidade.</li>
<li><strong>Segurança:</strong> autenticação, criptografia e integração segura com Open Finance.</li>
<li><strong>Manutenibilidade:</strong> facilidade para atualizações e novas funcionalidades.</li>
<li><strong>Portabilidade:</strong> uso em diferentes dispositivos móveis.</li>
</ul>
<p><strong>ABNT NBR ISO 9241-210 — Ergonomia da Interação Humano-Sistema:</strong> trata do desenvolvimento centrado no usuário — presente na interface intuitiva, navegação simplificada, poucos passos para funções principais, linguagem acessível e personalização (tema claro/escuro, tamanho de fonte).</p>
<p><strong>ABNT NBR 17060 — Acessibilidade em Aplicações Móveis:</strong> diretrizes de acessibilidade aplicadas via ajuste de fonte, compatibilidade com recursos de acessibilidade do Android/iOS, alto contraste e interface organizada.</p>
<p><strong>ABNT NBR ISO/IEC 12207 — Processos do Ciclo de Vida de Software:</strong> boas práticas de desenvolvimento seguidas pelo C.O.G.I.T.O.: levantamento de requisitos, análise, desenvolvimento, testes, implantação e manutenção.</p>
<p><strong>ABNT NBR ISO/IEC 27001:</strong> versão brasileira da norma de segurança da informação, aplicada via proteção de dados financeiros, autenticação segura, criptografia, backups e controle de acesso.</p></body></html><!--EndFragment-->
</body>
</html>