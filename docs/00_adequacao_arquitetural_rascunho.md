<!-- 00_adequacao_arquitetural_rascunho.md | Vitalia Kit v0.0.1 | 01-12-2026 16:11(GMT-04:00) -->
**00_adequacao_arquitetural_rascunho.md | Vitalia Kit v0.0.1 | 01-12-2026 16:11(GMT-04:00)**

# Rascunho de Adequação Arquitetural: Estado Atual e Destino Pretendido

> Documento de orientação para discussão arquitetural. Não representa aprovação de implementação nem substitui as specs formais do pipeline SDD.

## 1. Fonte de verdade deste rascunho

A análise considera, em ordem de prevalência:

1. o código ativo deste repositório;
2. os documentos do diretório `docs/`;
3. os artefatos aprovados em `specs/`;
4. `alinhamento.md`;
5. `AI-Control 08-11-2025-21-25.md` como origem histórica da estratégia de IA;
6. `AI-Control completo.md` como snapshot histórico da implementação anterior;

Os arquivos históricos e de alinhamento não devem ser tratados como cópia automática da realidade atual. O código ativo prevalece para declarar o que está implementado.

## 2. Visão geral do caminho de adequação

O projeto passou por uma reconstrução do tipo Greenfield, com a plataforma atual como base estrutural e a lógica legada como fonte de inteligência de negócio.

O fluxo pretendido foi:

```mermaid
flowchart LR
    LEGACY["Legado: governança e inteligência conversacional"] --> CORE["Core atual: RBAC, LGPD, AuditLog"]
    CURRENT["Base atual: Django 6.1, Next.js 16, Evolution API"] --> CORE
    CORE --> OMNI["Omnichannel: contatos, conversas, mensagens"]
    CORE --> RAG["Knowledge Hub planejado: documentos e vetores"]
    OMNI --> EVOLUTION["Evolution API"]
    OMNI --> CHAT["Triagem, RAG e atendimento humano"]
    CHAT --> HITL["Soberania humana e aprovação de drafts"]
```

Os resultados já alcançados são substanciais: domínio Omnichannel extraído, RBAC matricial 4-Tier presente, frontend full-stack implementado, hardening do gateway realizado e ledger imutável protegido por trigger PostgreSQL.

As lacunas estão principalmente na conclusão do pipeline de IA legado, na extração do conhecimento vetorial e na redução de inconsistências documentais.

## 2.1 Refinamento das decisões consolidadas

A documentação e os documentos legados continuam válidos como fontes de requisitos e critérios de sucesso. Não serão removidos ou substituídos nesta fase.

A reconstrução é considerada completa: a finalidade não é apenas restaurar o comportamento legado, mas fundir a inteligência conversacional anterior ao modelo atual de RBAC, segurança, Omnichannel e dados.

Decisões consolidadas:

- `Knowledge Hub` será um app Django separado.
- `core/orchestrator` será refatorado, não descartado automaticamente.
- os componentes legados de ingestão de documentos serão estudados e reaproveitados pelo que resolverem no contrato RBAC atual.
- retenção, crypto-shredding, anonimização, exportação e consentimento serão analisados antes de serem absorvidos como requisito confirmado.
- o frontend de ingestão de documentos integra o primeiro ciclo funcional.
- WhatsApp integra o primeiro ciclo funcional.
- Telegram, Discord e novos canais devem ser integrados pelo mesmo núcleo Omnichannel, sem acoplamento direto ao RBAC ou ao provedor específico.

## 2.2 Modelo de canal multi-provedor

A estratégia adequada é separar quatro conceitos que hoje aparecem misturados em partes da arquitetura:

```mermaid
flowchart LR
    ORGANIZATION["Organization e RBAC"] --> CHANNEL["ChannelAccount / ChannelInstance"]
    CHANNEL --> ADAPTER["Adapter WhatsApp, Telegram ou Discord"]
    ADAPTER --> NORM["Mensagem Normalizada"]
    NORM --> CONVERSATION["Conversation Omnichannel"]
    CONVERSATION --> ROUTING["Routing por Organization, Project ou Squad"]
    ROUTING --> ORCHESTRATOR["Orquestrador de IA"]
```

A instância específica do provedor pertence ao canal. A conversa pertence ao tenant e opcionalmente ao projeto/squad. O orquestrador não conhece Evolution, Telegram ou Discord diretamente.

A recomendação é adotar:

- `ChannelAccount` ou `ChannelConnection` para vincular uma conexão a uma Organization;
- `channel_type` como enum externo padronizado;
- identificador externo opaco e não criptografado apenas para correlacionar eventos;
- adapter de entrada para normalizar payload em `InboundMessageDTO`;
- adapter de saída para converter uma `OutboundMessage` no formato do provedor;
- roteamento por escopo antes da consulta RAG ou geração do modelo;
- autorização por RBAC na API e no contexto da conversa, nunca apenas por identificação do canal.

Exemplo de responsabilidades:

| Camada | Responsabilidade | Não deve conter |
|---|---|---|
| API webhook | autenticar, validar tamanho, despachar | lógica de triagem ou RBAC completo |
| Channel Adapter | traduzir payload externo | regras de documento ou membership |
| Omnichannel | persistir conversas e mensagens | provider SDK específico |
| Routing | resolver tenant, projeto/squad e operador | chamadas HTTP externas |
| Orchestrator | triagem, RAG, segurança e handoff | detalhes dos gateways |
| Knowledge Hub | ingestão e recuperação vetorial | contato ou canal |

## 3. Estado atual do repositório

### 3.1 Core

O bounded context `core` concentra atualmente:

- organização, departamento, projeto e squad;
- `Role`, `Permission`, `JobTitle` e memberships;
- perfis e dados PII criptografados;
- consentimentos e concessões de acesso;
- `AuditLog`;
- modelos de documentos e chunks;
- infraestrutura de integração e orquestração;
- autenticação JWT e API de workspaces.

Há uma evidência concreta da migração principal:

- a organização interna é protegida por uma constraint única;
- a trigger PostgreSQL impede `UPDATE` e `DELETE` no `AuditLog`;
- os modelos Omnichannel foram separados do Core;
- o modelo matriz substituiu a dependência legacy de `auth.Group`.

Status: avançado e funcional para os workflows já cobertos pelos testes.

### 3.2 Omnichannel

O app `omnichannel` já implementa:

- contatos e telefones com PII criptografada;
- conversas, mensagens e status de entrega;
- transbordo entre IA e humano;
- drafts de Copiloto;
- comunicação real-time por Django Channels;
- isolamento básico por `organization_id` via Soft FK;
- integração com instâncias da Evolution API;
- despacho outbound síncrono com falha atômica;
- mascaramento de segredos e descarte silencioso de eventos.

O estado atual confirma várias fases planejadas nas specs 005, 006 e 007.

Status: principal caminho funcional já implementado, sujeito a expansão de governança por projeto e squad.

### 3.3 Pipeline de IA

A base legada descreve um pipeline completo:

1. receber a mensagem;
2. persistir o contexto;
3. decidir se a conversa está em triagem ou caminho rápido;
4. executar classificação ou RAG;
5. aplicar palavras de escape e limites de falha;
6. enviar a resposta ou escalonar;
7. registrar sentimento e auditoria.

No estado ativo existe suporte de Copiloto, mas o fluxo legado não está totalmente conectado:

- `context_locked`, `locked_at`, `current_intent` e `consecutive_rag_failures` existem no modelo;
- `process_incoming_message` e `process_rag_query_message` não fazem parte do fluxo ativo principal atual;
- `AIIngestionDelegator` verifica o handoff, mas não gera nem despacha uma resposta autônoma;
- o orquestrador em `core/orchestrator/` referencia modelos que não existem no modelo ativo;
- o RAG possui estrutura vetorial, porém não há busca produtiva integrada ao chat.

Status: infraestrutura parcial; inteligência conversacional completa ainda não alcançada.

### 3.4 Frontend

O frontend atual oferece:

- login JWT com renovação resiliente;
- dashboard hierárquico;
- gestão de organizações, departamentos, projetos e squads;
- alocação de memberships;
- interface Omnichannel em três colunas;
- filtros de conversas;
- transbordo IA-humano;
- Copiloto com inserir, aprovar e descartar;
- pareamento QR da Evolution API;
- WebSockets e atualização otimista.

Status: interface moderna já integrada aos recursos implementados, mas precisa refletir de modo explícito limitações e estados ainda parciais.

### 3.5 RAG e Knowledge Hub

A infraestrutura vetorial está no `core`:

- `Document`;
- `DocumentChunk`;
- vetor de 768 dimensões;
- índice HNSW de cosseno;
- escopos denormalizados;
- laboratórios de demonstração.

Não existe o bounded context `knowledge_hub`; ele faz parte do primeiro ciclo de reconstrução, não de uma decisão futura opcional. Os modelos atuais de documentos e chunks deverão migrar para essa app separada.

Status: infraestrutura vetorial presente no Core; app separada ainda não criada e execução RAG ainda não integrada.

### 3.6 Evidência atual

A suíte disponível passou com **130 testes**. A evidência executável é forte para:

- RBAC básico;
- isolamento por organização;
- webhook;
- hardening de mensagens;
- transbordo;
- Copiloto;
- envio outbound;
- documentação sensível a PII.

Os testes não comprovam, isoladamente, todos os objetivos arquiteturais futuros, especialmente RAG completo, RLS PostgreSQL e integração legado atualizada.

## 4. Estado final pretendido

O destino arquitetural deve ser descrito como uma plataforma com quatro garantias simultâneas:

1. governança matricial por Organization, Department, Project e Squad;
2. mensageria Omnichannel funcional e segura;
3. IA com triagem, RAG e handoff humano explícito;
4. conhecimento vetorial isolado e auditável por tenant e escopo.

### Fluxo final desejado

```mermaid
flowchart TD
    MESSAGE["Mensagem de WhatsApp"] --> WEBHOOK["Webhook Evolution API"]
    WEBHOOK --> RATE["Validação, segurança e resposta rápida"]
    RATE --> QUEUE["Fila Omnichannel dedicada"]
    QUEUE --> CONTEXT["Resolução de Organização e Conversa"]
    CONTEXT --> STATUS{"Atendimento humano?"}
    STATUS -->|"Sim"| COPILOT["Gerar somente draft e aguardar aprovação"]
    STATUS -->|"Não"| TRIAGE{"Contexto já validado?"}
    TRIAGE -->|"Não"| CLASSIFY["Triagem e desambiguação"]
    TRIAGE -->|"Sim"| RAG["Busca RAG com escopo rígido"]
    RAG --> ANSWER["Resposta com citações ou handoff"]
    CLASSIFY --> LOCK["Atualizar contexto e intent"]
    LOCK --> RAG
    COPILOT --> HUMAN["Operador aprova, edita ou descarta"]
    HUMAN --> OUTBOUND["Despacho confirmado pela Evolution API"]
    ANSWER --> AUDIT["Telemetria e AuditLog"]
    OUTBOUND --> AUDIT
```

### Garantias do estado final

- nenhuma resposta autônoma será despachada enquanto a conversa estiver em `ACTIVE_HUMAN`;
- toda busca RAG terá isolamento por organização e escopo aplicável;
- a intenção, o bloqueio de contexto e as falhas RAG serão persistidos e testados;
- resultados do RAG terão fonte documental rastreável;
- mensagens serão persistidas somente após confirmação inequívoca da Evolution API;
- dados PII continuarão criptografados e mascarados;
- operações críticas produzirão trilha de auditoria imutável;
- workers de mensageria e IA poderão ser isolados sem quebrar o gateway.

## 5. Lacunas prioritárias para a adequação

| Prioridade | Lacuna | Impacto | Estado atual |
|---|---|---|---|
| P0 | Reunificar o fluxo legado de triagem com o Omnichannel atual | IA perde bifurcação e contexto | Parcial |
| P0 | Criar pipeline RAG operacional | Recurso documentado não responde no chat | Infraestrutura presente |
| P0 | Corrigir divergências entre docs, specs e código | Onboarding e operação podem tomar decisões erradas | Parcial |
| P1 | Criar o app separado `knowledge_hub` | Evita manter documentos e vetores no Core | Não iniciado |
| P1 | Vincular conversas a Project/Squad | RBAC completo no atendimento | Não implementado |
| P1 | Consolidar workers e filas Redis | Isolamento operacional real | Configuração parcial |
| P1 | Definir telemetria e healthchecks finais | Observabilidade insuficiente | Parcial |
| P2 | Extrair o orquestrador legado obsoleto | Eliminar código que referencia modelos inexistentes | Parcial |
| P2 | Completar direitos LGPD operacionais | Consentimento, exportação e anonimizacao ainda incompletos | Parcial |

## 6. Alternativas de execução

### Alternativa A — Evolução incremental sem mover documentos

**Vantagens:**

- menor risco imediato;
- reutiliza Omnichannel, RBAC, Evolution e testes existentes;
- permite entregar a IA funcional antes de uma redistribuição física;
- reduz custo de migração inicial.

**Desvantagens:**

- mantém temporariamente `Document` e `DocumentChunk` no Core;
- contradiz a separação arquitetural definida para o primeiro ciclo;
- pode ampliar a dependência circular entre ingestão, RBAC e mensageria;
- cria uma migração adicional desnecessária se o domínio for separado imediatamente.

**Indicação:** não é a estratégia recomendada neste momento, salvo como contenção temporária durante a discovery da spec.

### Alternativa B — Knowledge Hub separado desde o início

**Vantagens:**

- separação clara entre Core, Omnichannel e Knowledge Hub;
- facilita escalabilidade independente;
- permite que documentos sigam o RBAC sem pertencer ao Core;
- prepara o projeto para múltiplos canais e provedores;
- evita uma segunda migração estrutural.

**Desvantagens:**

- maior custo inicial;
- exige contratos cross-app desde o começo;
- demanda migrar modelos e testar dados existentes;
- pode atrasar o MVP se a equipe tentar generalizar demais.

**Indicação:** alternativa recomendada para o primeiro ciclo, com Soft FK em vez de acoplamento duro entre apps.

### Alternativa C — Implementação modular em vertical completa

**Vantagem principal:** combina o app separado com entregas funcionais em curto prazo.

Fase curta:

1. criar o app `knowledge_hub` separado;
2. incorporar a lógica de triagem ao app Omnichannel;
3. implementar ingestão, RAG e handoff mínimo;
4. integrar WhatsApp como primeiro canal;
5. testar frontend de upload e progresso;
6. preservar Telegram e Discord como contratos futuros de adapter;
7. validar tudo por spec, plan e tasks;

Fase posterior:

1. ampliar políticas por Project/Squad;
2. separar workers e Redis conforme carga real;
3. refinar retenção e direitos LGPD;
4. adicionar Telegram e Discord sem alterar o orquestrador;
5. introduzir RLS ou outra política física apenas após medição e aprovação.

**Trade-off:** exige definição rigorosa de contratos no início, mas evita manter dívida no Core e reduz a complexidade futura de canais e documentos.

**Indicação:** estratégia preferencial.

## 7. Sequenciamento recomendado

### Marco 1 — Reconciliação documental

- rotular o que é implementado, parcial ou planejado;
- remover afirmações de RLS, RAG automático ou orquestração legado quando não houver comportamento ativo;
- alinhar README, Arc42 e manuais aos recursos reais;
- não alterar código nesta etapa.

### Marco 2 — Contrato funcional de IA

Antes da implementação, especificar:

- estados da conversa;
- regras de `context_locked`;
- handoff em palavras de escape;
- limite de falhas RAG;
- regras de envio autônomo;
- formato de fonte e citação;
- timeout e retry;
- impacto em PII e auditoria.

### Marco 3 — RAG mínimo seguro

- definir como documentos são ingeridos;
- definir scopes disponíveis;
- aplicar filtros antes e durante a busca;
- executar busca vetorial real;
- bloquear a resposta sem fonte quando não houver evidência;
- registrar auditoria e latência.

### Marco 4 — Inteligência conversacional

- escolher uma única implementação ativa;
- integrar triagem, RAG e atendimento humano;
- remover ou desativar o orquestrador legado obsoleto;
- proteger toda resposta contra envio em `ACTIVE_HUMAN`;
- migrar contextos do Redis sem vazamento entre tenants.

### Marco 5 — Knowledge Hub separado

Criar o app dedicada desde o primeiro ciclo:

- mover `Document` e `DocumentChunk` para `knowledge_hub`;
- manter vínculo organizacional por Soft FK quando necessário;
- incluir Department, Project e Squad como escopos explícitos;
- implementar upload e ingestão assíncrona;
- manter o frontend de documentos integrado ao RBAC;
- executar migração em banco limpo e banco com dados;
- testar isolamento, recall e citação de fontes.

### Marco 6 — Concluir fronteiras e operação

- vincular conversas a Project/Squad quando o modelo de produto exigir;
- validar Redis dedicado em ambiente real;
- definir healthchecks e alertas;
- implementar observabilidade centralizada;
- validar LGPD operacional completa.

## 8. Decisões que precisam ser aprovadas

Antes de abrir o próximo ciclo de implementação, deve existir decisão explícita sobre:

1. RAG mínimo ou extração do Knowledge Hub primeiro;
2. uso de RLS PostgreSQL ou defesa exclusivamente por filtros ORM/testes;
3. integração direta de Ollama/Gemini ou manutenção de múltiplos provedores;
4. a conversa será isolada somente por Organization ou também por Department/Project/Squad;
5. Redis dedicado será obrigatório no primeiro estágio ou reservado para produção;
6. a política de retenção e direitos LGPD do legado será analisada e absorvida mediante matriz de conformidade aprovada;
7. o legado `core/orchestrator/` será refatorado em interfaces de domínio, preservando comportamento validado e removendo referências obsoletas.

## 9. Critérios de conclusão da adequação

A adequação não estará concluída apenas pela troca de arquivos. Os critérios devem incluir:

- a mesma conversa não recebe duas respostas concorrentes;
- uma conversa humana nunca dispara uma resposta IA autônoma;
- nenhum chunk de outra organização é recuperado;
- palavras de escape promovem handoff mesmo em contexto bloqueado;
- falhas consecutivas desbloqueiam triagem ou handoff;
- mensagens fantasmas não existem após falha externa;
- a Evolution API pode ficar indisponível sem perder o texto digitado;
- um banco recém-iniciado gera os dados básicos necessários;
- testes integram webhook, banco, Redis, Evolution mockada e frontend;
- a documentação apresenta o estado real com rótulos de fidelidade;
- todos os artefatos novos seguem o pipeline SDD e são aprovados por HITL.

## 10. Próxima ação recomendada

A próxima etapa não deve ser alteração de código. Deve ser a criação de uma `spec` formal para:

- criar o app separado `knowledge_hub`;
- implementar ingestão e consulta de documentos ligada ao RBAC atual;
- reconciliar o legado de IA com o Omnichannel ativo;
- definir o MVP de RAG seguro;
- definir handoff, context lock e recuperação;
- normalizar canais como adapters para WhatsApp, Telegram e Discord;
- preparar a análise LGPD de retenção, exportação e anonimização;
- gerar plan e tasks apenas após aprovação da especificação.
