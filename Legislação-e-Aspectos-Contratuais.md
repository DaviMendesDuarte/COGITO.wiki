# Legislação, Normas ISO e ABNT — C.O.G.I.T.O.

## 1. LGPD — Lei Geral de Proteção de Dados (Lei nº 13.709/2018)

| Nº / Artigo | O que estabelece | Como se aplica no C.O.G.I.T.O. |
|---|---|---|
| **Art. 6º** — Princípios Gerais | Boa-fé, finalidade, adequação, necessidade, livre acesso, qualidade, transparência, segurança, prevenção, não discriminação e responsabilização. Proíbe tratamentos incompatíveis, excessivos ou discriminatórios. | Aplicado em autenticação, sincronização Open Finance e categorização por IA; política de privacidade clara, coleta mínima de dados, criptografia AES-256/TLS 1.3 e logs de auditoria. |
| **Art. 7º, I; Art. 8º; Art. 11, I** — Consentimento Explícito | Manifestação livre, informada e inequívoca para finalidade específica. Proíbe consentimentos genéricos, viciados ou irrevogáveis; dados sensíveis exigem consentimento destacado. | Consentimento granular no cadastro, autenticação, vinculação bancária e notificações; checkboxes separados, revogação nas configurações e registro auditável. |
| **Art. 5º, II; Art. 11, II, g** — Dados Sensíveis e Biometria | Biometria e dados bancários só podem ser tratados para prevenção de fraude e segurança. | Armazena apenas hashes biométricos (nunca dados brutos), com AES-256, MFA, detecção de fraudes e exclusão via PIN alternativo. |
| **Art. 7º, V e IX; Art. 16** — Vinculação Bancária/Open Finance | Base em execução contratual e interesse legítimo; proíbe armazenar credenciais; exige eliminação de dados pós-término. | Tokens OAuth efêmeros, consentimento revogável e exclusão automática de transações após revogação. |
| **Art. 20; Art. 6º, VII-IX** — Processamento por IA | Exige revisão humana de decisões automatizadas que afetem interesses, com transparência. | Cogito AI possui botão "explicar decisão", logs anonimizados e override manual. |
| **Art. 9º; Art. 18** — Direitos dos Titulares | Confirmação, acesso, correção, eliminação, portabilidade e revogação sem custo ou negativa injustificada. | Exportação em CSV/JSON (até 15 dias), exclusão completa (inclusive backups), seção "Meus Dados" e contato com o DPO. |
| **Art. 46-49; Art. 6º, VII** — Segurança | Medidas técnicas contra acessos indevidos, RIPD e notificação à ANPD em 72h para incidentes. | TLS 1.3, AES-256, MFA, RIPD pré-lançamento e testes de penetração anuais. |
| **Art. 7º, §5º; Art. 26** — Vedação ao Compartilhamento | Exige consentimento específico para compartilhamento de dados. | Opt-in granular para notificações e cláusula contratual que veda venda de dados. |
| **Art. 42; Art. 52** — Riscos Jurídicos | Multas de até 2% do faturamento, danos morais e responsabilização solidária. | Funcionalidades de segurança e transparência mitigam esses riscos. |

---

## 2. Leis Municipais (Mogi Guaçu)

| Nº da Lei | O que estabelece | Como se aplica no C.O.G.I.T.O. |
|---|---|---|
| **Lei nº 2.993/1992** — Código Tributário Municipal (Art. 7º, 42, 145, 167) | Cadastro fiscal, declaração e pagamento de tributos (IPTU, ISSQN, ITBI), emissão de documentos fiscais. | Não se aplica — ferramenta de controle financeiro pessoal, sem cobrança, intermediação ou integração com a prefeitura. |
| **Lei nº 1.037/1973** — Código de Posturas do Município (Art. 24, 48, 65) | Licença municipal, taxas de funcionamento, normas para atividades no município. | Não se aplica — serviço 100% digital, sem local físico ou anúncios públicos. |
| **Lei nº 5.217/2019** — Acesso à Informação Municipal (Art. 6º, 8º) | Disponibilizar/responder pedidos de informações públicas. | Aplicável apenas se usar dados públicos da prefeitura — origem sempre indicada com transparência. |
| **Lei nº 5.544/2021** — Diário Oficial do Município (Art. 1º, 2º) | Publicação de atos, contratos e legislação municipal. | Pode ser usado como fonte para incorporar mudanças legais que afetem as finanças dos usuários. |

---

## 3. Leis Estaduais (São Paulo)

| Nº da Lei | O que estabelece | Como se aplica no C.O.G.I.T.O. |
|---|---|---|
| **Decreto nº 65.347/2020** — LGPD estadual (Art. 1º, 3º, 5º) | Comitê Gestor, DPO estadual, RIPD, mapeamento de dados. | DPO interno e RIPD específico para Open Finance/IA, sem submissão integral ao Comitê Gestor (não é agente público). |
| **LC nº 1.029/1999** — Defesa do Usuário de Serviços Públicos (Art. 3º, 7º) | Informação prévia, mecanismos de reclamação, indenização por falhas. | Não se aplica integralmente (serviço privado), mas inclui botão "Reclamar" integrado ao Procon-SP. |
| **Lei nº 17.832/2023** — Defesa do Consumidor em SP (Art. 2º, 15) | Proteção contra cláusulas abusivas, revogação fácil, auditorias de fintechs. | Não vende serviços financeiros regulados, mas oferece revogação em um clique e testes de usabilidade. |
| **Decreto nº 67.799/2023** — Governo Digital SP (Art. 4º, 12) | Padrões de interoperabilidade (OAuth 2.0/JWT), transparência em IA. | Padroniza APIs voluntariamente para compatibilidade futura (ex: IPVA), sem obrigatoriedade. |
| **Decreto nº 55.559/2010** — Governo Aberto SP (Art. 2º) | Publicação de dados abertos (CSV/JSON). | Gera relatórios anonimizados voluntariamente, sem obrigação de publicação pública. |

---

## 4. Leis Federais (Brasil)

| Nº da Lei | O que estabelece | Como se aplica no C.O.G.I.T.O. |
|---|---|---|
| **LC nº 105/2001** — Sigilo Bancário (Art. 1º, §2º, §3º) | Sigilo absoluto de operações bancárias, quebrado só com consentimento ou ordem judicial. | Não é instituição financeira; usa APIs Open Finance com tokens OAuth efêmeros, sem armazenar credenciais. |
| **Lei nº 8.078/1990** — Código de Defesa do Consumidor (Art. 1º, 6º, 14) | Informação clara, reparação de defeitos e proibição de práticas abusivas. | Dashboard transparente, termos claros, suporte 24/7 e revogação gratuita de consentimento. |
| **Lei nº 12.965/2014** — Marco Civil da Internet (Art. 3º, 7º, 10) | Privacidade, sigilo de comunicações e manutenção de logs por 6 meses. | Logs criptografados com anonimização de IP, MFA obrigatória e comunicações via TLS 1.3. |
| **Res. Conjunta CMN/BCB nº 1/2020** — Open Finance (Art. 1º, 44) | Consentimento específico por tipo de compartilhamento. | Atua como cliente final, com consentimento granular via checkboxes separados. |
| **Res. BCB nº 400/2024** — Governança Open Finance | Governança definitiva com comitês e regras claras. | Segue os padrões como usuário final voluntário, sem obrigações de instituição regulada. |
| **Res. BCB nº 295/2023** | Participação obrigatória para instituições com contas de clientes (PF/ME/MEPP). | Não se aplica — não gerencia contas bancárias. |
| **Res. Conjunta CMN/BCB nº 10/2024** (Art. 1º, 6º-I-a, 5º-II) | Participação obrigatória para instituições de grande porte (Segmento 1/2 ou 5M+ clientes) e iniciação Pix. | Não se aplica — sem base de clientes regulada. |
| **Res. Conjunta CMN/BCB nº 15/2025** — Portabilidade de Crédito (Art. 1º, 3º, 4º) | Processos formais de portabilidade via sistema do BCB. | Não intermedia essas operações; planeja suporte visual futuro via API. |
| **Res. Conjunta CMN/BCB nº 16/2025** — BaaS (Art. 2º, 5º, 7º) | Governança e responsabilidade solidária para provedores de BaaS. | Não se aplica — não oferece nem terceiriza serviços bancários. |
| **Decreto nº 9.637/2018** — Política Nacional de Segurança da Informação (Art. 2º, 3º) | Tríade CIA (confidencialidade, integridade e disponibilidade). | Adota via AES-256, TLS 1.3, MFA, auditorias independentes e RIPD pré-lançamento. |

---

## 5. Normas ISO

| Norma | O que estabelece | Como se aplica no C.O.G.I.T.O. |
|---|---|---|
| **ISO/IEC 27001** — Segurança da Informação | Gestão internacional de segurança da informação. | Criptografia, autenticação por senha/biometria, controle de acesso, backups periódicos e monitoramento de riscos. |
| **ISO/IEC 27701** — Privacidade de Dados | Complementa a ISO 27001, alinhada à LGPD. | Consentimento prévio, exportação/exclusão de dados pelo usuário, não compartilhamento com terceiros e transparência de uso. |
| **ISO 9001** — Gestão da Qualidade | Qualidade dos processos e melhoria contínua. | Atualizações constantes, correção de erros reportados, padronização de processos e foco na satisfação do usuário. |
| **ISO/IEC 25010** — Qualidade de Software | Modelo que avalia desempenho, usabilidade, segurança, compatibilidade, confiabilidade, manutenibilidade e portabilidade. | Critérios ligados diretamente aos requisitos não funcionais já definidos para o sistema. |

---

## 6. Normas ABNT

| Norma | O que estabelece | Como se aplica no C.O.G.I.T.O. |
|---|---|---|
| **ABNT NBR ISO/IEC 25010:2023** — Qualidade de Software | Características que um software deve ter para ser considerado de qualidade. | Adequação funcional (receitas/despesas/metas/relatórios), desempenho (app abre em <2s), compatibilidade (Android/iOS), usabilidade, confiabilidade (backups), segurança, manutenibilidade e portabilidade. |
| **ABNT NBR ISO 9241-210** — Ergonomia da Interação Humano-Sistema | Desenvolvimento centrado no usuário. | Interface intuitiva, navegação simplificada, poucos passos para funções principais, linguagem acessível e personalização (tema/fonte). |
| **ABNT NBR 17060** — Acessibilidade em Aplicações Móveis | Diretrizes de acessibilidade para apps. | Ajuste de fonte, compatibilidade com recursos de acessibilidade do Android/iOS, alto contraste e interface organizada. |
| **ABNT NBR ISO/IEC 12207** — Processos do Ciclo de Vida de Software | Boas práticas de desenvolvimento. | Levantamento de requisitos, análise, desenvolvimento, testes, implantação e manutenção. |
| **ABNT NBR ISO/IEC 27001** | Versão brasileira da norma de segurança da informação. | Proteção de dados financeiros, autenticação segura, criptografia, backups e controle de acesso. |




fnikldçv sdzop
