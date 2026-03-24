# PRD — API de Armazenamento de Documentos Médicos

## Visão Geral

Municípios atendidos pela Olostech utilizam sistemas legados sem padronização para armazenar documentos médicos (exames, receitas, laudos, atestados, entre outros). Isso resulta em fragmentação de dados, dificuldade de auditoria, riscos de segurança e não conformidade com a LGPD.

A **API de Armazenamento de Documentos** é um serviço centralizado e seguro que permite o upload, armazenamento, consulta e download controlado de documentos médicos. A API será consumida pelos sistemas já existentes da Olostech, fornecendo um contrato padronizado para gestão documental em ambiente de saúde pública.

A API **não possui interface frontend** — é um serviço backend puro que expõe endpoints REST.

**Autenticação e autorização de usuários finais** (médicos, atendentes, auditores etc.) são de responsabilidade exclusiva dos sistemas consumidores. Esta API não gerencia usuários, papéis nem permissões — apenas valida o JWT do sistema chamador, o código do tenant e o `user_id` recebidos via headers. O `user_id` é registrado em todos os eventos de auditoria para rastreabilidade do usuário final.

## Objetivos

| # | Objetivo | Métrica / Critério de Sucesso |
|---|----------|-------------------------------|
| 1 | Padronizar o armazenamento de documentos médicos em todos os municípios | 100% dos novos documentos trafegam pela API |
| 2 | Garantir conformidade com a LGPD | Auditoria completa de todo acesso a documentos; dados isolados por tenant (banco e bucket separados) |
| 3 | Suportar operação multi-tenant escalável com isolamento total | Cada tenant com banco de dados e bucket MinIO próprios; ~30 tenants no lançamento |
| 4 | Minimizar latência de upload e download | Upload via presigned URL direto ao MinIO; download com TTL curto |
| 5 | Garantir alta disponibilidade | Máxima disponibilidade possível; janelas de manutenção planejadas |
| 6 | Assegurar integridade e segurança dos documentos | Pipeline de validação (antivírus + magic bytes) em 100% dos uploads |

## Histórias de Usuário

> **Nota:** O "usuário" neste contexto é sempre um **sistema cliente** da Olostech que consome a API. O controle de acesso do usuário final (médico, atendente etc.) é de responsabilidade do sistema chamador.

### Sistema Cliente — Upload

- Como **sistema cliente**, eu quero fazer upload de um documento (exame, laudo, receita) vinculado a um paciente para que o registro fique disponível de forma segura e auditável no tenant correto.
- Como **sistema cliente**, eu quero informar o **tipo do documento** no upload para que o arquivo seja armazenado no repositório (prefixo) adequado dentro do bucket do tenant.

### Sistema Cliente — Download

- Como **sistema cliente**, eu quero baixar um documento de um paciente para que o usuário final possa consultá-lo durante o atendimento.

### Sistema Cliente — Busca

- Como **sistema cliente**, eu quero buscar documentos por paciente, tipo de documento ou período para localizar rapidamente o que é necessário.

### Sistema Cliente — Auditoria

- Como **sistema cliente**, eu quero consultar o histórico de acessos (quem gerou link de download, quem fez upload) para fins de auditoria e conformidade.
- Como **sistema cliente**, eu quero buscar documentos por múltiplos filtros (ID, paciente, tipo, período) para investigações.

### Sistema Cliente — Administração

- Como **sistema cliente**, eu quero gerenciar as políticas de retenção e expurgo de documentos do meu tenant.
- Como **sistema cliente**, eu quero configurar limites de tamanho e tipos de arquivo permitidos.

### Sistema Cliente — Métricas

- Como **sistema cliente**, eu quero consultar métricas de uso do armazenamento do meu tenant para acompanhar a operação.

## Arquitetura Multi-Tenant

### Estratégia: Database-per-Tenant + Bucket-per-Tenant

Cada município (tenant) possui **isolamento total** tanto na camada de dados quanto no object storage.

### Identificação do Tenant

Toda requisição à API deve incluir:

1. **Header `X-Tenant-Code`**: código numérico identificador do município (ex: `4435`, `4438`). A API utiliza esse código para resolver dinamicamente a conexão ao banco de dados e o bucket MinIO correspondentes.
2. **JWT válido** no header `Authorization`: identifica e autentica o sistema chamador. A API valida assinatura e expiração do token.

A API mantém um **registro central de tenants** via **arquivo de configuração e/ou variáveis de ambiente** que mapeia cada `tenant_code` para:

- String de conexão do banco de dados do tenant
- Nome do bucket MinIO do tenant
- Configurações específicas (limites de tamanho, tipos permitidos, políticas de retenção)

A adição de novos tenants requer atualização da configuração e redeploy do serviço.

### Banco de Dados por Tenant

Cada município possui sua própria instância/schema de banco de dados. Isso garante:

- **Isolamento total dos dados**: nenhuma query pode vazar dados entre tenants
- **Manutenção independente**: migrações, backups e restaurações por tenant
- **Compliance LGPD**: dados do município permanecem logicamente (e potencialmente fisicamente) separados

O fluxo de resolução por requisição:

1. API recebe a requisição com header `X-Tenant-Code`
2. API busca no registro de tenants a configuração correspondente
3. API estabelece (ou reutiliza do pool) a conexão ao banco de dados do tenant
4. Toda operação de persistência e consulta utiliza essa conexão

### MinIO: Bucket por Tenant + Prefixos por Tipo

O **MinIO** é o object storage utilizado pela API. A organização dos arquivos segue a estrutura:

```
bucket: <tenant_code>
  └── <document_type>/
      └── <YYYY>/<MM>/
          └── <document_id>/<filename>
```

**Exemplo concreto:**

```
bucket: 4435
  ├── exames/
  │   └── 2025/06/
  │       ├── doc-uuid-001/hemograma.pdf
  │       └── doc-uuid-002/raio-x-torax.png
  ├── laudos/
  │   └── 2025/06/
  │       └── doc-uuid-003/laudo-cardiologico.pdf
  ├── receitas/
  │   └── 2025/07/
  │       └── doc-uuid-004/receita-controlada.pdf
  └── atestados/
      └── 2025/07/
          └── doc-uuid-005/atestado-medico.pdf
```

**Regras:**

- Um bucket é criado automaticamente (ou via provisionamento) quando um novo tenant é registrado.
- O `document_type` é um valor obrigatório enviado pelo sistema cliente no momento do upload (ex: `exames`, `laudos`, `receitas`, `atestados`, `outros`).
- A API mantém uma lista de tipos válidos configurável por tenant. Tipos não reconhecidos são rejeitados.
- A hierarquia `<YYYY>/<MM>/` facilita lifecycle policies no MinIO e particionamento lógico por período.
- O bucket não possui acesso público — todo acesso é feito via presigned URLs geradas pela API.

## Funcionalidades Principais

### FP-01: Upload Seguro de Documentos (2 fases)

O upload ocorre em duas fases para evitar que o binário trafegue pela API.

**Fase 1 — Inicialização:** o sistema cliente envia metadados (paciente, tipo de documento, unidade, nome do arquivo, content-type, tamanho, checksum). A API valida o JWT, resolve o tenant via header, aplica regras de negócio, cria o registro com status `PENDING_UPLOAD` no banco do tenant e retorna uma presigned URL apontando para o bucket e prefixo corretos no MinIO.

**Fase 2 — Confirmação:** o sistema cliente notifica a API que o upload foi concluído. A API verifica existência do objeto no MinIO, tamanho e checksum. O status passa para `PENDING_SCAN` e um evento é publicado para o pipeline assíncrono.

**Requisitos funcionais:**
1. RF-01: A API deve gerar presigned URLs com TTL configurável (padrão 5 minutos), apontando para o bucket do tenant e prefixo correspondente ao `document_type`.
2. RF-02: A API deve validar o JWT do sistema chamador e o header `X-Tenant-Code` antes de qualquer operação.
3. RF-03: A API deve garantir idempotência via `correlationId + checksum`.
4. RF-04: A API deve validar que o tipo de arquivo está na lista de permitidos para o tenant.
5. RF-05: A API deve suportar configuração de tamanho máximo por tenant (desabilitado por padrão, preparado para ativação futura).
6. RF-06: O campo `document_type` é obrigatório no payload de inicialização e deve pertencer à lista de tipos válidos do tenant.

### FP-02: Pipeline de Segurança Assíncrona

Após a confirmação do upload, um worker processa o documento de forma assíncrona.

**Etapas:** scan antivírus (ClamAV) → validação de tipo real via magic bytes → atualização de status.

**Requisitos funcionais:**
7. RF-07: O worker deve executar scan antivírus em 100% dos uploads.
8. RF-08: O worker deve validar o tipo real do arquivo (magic bytes) contra o content-type declarado.
9. RF-09: O status do documento deve ser atualizado para `SAFE`, `INFECTED`, `INVALID_TYPE` ou `ERROR_SCAN`.
10. RF-10: Documentos com status `INFECTED` devem ser bloqueados para download e marcados para remoção.

### FP-03: Download Seguro de Documentos

O download é feito via presigned URL GET com TTL curto, após validação do tenant.

**Requisitos funcionais:**
11. RF-11: Apenas documentos com status `SAFE` podem ser baixados.
12. RF-12: A API deve validar o JWT e o `X-Tenant-Code`, garantindo que o documento pertence ao tenant solicitante.
13. RF-13: Toda emissão de link de download deve ser registrada na auditoria (`DOWNLOAD_LINK_ISSUED`).

### FP-04: Busca e Listagem de Documentos

A API deve permitir busca e filtro de documentos por múltiplos critérios.

**Requisitos funcionais:**
14. RF-14: A API deve suportar busca por: ID do documento, paciente, tipo de documento (`document_type`) e período (data início/fim).
15. RF-15: Os resultados devem ser paginados.
16. RF-16: A busca opera exclusivamente no banco de dados do tenant resolvido pelo `X-Tenant-Code` — isolamento é garantido pela arquitetura database-per-tenant.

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
21. RF-21: O compartilhamento não duplica o arquivo no MinIO — apenas estende a visibilidade nos metadados.
22. RF-22: O compartilhamento deve ser registrado na auditoria.

### FP-07: Auditoria Completa

Toda ação sobre documentos deve ser rastreável.

**Requisitos funcionais:**
23. RF-23: Eventos auditados: `UPLOAD_INITIATED`, `UPLOAD_COMPLETED`, `SCAN_COMPLETED`, `DOWNLOAD_LINK_ISSUED`, `DOCUMENT_SHARED`, `VERSION_CREATED`, `DELETION_SCHEDULED`, `DOCUMENT_DELETED`.
24. RF-24: Cada evento deve registrar: `document_id`, `user_id` (identificação do usuário final, enviado pelo sistema chamador), `system_caller` (identificação do sistema chamador extraída do JWT), `tenant_code`, `IP`, `user-agent`, `correlation_id` e `timestamp`.
25. RF-25: O campo `user_id` é obrigatório em todas as requisições que geram eventos de auditoria, permitindo rastrear qual usuário final executou cada ação.
26. RF-26: Os logs de auditoria devem ser imutáveis (append-only) e armazenados no banco de dados do respectivo tenant.

### FP-08: Retenção e Expurgo

Documentos devem respeitar políticas de retenção configuráveis por tipo.

**Requisitos funcionais:**
27. RF-27: Cada `document_type` deve ter um período de retenção configurável por tenant.
28. RF-28: Ao expirar, o documento recebe status `DELETION_SCHEDULED` com uma janela de restauração.
29. RF-29: Após a janela, o arquivo deve ser removido do MinIO e os metadados anonimizados no banco do tenant.

## Experiência do Integrador

### Consumidores

A API será consumida exclusivamente por sistemas backend já existentes da Olostech. Não há interface de usuário final direta. A gestão de usuários, papéis e permissões é de responsabilidade dos sistemas consumidores.

### Contrato da API

- Endpoints REST com respostas JSON padronizadas.
- Códigos HTTP semânticos (201 para criação, 400 para validação, 401 para JWT inválido, 403 para tenant não autorizado, 404 para não encontrado, 409 para conflito de idempotência).
- Mensagens de erro estruturadas com código, mensagem e detalhes.
- Paginação padronizada em endpoints de listagem.
- `Correlation-Id` obrigatório em todas as requisições para rastreabilidade.
- `X-Tenant-Code` obrigatório em todas as requisições para resolução do tenant.
- `X-User-Id` obrigatório em todas as requisições para registro de auditoria.

### Headers Obrigatórios

| Header | Descrição |
|--------|-----------|
| `Authorization` | Bearer token JWT do sistema chamador |
| `X-Tenant-Code` | Código numérico identificador do município/tenant (ex: `4435`) |
| `X-User-Id` | Identificação do usuário final no sistema chamador (obrigatório para rastreabilidade de auditoria) |
| `Correlation-Id` | ID único da requisição para rastreabilidade ponta a ponta |

### Fluxo Principal — Upload

1. Sistema cliente autentica via JWT e identifica o tenant via `X-Tenant-Code`.
2. Sistema cliente envia `POST /uploads/init` com metadados (incluindo `document_type`).
3. API valida JWT + tenant, resolve banco e bucket, valida `document_type`.
4. API cria registro no banco do tenant e retorna `documentId` + presigned URL (apontando para `<tenant_code>/<document_type>/<YYYY>/<MM>/<documentId>/`).
5. Sistema cliente faz upload direto ao MinIO via presigned URL.
6. Sistema cliente envia `POST /uploads/complete` para confirmar.
7. Pipeline assíncrona valida o documento (antivírus + magic bytes).
8. Documento fica disponível com status `SAFE`.

### Fluxo Principal — Download

1. Sistema cliente envia `GET /documents/:id/download` com JWT + `X-Tenant-Code`.
2. API valida JWT e tenant, verifica que o documento pertence ao tenant.
3. API retorna presigned URL GET com TTL curto.
4. Sistema cliente redireciona ou consome a URL.

## Restrições Técnicas de Alto Nível

| Restrição | Detalhe |
|-----------|---------|
| Conformidade LGPD | Dados isolados por tenant (banco + bucket separados); auditoria completa; anonimização no expurgo |
| Multi-tenant | ~30 tenants iniciais; database-per-tenant + bucket-per-tenant; escalável para novos clientes via provisionamento |
| Autenticação | JWT do sistema chamador validado por assinatura e expiração; sem gestão de usuários finais na API |
| Autorização | Controlada pelos sistemas consumidores; a API garante apenas isolamento de tenant |
| Object Storage | MinIO com bucket-per-tenant e prefixos por `document_type`; presigned URLs para upload/download |
| Integração | Consumida por sistemas Olostech existentes; contratos REST padronizados; headers obrigatórios (`Authorization`, `X-Tenant-Code`, `X-User-Id`, `Correlation-Id`) |
| Formatos de arquivo | Todos os formatos comuns permitidos (PDF, JPEG, PNG, TIFF, etc.); lista configurável por tenant |
| Tamanho de arquivo | Sem limite fixo na v1; API preparada para limites configuráveis por tenant |
| Disponibilidade | Máxima possível; janelas de manutenção planejadas permitidas |
| Segurança de transporte | TLS obrigatório; MinIO com server-side encryption; sem acesso público a buckets |
| Observabilidade | Logs estruturados com `correlation_id`; métricas de upload, scan e latência |

## Fora de Escopo

| Item | Motivo |
|------|--------|
| Gestão de usuários finais (criação, autenticação, papéis, permissões) | Responsabilidade dos sistemas consumidores |
| Visualização/preview de documentos no navegador | Planejado para versão futura |
| OCR ou extração de dados dos documentos | Não é requisito atual |
| Notificações (email, push) sobre status de documentos | Não é requisito atual |
| Interface frontend | A API é um serviço backend puro |
| Suporte a protocolos específicos de imagem médica (DICOM) | Pode ser avaliado em versão futura |
| Compartilhamento entre tenants diferentes | Fora do modelo de segurança — cada tenant é completamente isolado |
