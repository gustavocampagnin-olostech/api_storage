# PRD — API de Armazenamento de Documentos Médicos

## Visão Geral

Municípios atendidos pela Olostech utilizam sistemas legados sem padronização para armazenar documentos médicos (exames, receitas, laudos, atestados, entre outros). Isso resulta em fragmentação de dados, dificuldade de auditoria, riscos de segurança e não conformidade com a LGPD.

A **API de Armazenamento de Documentos** é um serviço centralizado, multi-tenant e seguro que permite o upload, armazenamento, consulta e download controlado de documentos médicos. A API será consumida pelos sistemas já existentes da Olostech, fornecendo um contrato padronizado para gestão documental em ambiente de saúde pública.

A API **não possui interface frontend** — é um serviço backend puro que expõe endpoints REST.

## Objetivos

| # | Objetivo | Métrica / Critério de Sucesso |
|---|----------|-------------------------------|
| 1 | Padronizar o armazenamento de documentos médicos em todos os municípios | 100% dos novos documentos trafegam pela API |
| 2 | Garantir conformidade com a LGPD | Auditoria completa de todo acesso a documentos; dados isolados por tenant |
| 3 | Suportar operação multi-tenant escalável | Suportar ~30 tenants no lançamento com crescimento sob demanda |
| 4 | Minimizar latência de upload e download | Upload via presigned URL direto ao storage; download com TTL curto |
| 5 | Garantir alta disponibilidade | Máxima disponibilidade possível; janelas de manutenção planejadas |
| 6 | Assegurar integridade e segurança dos documentos | Pipeline de validação (antivírus + magic bytes) em 100% dos uploads |

## Histórias de Usuário

### MEDICO

- Como **médico**, eu quero fazer upload de um documento (exame, laudo, receita) vinculado a um paciente para que o registro fique disponível de forma segura e auditável.
- Como **médico**, eu quero baixar um documento de um paciente sob meu cuidado para que eu possa consultá-lo durante o atendimento.
- Como **médico**, eu quero buscar documentos por paciente, tipo ou período para localizar rapidamente o que preciso.

### ATENDENTE

- Como **atendente**, eu quero fazer upload de documentos recebidos na unidade de saúde para que fiquem registrados no sistema.
- Como **atendente**, eu quero listar os documentos de um paciente para auxiliar no atendimento.

### AUDITOR

- Como **auditor**, eu quero consultar o histórico de acessos (quem visualizou/baixou cada documento) para fins de auditoria e conformidade.
- Como **auditor**, eu quero buscar documentos por múltiplos filtros (ID, paciente, médico, tipo, período) para investigações.

### ADMIN

- Como **administrador**, eu quero gerenciar as políticas de retenção e expurgo de documentos para garantir conformidade regulatória.
- Como **administrador**, eu quero configurar limites de tamanho e tipos de arquivo permitidos por tenant.

### GESTOR_MUNICIPAL

- Como **gestor municipal**, eu quero visualizar métricas e relatórios de uso do armazenamento do meu município para acompanhar a operação.
- Como **gestor municipal**, eu quero garantir que documentos do meu município não sejam acessíveis por outros tenants.

### PACIENTE (receptor)

- Como **paciente**, eu quero receber documentos médicos (exames, receitas) gerados pelos profissionais de saúde que me atenderam.

## Funcionalidades Principais

### FP-01: Upload Seguro de Documentos (2 fases)

O upload ocorre em duas fases para evitar que o binário trafegue pela API.

**Fase 1 — Inicialização:** o cliente envia metadados (paciente, médico, tipo, unidade, nome do arquivo, content-type, tamanho, checksum). A API valida permissões, isolamento de tenant e regras de negócio, cria o registro com status `PENDING_UPLOAD` e retorna uma presigned URL para upload direto ao object storage.

**Fase 2 — Confirmação:** o cliente notifica a API que o upload foi concluído. A API verifica existência do objeto, tamanho e checksum. O status passa para `PENDING_SCAN` e um evento é publicado para o pipeline assíncrono.

**Requisitos funcionais:**
1. RF-01: A API deve gerar presigned URLs com TTL configurável (padrão 5 minutos).
2. RF-02: A API deve validar JWT e permissões (RBAC + ABAC) antes de gerar a URL.
3. RF-03: A API deve garantir idempotência via `correlationId + checksum`.
4. RF-04: A API deve validar que o tipo de arquivo está na lista de permitidos.
5. RF-05: A API deve suportar configuração de tamanho máximo por tenant (desabilitado por padrão, preparado para ativação futura).

### FP-02: Pipeline de Segurança Assíncrona

Após a confirmação do upload, um worker processa o documento de forma assíncrona.

**Etapas:** scan antivírus (ClamAV) → validação de tipo real via magic bytes → atualização de status.

**Requisitos funcionais:**
6. RF-06: O worker deve executar scan antivírus em 100% dos uploads.
7. RF-07: O worker deve validar o tipo real do arquivo (magic bytes) contra o content-type declarado.
8. RF-08: O status do documento deve ser atualizado para `SAFE`, `INFECTED`, `INVALID_TYPE` ou `ERROR_SCAN`.
9. RF-09: Documentos com status `INFECTED` devem ser bloqueados para download e marcados para remoção.

### FP-03: Download Seguro de Documentos

O download é feito via presigned URL GET com TTL curto, após validação de permissões.

**Requisitos funcionais:**
10. RF-10: Apenas documentos com status `SAFE` podem ser baixados.
11. RF-11: A API deve validar permissões RBAC + ABAC e isolamento de tenant antes de gerar a URL.
12. RF-12: Toda emissão de link de download deve ser registrada na auditoria (`DOWNLOAD_LINK_ISSUED`).

### FP-04: Busca e Listagem de Documentos

A API deve permitir busca e filtro de documentos por múltiplos critérios.

**Requisitos funcionais:**
13. RF-13: A API deve suportar busca por: ID do documento, paciente, médico, tipo de documento e período (data início/fim).
14. RF-14: Os resultados devem ser paginados.
15. RF-15: A busca deve respeitar o isolamento de tenant — nunca retornar documentos de outro tenant.
16. RF-16: A busca deve respeitar as permissões do papel do usuário (ex: atendente não vê documentos de outra unidade sem permissão).

### FP-05: Versionamento de Documentos

Documentos podem ser substituídos, mantendo o histórico de versões anteriores.

**Requisitos funcionais:**
17. RF-17: Ao substituir um documento, a versão anterior deve ser preservada e acessível.
18. RF-18: A versão mais recente deve ser a retornada por padrão nas buscas e downloads.
19. RF-19: O histórico de versões deve ser consultável por documento.

### FP-06: Compartilhamento entre Unidades (mesmo tenant)

Documentos podem ser compartilhados entre unidades de saúde pertencentes ao mesmo município (tenant).

**Requisitos funcionais:**
20. RF-20: Um documento pode ser compartilhado com uma ou mais unidades do mesmo tenant.
21. RF-21: O compartilhamento não duplica o arquivo no storage — apenas estende as permissões de acesso.
22. RF-22: O compartilhamento deve ser registrado na auditoria.

### FP-07: Auditoria Completa

Toda ação sobre documentos deve ser rastreável.

**Requisitos funcionais:**
23. RF-23: Eventos auditados: `UPLOAD_INITIATED`, `UPLOAD_COMPLETED`, `SCAN_COMPLETED`, `DOWNLOAD_LINK_ISSUED`, `DOCUMENT_SHARED`, `VERSION_CREATED`, `DELETION_SCHEDULED`, `DOCUMENT_DELETED`.
24. RF-24: Cada evento deve registrar: document_id, user_id, role, tenant_id, IP, user-agent e timestamp.
25. RF-25: Os logs de auditoria devem ser imutáveis (append-only).

### FP-08: Retenção e Expurgo

Documentos devem respeitar políticas de retenção configuráveis por tipo.

**Requisitos funcionais:**
26. RF-26: Cada tipo de documento deve ter um período de retenção configurável por tenant.
27. RF-27: Ao expirar, o documento recebe status `DELETION_SCHEDULED` com uma janela de restauração.
28. RF-28: Após a janela, o arquivo deve ser removido do storage e os metadados anonimizados.

## Experiência do Usuário

### Consumidores

A API será consumida exclusivamente por sistemas backend já existentes da Olostech. Não há interface de usuário final direta.

### Contrato da API

- Endpoints REST com respostas JSON padronizadas.
- Códigos HTTP semânticos (201 para criação, 400 para validação, 403 para permissão, 404 para não encontrado, 409 para conflito de idempotência).
- Mensagens de erro estruturadas com código, mensagem e detalhes.
- Paginação padronizada em endpoints de listagem.
- Correlation ID obrigatório em todas as requisições para rastreabilidade.

### Fluxo Principal — Upload

1. Sistema cliente autentica via JWT.
2. Sistema cliente envia `POST /uploads/init` com metadados.
3. API retorna `documentId` + presigned URL.
4. Sistema cliente faz upload direto ao storage via presigned URL.
5. Sistema cliente envia `POST /uploads/complete` para confirmar.
6. Pipeline assíncrona valida o documento.
7. Documento fica disponível com status `SAFE`.

### Fluxo Principal — Download

1. Sistema cliente envia `GET /documents/:id/download`.
2. API valida permissões e status.
3. API retorna presigned URL GET com TTL curto.
4. Sistema cliente redireciona ou consome a URL.

## Restrições Técnicas de Alto Nível

| Restrição | Detalhe |
|-----------|---------|
| Conformidade LGPD | Dados isolados por tenant; auditoria completa; anonimização no expurgo |
| Multi-tenant | ~30 tenants iniciais; toda query filtrada por `tenant_id`; escalável para novos clientes |
| Autenticação | JWT validado via JWKS; expiração curta |
| Autorização | RBAC + ABAC: papéis (ADMIN, MEDICO, ATENDENTE, AUDITOR, GESTOR_MUNICIPAL) + contexto (tenant, unidade, vínculo paciente) |
| Integração | Consumida por sistemas Olostech existentes; contratos REST padronizados |
| Formatos de arquivo | Todos os formatos comuns permitidos (PDF, JPEG, PNG, TIFF, etc.) |
| Tamanho de arquivo | Sem limite fixo na v1; API preparada para limites configuráveis por tenant |
| Disponibilidade | Máxima possível; janelas de manutenção planejadas permitidas |
| Segurança de transporte | TLS obrigatório; storage com server-side encryption; sem acesso público ao bucket |
| Observabilidade | Logs estruturados com correlation ID; métricas de upload, scan e latência |

## Fora de Escopo

| Item | Motivo |
|------|--------|
| Visualização/preview de documentos no navegador | Planejado para versão futura |
| OCR ou extração de dados dos documentos | Não é requisito atual |
| Notificações (email, push) sobre status de documentos | Não é requisito atual |
| Interface frontend | A API é um serviço backend puro |
| Suporte a protocolos específicos de imagem médica (DICOM) | Pode ser avaliado em versão futura |
| Compartilhamento entre tenants diferentes | Fora do modelo de segurança multi-tenant |
