<!-- 00_relatorio_sessao_2026-12-01.md | Vitalia Kit v0.0.1 | 01-12-2026 20:20(GMT-04:00) -->
**00_relatorio_sessao_2026-12-01.md | Vitalia Kit v0.0.1 | 01-12-2026 20:20(GMT-04:00)**

# Relatório do Turno Arquitetural — 01-12-2026

## 1. Objetivo desta sessão

Este turno teve como objetivo avaliar a adequação arquitetural entre:

- a documentação existente;
- o código ativo;
- o histórico legado;
- o modelo de dados atual;
- os requisitos de LGPD e privacidade;
- a reconstrução Greenfield pretendida;
- a introdução futura de novos canais de comunicação;
- o redesign do Knowledge Hub;
- a relação entre titular, contato e usuário autenticado;
- a continuidade segura do sistema atual.

A conclusão do turno não autoriza implementação. Nenhum código foi alterado nesta sessão. O relatório registra decisões e critérios para uma futura especificação formal.

## 2. Fontes analisadas

### 2.1 Repositório local

Foram analisados:

- `docs/` integralmente, incluindo Arc42, manuais, glosário, ADRs, runbooks, laboratórios e post-mortems;
- `README.md` atual;
- `docker-compose.yml`;
- `requirements.txt`;
- `frontend/package.json`;
- código Django de `core/`, `omnichannel/`, `config/`, `telemetry/` e `tests/`;
- specs aprovadas e em execução em `specs/`;
- `alinhamento.md`;
- `AI-Control 08-11-2025-21-25.md`;
- `AI-Control completo.md`;
- anexos históricos de arquitetura, prompts e implementações legadas.

### 2.2 Evidência externa

A pesquisa direta utilizou fontes oficiais e repositórios públicos:

- [LGPD — Lei 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm);
- [Comissão Europeia — direitos dos titulares](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en);
- [OWASP LLM08:2025 — Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/);
- [OWASP API Security Project](https://owasp.org/www-project-api-security/);
- [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final);
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework);
- [Django Authentication](https://docs.djangoproject.com/en/6.1/topics/auth/customizing/);
- [Django Models](https://docs.djangoproject.com/en/6.1/topics/db/models/);
- [pgvector — repositório oficial](https://github.com/pgvector/pgvector);
- [pgvector — README oficial](https://github.com/pgvector/pgvector/blob/master/README.md);
- [pgvector — distribuição PGXN](https://pgxn.org/dist/vector/);
- [django-guardian — repositório oficial](https://github.com/django-guardian/django-guardian);
- [EU AI Act — Article 12](https://artificialintelligenceact.eu/article/12/);
- [EU AI Act — Article 14](https://artificialintelligenceact.eu/article/14/).

A tentativa de delegação pela ferramenta de subagente encontrou indisponibilidade externa por autenticação HTTP 401. Essa limitação foi registrada, sem inferir resultados ou HTTP status não confirmados.

## 3. Estado atual da plataforma

### 3.1 Conquistas validadas

A implementação atual possui:

- Django 6.1, PostgreSQL com pgvector e Redis;
- Next.js 16 e React 19;
- Django REST Framework com JWT;
- hierarquia Organization, Department, Project e Squad;
- memberships com regras de contenção;
- separação de Role e JobTitle;
- app Omnichannel separado do Core;
- Soft Foreign Keys via UUIDs no módulo Omnichannel;
- Evolution API integrada;
- WebSockets em tempo real;
- transbordo de conversa entre IA e humano;
- Copiloto com draft, aprovação e descarte;
- envio outbound síncrono com falha atômica;
- mascaramento de logs e descarte silencioso de eventos;
- trigger PostgreSQL de imutabilidade no AuditLog;
- blind indexing para alguns PII;
- laboratório e documentação por trilhas públicas;
- 130 testes executáveis aprovados em uma suite completa.

### 3.2 Lacunas confirmadas

- o RAG não está integrado produtivamente ao fluxo Omnichannel;
- o orquestrador ativo referencia `WhatsAppSession` e `ConversationTurn`, que não existem no modelo atual;
- `AIIngestionDelegator` não gera nem despacha uma resposta;
- `knowledge_hub` ainda não existe como app separada;
- documentos e chunks permanecem no Core;
- a política RAG não possui recuperação efetiva nem autorização por recurso;
- a integração de Telegram e Discord ainda não existe;
- a tela atual de documentos não existe no frontend ativo;
- a legislação LGPD não está totalmente implementada como fluxo operacional;
- retenção, exportação, revogação e anonimização ainda não estão completas;
- parte da documentação descreve estado esperado, mas não apenas estado comprovado.

## 4. Rastreabilidade da adequação

A documentação esperada descreve uma transformação do projeto anterior em uma plataforma agnóstica de Data Vault.

Os documentos legados acrescentam os seguintes critérios:

- bifurcação por `context_locked`;
- triagem completa quando o contexto não está validado;
- caminho RAG rápido quando o contexto está validado;
- desbloqueio por palavras de escape;
- desbloqueio após falha consecutiva de RAG;
- handoff explícito para humano;
- dados sensíveis criptografados;
- auditoria imutável;
- consentimento por finalidade;
- direito de acesso e portabilidade;
- direito ao esquecimento;
- política de retenção configurável;
- isolamento por Organization;
- worker e Redis dedicados.

Esses requisitos devem ser mantidos como sucessos pretendidos até serem validados ou substituídos por uma especificação formal.

## 5. Modelo de identidade

### 5.1 Distinção entre os conceitos

Os conceitos a seguir não são sinônimos:

| Conceito | Responsabilidade |
|---|---|
| `User` | Usuário autenticado que pode operar a plataforma |
| `Contact` | Entidade externa identificada por um canal |
| Titular/Dono do dado | Pessoa natural vinculada aos dados tratados |
| Membership | Relação do usuário interno com uma Organization, Project ou Squad |
| Conta do titular | Identificador usado pelo titular para autenticar-se |
| Identidade canal | Identificador externo recebido por WhatsApp, Telegram ou Discord |

### 5.2 Situação atual

O modelo atual define:

- `omnichannel.Contact` como entidade externa;
- `ContactPhoneNumber` como canal WhatsApp;
- `ContactOrganizationMembership` como vínculo entre contato e Organization;
- `Conversation.contact` como contato da conversa;
- `core.User` como usuário interno da plataforma;
- `core.UserProfile` como perfil interno;
- `core.ConsentLog.user` como vínculo atual de consentimento;
- `core.DataAccessGrant.owner = User` como dono atual da concessão.

Isso não representa plenamente o titular externo.

### 5.3 Modelo recomendado

A implementação futura deve separar identidade da capacidade operacional:

```mermaid
flowchart TD
    CHANNEL["Identidade externa do canal"] --> CLAIM["Identidade/Reivindicação"]
    CLAIM --> SUBJECT["Titular dos dados"]
    SUBJECT --> ACCOUNT["Conta opcional do titular"]
    ACCOUNT --> USER["User autenticado"]
    SUBJECT --> CONSENT["Registro de consentimento"]
    SUBJECT --> REQUEST["Solicitação de privacidade"]
    SUBJECT --> DOCUMENT["Documento sobre o titular"]
```

Nem todo `Contact` deverá virar `User`.

Um `Contact` deve continuar existindo mesmo sem autenticação.

Um `User` deve existir apenas quando o titular ou operador tiver uma sessão autenticada na plataforma.

A conexão entre os dois deve ser explícita, auditável e opcional.

## 6. Estado da arte para identidade e consentimento

### 6.1 Princípios gerais

Os padrões atuais convergem para os seguintes princípios:

- identidade distinta de autorização;
- finalidade separada da infraestrutura;
- consentimento específico e demonstrável;
- base legal registrada separadamente;
- mínimo necessário de dados;
- identificação do titular antes da operação;
- revogação rastreável;
- portabilidade estruturada;
- eliminação ou retenção justificada;
- auditoria imutável;
- controle por objeto, não somente por modelo;
- proteção contra vazamento entre tenants;
- revisibilidade humana para decisões sensíveis.

### 6.2 Implicações para Django

Django já fornece:

- identidade e sessão;
- permissões globais;
- permissões por objeto em backends customizados;
- grupos;
- custom user;
- perfil relacionado;
- validação de autenticação;
- proteção contra usuários inativos;
- gerenciamento de senha;
- cache de permissões.

Entretanto, a permissão Django não substitui:

- RBAC organizacional;
- consentimento;
- finalidade;
- validade temporal;
- revogação;
- decisão do titular;
- filtragem de vetor;
- RLS PostgreSQL;
- retenção.

### 6.3 Implicações para permissões por objeto

A pesquisa mostrou que bibliotecas como django-guardian implementam a separação entre permissões diretas do usuário, permissões herdadas de grupos e verificações por objeto.

A implementação pode informar o padrão da plataforma, mas não deve criar um segundo sistema de autorização paralelo ao RBAC 4-Tier.

A recomendação é:

- manter Organization, Department, Project e Squad como escopo;
- manter Role e Permission como política principal;
- usar grants específicos apenas em casos legítimos de delegação pelo titular;
- aplicar políticas por objeto no backend;
- usar filtros em cada queryset;
- preferir autorização negativa por padrão.

## 7. Relação com Knowledge Hub

### 7.1 Papel do Knowledge Hub

O Knowledge Hub não deve ser uma cópia do legado. Ele deve ser criado como um domínio novo, responsável por:

- documentos;
- fontes;
- ingestão;
- fragmentação;
- embeddings;
- vetores;
- metadados;
- escopo;
- titularidade;
- finalidade;
- consentimento;
- retenção;
- busca;
- citação;
- auditoria.

### 7.2 Dados recomendados

O modelo novo pode incluir:

- `DataSubject`;
- `IdentityClaim`;
- `DataSubjectAccount`;
- `ProcessingPurpose`;
- `LegalBasis`;
- `ConsentRecord`;
- `DataGrant`;
- `KnowledgeDocument`;
- `KnowledgeSource`;
- `KnowledgeChunk`;
- `IngestionRun`;
- `RetentionPolicy`;
- `PrivacyRequest`;
- `DataExportRequest`;
- `ErasureRequest`;
- `RetrievalAuditRecord`.

### 7.3 Campos necessários para documentos

A modelagem substitutiva deve incluir:

- Organization;
- titular externo;
- uploader interno;
- Department;
- Project;
- Squad;
- finalidade;
- base legal;
- consentimento aplicável;
- visibilidade;
- AI acessível;
- hash;
- nome original;
- tamanho;
- status;
- MIME type;
- storage key;
- data de coleta;
- data de publicação;
- data de validade;
- data de retenção;
- data de arquivamento;
- data de anonimização/eliminacao;
- criador;
- origem;
- verificação.

### 7.4 Semântica de titularidade

O documento não pertence apenas ao Organization ou ao usuário que o enviou.

A propriedade técnica deve representar:

- quem controla o tratamento;
- quem fornece o dado;
- quem recebeu o dado;
- quem pode autorizar;
- por quanto tempo;
- para qual finalidade;
- em qual escopo;
- sob qual base legal.

## 8. Matrizes de decisão

### 8.1 Recuperação RAG

Toda consulta RAG deve satisfazer:

```text
Organization autorizada
AND Membership ativa
AND Role/Permission permitida
AND escopo do documento permitido
AND documento ativo
AND retenção não vencida
AND finalidade compatível
AND consentimento ou base legal válida
AND titularidade ou grant vigente
AND nenhum estado de revogação ativo
```

Se uma condição falha, o documento não entra no contexto enviado ao modelo.

### 8.2 Acesso do titular

Um titular autenticado deve conseguir:

- confirmar os dados tratados;
- identificar finalidades;
- solicitar correção;
- solicitar exportação;
- solicitar restrição;
- revogar consentimento;
- solicitar eliminação ou anonimização;
- ver o histórico de decisão.

O backend deve verificar primeiro a identidade do solicitante e somente então executar a operação.

### 8.3 Decisões automáticas

AI no sistema não deve tomar decisões irreversíveis sobre o titular sem:

- explicabilidade;
- supervisão humana;
- registro da entrada;
- registro da saída;
- referência aos documentos utilizados;
- possibilidade de revisão;
- interrupção segura;
- prazo e log da decisão.

## 9. pgvector no desenho atual

A pesquisa oficial confirma que filtros são aplicados após a varredura aproximada em HNSW em muitos cenários.

Por isso:

- a autorização não pode ser um post-filter apenas;
- escopos devem ser denormalizados ou particionados;
- `WHERE` deve ser aplicado pela política antes da construção do contexto;
- tabelas devem ser particionadas por tenant quando houver volume;
- filtros por muitos valores podem exigir índices ou particionamento;
- recall deve ser monitorado;
- varredura iterativa pode compensar filtros seletivos;
- quantização binária pode reduzir custo, mas não elimina autorização;
- métricas aproximadas devem ser testadas contra busca exata.

O código atual com HNSW de 768 dimensões pode continuar como implementação inicial, mas deve incorporar:

- tenant;
- finalidade;
- titular;
- escopo;
- consentimento;
- estado de retenção;
- revogação;
- política de recall.

## 10. LGPD e legislação estrangeira

### 10.1 LGPD

A LGPD exige:

- finalidade legítima;
- necessidade;
- transparência;
- segurança;
- portabilidade;
- anonimização;
- eliminação;
- bloqueio;
- registro das operações;
- resposta ao titular;
- registros para fundamento legítimo;
- retenção apenas justificada;
- proteção para dados sensíveis;
- comunicação de incidentes relevantes.

### 10.2 GDPR

A GDPR adiciona exigências práticas:

- verificação da identidade;
- resposta em um mês;
- exceções documentadas;
- portabilidade em formato estruturado;
- justificativa da decisão;
- direito de oposição;
- revisão humana.

### 10.3 EU AI Act

Quando aplicável a sistemas de alto risco:

- registro automático de eventos;
- supervisão humana;
- identificação de situações de risco;
- capacidade de interromper;
- revisão por natural persons;
- documentação da operação;
- rastreabilidade da decisão.

Os módulos atuais não devem alegar conformidade completa sem uma matriz jurídica por caso de uso.

## 11. Relação com omnichannel.Contact

`omnichannel.Contact` pode continuar sendo:

- identidade externa operacional;
- ponto de resolução de canal;
- referência para telefone/JID;
- referência para conversas;
- nome de exibição;
- histórico de status;
- vínculo por Organization;
- origem de dados fornecidos pelo titular.

Mas ele não deve ser usado isoladamente como autorização de documento.

A recomendação é introduzir uma relação:

```text
omnichannel.Contact
  -> DataSubject
  -> optional DataSubjectAccount
  -> User authenticated
```

Essa ligação permite:

- cada telefone continuar resolvendo um titular;
- o mesmo titular existir em organizações distintas;
- o titular autenticar-se quando necessário;
- o sistema determinar quais dados ele pode controlar;
- o canal fornecer dados sem conceder privilégio administrativo;
- o titular delegar representação a outro usuário quando aprovado.

## 12. Segurança do portal do titular

O contato externo não deve receber privilégios administrativos de Django.

Recomenda-se:

- identidade por Magic Link, OTP, OAuth ou passkey;
- mínimo privilégio;
- sessões separadas;
- MFA para operações sensíveis;
- endpoints protegidos por objeto;
- validação contra user-subject association;
- rate limiting;
- log de solicitação;
- log de verificação;
- log de decisão;
- exportação assinada ou com link temporário;
- consentimento com prova textual;
- confirmação de exclusão em duas etapas.

## 13. Refatoração substitutiva recomendada

### 13.1 Não preservar

Não manter:

- `DocumentPermission`;
- `DocumentPermissionInline`;
- `DataAccessGrant` com `User` como owner exclusivo;
- `ConsentLog.user`;
- `ConsentLog` com enum atual sem finalidade;
- `DocumentVisibility` como substituto para RBAC;
- endpoints antigos de upload;
- serializers antigos;
- modelos monolíticos no Core;
- fallbacks de retrocompatibilidade;
- migration de dados legado como fonte permanente;
- aliases de nomes antigos.

### 13.2 Criar novo

Criar substitutivamente:

- app `identity` ou `subjects`;
- app `knowledge_hub`;
- app `privacy`;
- modelos de consentimento por finalidade;
- modelo de privacidade por solicitação;
- vínculo explícito com `Contact`;
- API do titular;
- políticas por recurso;
- RAG com retrieval autorizado;
- auditoria de recuperação.

## 14. Cutover seguro

Apesar da reconstrução Greenfield, o corte deve ser controlado.

O sistema atual pode continuar operando enquanto:

- o novo sistema permanece em homologação;
- datasets essenciais são preparados;
- os contratos são validados;
- o novo frontend é testado;
- WhatsApp é validado;
- upload e RAG são validados;
- o titular pode controlar seus dados em ambiente novo;
- o fluxo de incidentes é testado.

No momento do cutover:

- congelar novas escritas no sistema antigo;
- validar integridade dos dados migrados;
- ativar endpoints novos;
- trocar DNS ou roteamento;
- monitorar erros;
- manter rollback operacional de configuração;
- desativar o sistema antigo após janela controlada;
- remover rotas e modelos obsoletos;
- não manter adaptadores de compatibilidade.

## 15. Opções arquiteturais

### Opção A — Customização Django local

Usar o RBAC atual como política principal, com políticas por objeto no Knowledge Hub.

Vantagens:

- menor dependência externa;
- integração direta com Django;
- menor custo operacional;
- controle explícito.

Desvantagens:

- requer mais código próprio;
- necessita disciplina em todas as queries;
- pode crescer em complexidade.

### Opção B — django-guardian como biblioteca

Usar biblioteca oficial para permissions por objeto.

Vantagens:

- implementação madura;
- permissões por usuário e grupo;
- prefetch de objetos;
- mixins para Views;
- integração com admin.

Desvantagens:

- não resolve consentimento ou finalidade;
- pode duplicar o RBAC atual;
- grupos Django globais podem contradizer o modelo 4-Tier;
- exige cuidado com cache e objetos.

### Opção C — Política própria de Grant por escopo

Criar um modelo novo de grant ou access policy.

Vantagens:

- independente de Django Groups;
- expressa validade, finalidade e revogação;
- integra RBAC e titular;
- funciona para RAG e Omnichannel.

Desvantagens:

- maior implementação inicial;
- exige policy engine;
- necessita testes extensivos.

Recomendação: Opção C, usando peças maduras do Django como base, sem duplicar o RBAC em bibliotecas externas.

## 16. Critérios para a próxima spec

A próxima especificação deve responder:

- a identidade do titular é vinculada ao `User`?
- o `Contact` representa canal ou pessoa?
- quando um canal se transforma em titular confirmado?
- quais finalidades existem?
- qual é a base legal de cada finalidade?
- qual escopo pode acessar o documento?
- qual documento pertence ao titular?
- quando consentimento é necessário?
- como revogação bloqueia RAG?
- como retenção desativa documentos?
- como exportação gera o pacote?
- como exclusão elimina vetores e originais;
- como logs imutáveis coexistem com o esquecimento?
- como identidade é verificada;
- como representantes são autorizados;
- como RLS reforça o isolamento;
- como Telegram e Discord usarão o mesmo modelo;
- quais dados são minimizados em provedor externo.

## 17. Critérios de sucesso do ciclo completo

O ciclo só deve ser considerado concluído quando:

- o titular consegue autenticar-se com mínimo privilégio;
- o contato é identificado sem tornar-se administrador;
- documentos têm proprietário externo e escopo interno;
- consentimento pode ser revogado;
- grants expiram;
- nenhuma consulta RAG atravessa tenant;
- nenhuma finalidade revogada entra no contexto;
- documentos vencidos deixam de ser recuperáveis;
- solicitação de portabilidade gera exportação estruturada;
- solicitação de eliminação remove ou anonimiza o necessário;
- vetores são removidos ou tornados irreversíveis;
- o AuditLog não é editado;
- o upload passa pelo RBAC atual;
- WhatsApp usa o mesmo pipeline;
- Telegram e Discord podem ser adicionados sem refazer o núcleo;
- o sistema antigo pode ser desativado sem perda de dados essenciais;
- a documentação reflete exatamente o estado implementado.

## 18. Próxima ação recomendada

A próxima ação é criar uma especificação formal para decidir a identidade do titular e o Knowledge Hub.

A spec deve cobrir:

- `DataSubject`;
- `DataSubjectAccount`;
- vínculo entre `Contact`, titular e `User`;
- consentimento por finalidade;
- grants por recurso e escopo;
- documentos e chunks;
- retenção;
- exportação;
- eliminação;
- auditoria;
- RAG autorizado;
- migração de dados;
- cutover;
- testes comportamentais;
- critérios HITL.

Nenhuma alteração de código foi realizada neste turno.
