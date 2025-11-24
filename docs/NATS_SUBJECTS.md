# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-marketplace-integrator.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-marketplace-integrator.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-marketplace-integrator.state.mcp.create` - Criação de novo MCP
- `mcp-marketplace-integrator.state.mcp.update` - Atualização de MCP existente
- `mcp-marketplace-integrator.state.mcp.delete` - Exclusão de MCP
- `mcp-marketplace-integrator.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-marketplace-integrator.state.events.>` - Todos os eventos de estado
- `mcp-marketplace-integrator.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-marketplace-integrator.state.events.template` - Eventos relacionados a templates
- `mcp-marketplace-integrator.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-marketplace-integrator.state.cache.invalidate` - Invalidação de cache
- `mcp-marketplace-integrator.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-marketplace-integrator.mcp.generate` - Geração de projeto MCP
- `mcp-marketplace-integrator.mcp.validate` - Validação de projeto MCP
- `mcp-marketplace-integrator.mcp.deploy` - Deploy de projeto MCP
- `mcp-marketplace-integrator.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-marketplace-integrator.mcp.handlers.>` - Todos os handlers MCP
- `mcp-marketplace-integrator.mcp.handlers.tools` - Handlers de tools
- `mcp-marketplace-integrator.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-marketplace-integrator.ai.chat` - Requisições de chat
- `mcp-marketplace-integrator.ai.rag` - Operações de RAG
- `mcp-marketplace-integrator.ai.memory` - Operações de memória
- `mcp-marketplace-integrator.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-marketplace-integrator.ai.models.>` - Operações com modelos
- `mcp-marketplace-integrator.ai.models.load` - Carregamento de modelo
- `mcp-marketplace-integrator.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-marketplace-integrator.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-marketplace-integrator.infrastructure.storage.>` - Operações de storage
- `mcp-marketplace-integrator.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-marketplace-integrator.services.orchestration.>` - Operações de orquestração
- `mcp-marketplace-integrator.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-marketplace-integrator.monitoring.metrics.>` - Publicação de métricas
- `mcp-marketplace-integrator.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-marketplace-integrator.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-marketplace-integrator.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-marketplace-integrator.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-marketplace-integrator.<componente>.<evento>` ou `mcp-marketplace-integrator.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-marketplace-integrator-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-marketplace-integrator.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-marketplace-integrator.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-marketplace-integrator.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-marketplace-integrator.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

