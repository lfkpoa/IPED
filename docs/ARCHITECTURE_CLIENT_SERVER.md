# IPED Client-Server Architecture - Documento Técnico Detalhado

**Versão**: 1.0  
**Data**: 2025-05-25  
**Autores**: IPED Development Team  
**Status**: Proposta Técnica

---

## 📋 Índice

1. [Visão Geral](#visão-geral)
2. [Contexto Atual](#contexto-atual)
3. [Problemas e Limitações](#problemas-e-limitações)
4. [Objetivos e Benefícios](#objetivos-e-benefícios)
5. [Arquitetura Proposta](#arquitetura-proposta)
6. [Componentes Principais](#componentes-principais)
7. [Especificações Técnicas](#especificações-técnicas)
8. [Segurança](#segurança)
9. [Performance e Escalabilidade](#performance-e-escalabilidade)
10. [Plano de Implementação](#plano-de-implementação)
11. [Riscos e Mitigações](#riscos-e-mitigações)
12. [Timeline e Recursos](#timeline-e-recursos)

---

## 1. Visão Geral

### 1.1 Objetivo Principal

Transformar o **IPED** (Indexador e Processador de Evidências Digitais) de uma ferramenta desktop/standalone em uma **arquitetura cliente-servidor** escalável, permitindo:

- ✅ Acesso remoto a bases de dados IPED via HTTP/HTTPS
- ✅ Distribuição de processamento em múltiplos servidores
- ✅ Interface web moderna para análise forense
- ✅ Suporte a múltiplos usuários simultâneos com controle de acesso
- ✅ Escalabilidade horizontal para grandes volumes de dados (1B+ items)

### 1.2 Escopo

**Incluído:**
- Abstração de acesso a dados (IIPEDSource remoto)
- API REST expandida com endpoints críticos
- Cliente HTTP inteligente com cache e retry logic
- Autenticação e autorização baseada em JWT
- Dashboard web para buscas e análise
- Documentação técnica e guias de deployment

**Excluído:**
- Interface gráfica desktop (mantida por compatibilidade)
- Refatoração completa do motor de processamento
- Suporte a cluster distribuído complexo (Phase 2)
- Mobile app (roadmap futuro)

---

## 2. Contexto Atual

### 2.1 Arquitetura Existente

```
┌─────────────────────────────────────────┐
│         IPED Desktop Application         │
│  (iped-app - JavaFX Interface)          │
└──────────────┬──────────────────────────┘
               │
       ┌───────┴───────┐
       ▼               ▼
┌─────────────┐  ┌──────────────┐
│ IPED Engine │  │  WebAPI      │
│ (Local)     │  │  (Basic)     │
└──────┬──────┘  └──────┬───────┘
       │                │
       └────────┬───────┘
                ▼
        ┌────────────────────┐
        │ Local File System  │
        │ (Index + DB)       │
        └────────────────────┘
```

### 2.2 Componentes Atuais

| Módulo | Responsabilidade | Stack |
|--------|-----------------|-------|
| `iped-app` | Interface GUI desktop | JavaFX, Swing |
| `iped-engine` | Motor de processamento | Java, Lucene |
| `iped-api` | Interfaces abstratas | Java |
| `iped-webapi` | API REST básica | Jersey, Grizzly |
| `iped-parsers` | Extração de dados | Diversos |

### 2.3 Limitações Identificadas

| # | Problema | Impacto | Prioridade |
|---|----------|--------|-----------|
| 1 | Índices > 100GB lentos | Buscas demoram minutos | Alta |
| 2 | Sem multi-usuário | Impossível compartilhar casos | Alta |
| 3 | Transferência lenta | Análise remota inviável | Alta |
| 4 | Single point of failure | Downtime crítico | Média |
| 5 | Sem autenticação robusta | Segurança inadequada | Alta |
| 6 | Sem retry/cache | Falhas em WAN | Média |

---

## 3. Arquitetura Proposta

### 3.1 Visão de Alto Nível

```
┌──────────────────────────────────────────────────────────┐
│                    Client Layer                          │
├──────────────────────────────────────────────────────────┤
│ ┌─────────────────┐  ┌──────────────┐  ┌──────────────┐  │
│ │ Desktop App     │  │ Web Browser  │  │ Mobile App   │  │
│ │ (JavaFX/React)  │  │ (React/Vue)  │  │ (React-Nat)  │  │
│ └────────┬────────┘  └──────┬───────┘  └──────┬───────┘  │
│          │                  │                  │          │
└──────────┼──────────────────┼──────────────────┼──────────┘
           │                  │                  │
    ┌──────▼──────┬───────────▼──────┬───────────▼──────┐
    │             │                  │                  │
    ▼             ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│              HTTP/REST + WebSocket Layer                     │
│  (TLS 1.3 + JWT Authentication + Rate Limiting)             │
└────────────────────┬────────────────────────────────────────┘
                     │
    ┌────────────────▼──────────────────┐
    │  Load Balancer (Nginx/HAProxy)   │
    └────────────────┬──────────────────┘
                     │
    ┌────────────────▼──────────────────┐
    │  IPED Server Pool (Horizontal)   │
    │  ┌────────────┐  ┌────────────┐  │
    │  │ Server 1   │  │ Server N   │  │
    │  └──────┬─────┘  └──────┬─────┘  │
    │         │                │       │
    │  ┌──────▼────────────────▼──────┐ │
    │  │ RemoteIPEDSourceAdapter      │ │
    │  │ + Lucene Index Layer         │ │
    │  └──────┬───────────────────────┘ │
    └─────────┼──────────────────────────┘
              │
    ┌─────────▼──────────────────────────┐
    │  Shared Storage Layer              │
    │  ├─ NAS / S3 (Índices)            │
    │  ├─ Redis (Cache)                 │
    │  └─ PostgreSQL (Metadata)         │
    └────────────────────────────────────┘
```

### 3.2 Modos de Operação

#### Modo 1: Local (Backward Compatible)
```
Desktop App → LocalIPEDSource → Lucene Index (Local)
```
**Uso**: Análises locais, offline, compatibilidade

#### Modo 2: Remote Client
```
Desktop/Web App → RemoteIPEDSourceAdapter → IPED Server → Lucene Index (NAS)
```
**Uso**: Acesso centralizado, compartilhamento

#### Modo 3: Hybrid (Local Cache)
```
Desktop App → RemoteIPEDSourceAdapter (Cache Local) → IPED Server
(Fallback offline)
```
**Uso**: Resiliência, offline-first

---

## 4. Componentes Principais

### 4.1 RemoteIPEDSourceAdapter

**Responsabilidade**: Implementar `IIPEDSource` para acesso remoto via HTTP

```java
package iped.data.remote;

public class RemoteIPEDSourceAdapter implements IIPEDSource {
    
    private final IPEDRemoteClient client;
    private final RemoteCache cache;
    private final String sourceId;
    private final String remoteUrl;
    
    // Metadata cache
    private List<String> leafCategories;
    private Category categoryTree;
    private Set<String> keywords;
    
    public RemoteIPEDSourceAdapter(
        String remoteUrl,
        String sourceId,
        String authToken,
        long cacheTimeout
    ) {
        this.remoteUrl = remoteUrl;
        this.sourceId = sourceId;
        this.client = new IPEDRemoteClient(remoteUrl, authToken);
        this.cache = new RemoteCache(cacheTimeout);
    }
    
    @Override
    public IItem getItemByID(int id) throws IOException {
        // Cache check (L1: Memory, L2: Redis, L3: Disk)
        String cacheKey = "item:" + sourceId + ":" + id;
        IItem cached = cache.get(cacheKey, IItem.class);
        
        if (cached != null) {
            return cached;
        }
        
        // Remote fetch
        IItem item = client.getItem(sourceId, id);
        cache.put(cacheKey, item);
        
        return item;
    }
    
    @Override
    public List<String> getLeafCategories() {
        if (leafCategories == null) {
            leafCategories = client.getCategories(sourceId);
        }
        return leafCategories;
    }
    
    @Override
    public void close() {
        if (client != null) {
            client.close();
        }
    }
}
```

**Localização**: `iped-api/src/main/java/iped/data/remote/RemoteIPEDSourceAdapter.java`

### 4.2 IPEDRemoteClient

**Responsabilidade**: Cliente HTTP com connection pooling, retry logic, circuit breaker

```java
package iped.engine.remote.client;

import org.apache.http.client.HttpClient;
import org.apache.http.impl.client.HttpClientBuilder;
import org.apache.http.impl.conn.PoolingHttpClientConnectionManager;

public class IPEDRemoteClient {
    
    private static final int CONNECTION_POOL_SIZE = 20;
    private static final int SOCKET_TIMEOUT_MS = 30000;
    private static final int MAX_RETRIES = 3;
    
    private final PoolingHttpClientConnectionManager connManager;
    private final HttpClient httpClient;
    private final String baseUrl;
    private final String authToken;
    private final RetryStrategy retryStrategy;
    private final CircuitBreaker circuitBreaker;
    
    public IPEDRemoteClient(String baseUrl, String authToken) {
        this.baseUrl = baseUrl;
        this.authToken = authToken;
        
        // Connection Pool Setup
        connManager = new PoolingHttpClientConnectionManager();
        connManager.setMaxTotal(CONNECTION_POOL_SIZE);
        connManager.setDefaultMaxPerRoute(CONNECTION_POOL_SIZE / 2);
        
        this.httpClient = HttpClientBuilder.create()
            .setConnectionManager(connManager)
            .build();
        
        this.retryStrategy = new ExponentialBackoffRetryStrategy(MAX_RETRIES);
        this.circuitBreaker = new CircuitBreaker("iped-server");
    }
    
    /**
     * Busca remota com retry automático
     */
    public SearchResult search(String sourceId, SearchRequest request) 
        throws IOException, RemoteServerException {
        
        return circuitBreaker.execute(() -> {
            String url = baseUrl + "/api/v1/sources/" + sourceId + "/search";
            
            for (int attempt = 0; attempt <= MAX_RETRIES; attempt++) {
                try {
                    HttpPost post = new HttpPost(url);
                    post.addHeader("Authorization", "Bearer " + authToken);
                    post.addHeader("Content-Type", "application/json");
                    post.addHeader("Accept-Encoding", "gzip");
                    
                    StringEntity entity = new StringEntity(
                        new ObjectMapper().writeValueAsString(request)
                    );
                    post.setEntity(entity);
                    
                    HttpResponse response = httpClient.execute(post);
                    
                    if (response.getStatusLine().getStatusCode() == 200) {
                        return parseSearchResult(response);
                    }
                    
                    if (shouldRetry(response, attempt)) {
                        long waitMs = retryStrategy.getBackoffDuration(attempt);
                        Thread.sleep(waitMs);
                        continue;
                    }
                    
                    throw new RemoteServerException(
                        "Server error: " + response.getStatusLine()
                    );
                    
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    throw new RemoteServerException(e);
                }
            }
            
            throw new RemoteServerException("Max retries exceeded");
        });
    }
    
    public void close() {
        try {
            connManager.shutdown();
        } catch (Exception e) {
            // Log
        }
    }
}
```

**Localização**: `iped-engine/src/main/java/iped/engine/remote/client/IPEDRemoteClient.java`

### 4.3 RemoteCache

```java
package iped.engine.remote.cache;

public class RemoteCache {
    
    private static final long DEFAULT_TIMEOUT_MS = 3600000; // 1 hora
    
    private final ConcurrentHashMap<String, CacheEntry> l1Cache;
    private final RedisClient l2Cache;
    private final DiskCacheManager l3Cache;
    
    public <T> T get(String key, Class<T> type) {
        // L1: In-Memory
        CacheEntry entry = l1Cache.get(key);
        if (entry != null && !entry.isExpired()) {
            return (T) entry.getValue();
        }
        
        // L2: Redis (se disponível)
        if (l2Cache.isAvailable()) {
            Object cached = l2Cache.get(key);
            if (cached != null) {
                l1Cache.put(key, new CacheEntry(cached));
                return (T) cached;
            }
        }
        
        // L3: Disk
        Object diskValue = l3Cache.get(key);
        if (diskValue != null) {
            l1Cache.put(key, new CacheEntry(diskValue));
            return (T) diskValue;
        }
        
        return null;
    }
    
    public <T> void put(String key, T value) {
        CacheEntry entry = new CacheEntry(value);
        l1Cache.put(key, entry);
        
        if (l2Cache.isAvailable() && getSize(value) < 1_000_000) {
            l2Cache.put(key, value);
        }
        
        if (getSize(value) > 100_000) {
            l3Cache.put(key, value);
        }
    }
}
```

### 4.4 REST Endpoints (Server)

```java
@Path("/api/v1")
@Produces(MediaType.APPLICATION_JSON)
public class RemoteSearchAPI {
    
    @POST
    @Path("/sources/{sourceId}/search")
    @Authenticate(required = true)
    public Response search(
        @PathParam("sourceId") String sourceId,
        RemoteSearchRequest request
    ) throws Exception {
        User user = SecurityContext.getCurrentUser();
        if (!user.canAccess(sourceId)) {
            return Response.status(403).build();
        }
        
        IIPEDSource source = Sources.getSource(sourceId);
        IPEDSearcher searcher = new IPEDSearcher(source, request.getQuery());
        SearchResult result = searcher.search();
        
        RemoteSearchResponse response = new RemoteSearchResponse();
        response.setTotal(result.getIds().length);
        response.setItems(result.getIds());
        
        return Response.ok(response).build();
    }
    
    @GET
    @Path("/sources/{sourceId}/items/{itemId}")
    @Authenticate(required = true)
    public Response getItem(
        @PathParam("sourceId") String sourceId,
        @PathParam("itemId") int itemId
    ) throws Exception {
        User user = SecurityContext.getCurrentUser();
        if (!user.canAccess(sourceId)) {
            return Response.status(403).build();
        }
        
        IIPEDSource source = Sources.getSource(sourceId);
        IItem item = source.getItemByID(itemId);
        
        if (item == null) {
            return Response.status(404).build();
        }
        
        return Response.ok(new ItemResponse(item)).build();
    }
}
```

---

## 5. Especificações Técnicas

### 5.1 Protocolo e Formato

**HTTP/1.1 com TLS 1.3**

```json
POST /api/v1/sources/case001/search HTTP/1.1
Authorization: Bearer eyJhbGc...
Content-Type: application/json
Accept-Encoding: gzip

{
  "query": "text:password OR category:chat",
  "offset": 0,
  "limit": 50
}
```

### 5.2 Limites

| Parâmetro | Valor | Notas |
|-----------|-------|-------|
| Max Query String | 10 KB | Compressão se > 1KB |
| Max Items per Page | 1000 | Default: 50 |
| Max Requests | 100/min | Rate limiting |
| Query Timeout | 60s | Cancelar após 60s |
| Token TTL | 1 hora | Refresh: 24h |

---

## 6. Segurança

### 6.1 Autenticação (JWT)

```java
POST /api/v1/auth/login
{
  "username": "analyst1",
  "password": "secure-password"
}

// Response
{
  "accessToken": "eyJhbGc...",
  "refreshToken": "eyJhbGc...",
  "expiresIn": 3600
}
```

### 6.2 Autorização (RBAC)

```
VIEWER:     search, read
ANALYST:    search, read, bookmark, export
ADMIN:      all permissions
```

### 6.3 Encriptação

- **Em Trânsito**: TLS 1.3 obrigatório
- **Em Repouso**: Índices podem ser encriptados (AES-256)

### 6.4 Audit Logging

```sql
CREATE TABLE audit_logs (
    id SERIAL PRIMARY KEY,
    timestamp BIGINT NOT NULL,
    user_id VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,
    resource VARCHAR(200) NOT NULL,
    status VARCHAR(20) NOT NULL,
    ip_address VARCHAR(45) NOT NULL
);
```

---

## 7. Performance e Escalabilidade

### 7.1 Cache Multinível

| Nível | Tecnologia | Latência | Capacidade |
|-------|-----------|----------|-----------|
| L1 | In-Memory (ConcurrentHashMap) | < 1ms | 500MB |
| L2 | Redis Cluster | 10-50ms | 1TB+ |
| L3 | Local Disk | 100-500ms | 100GB+ |

### 7.2 Benchmarks Esperados

**Busca Simples (Cache Hit)**
- Latência: 50ms
- Throughput: 1000+ req/s

**Busca Complexa (Disco)**
- Latência: 2-5s
- Throughput: 50-100 req/s

**Download 1GB**
- Com cache: 2s (metadados)
- Sem cache: 800s

### 7.3 Escalabilidade Horizontal

```
Load Balancer
    ├─ Server 1 (8CPU, 32GB)
    ├─ Server 2 (8CPU, 32GB)
    ├─ Server N (8CPU, 32GB)
    └─ Shared Storage (NAS/S3)
```

---

## 8. Plano de Implementação

### 8.1 Timeline (20 semanas)

**Phase 1: Foundation (Semanas 1-3)**
- Setup projeto iped-remote
- RemoteIPEDSourceAdapter
- IPEDRemoteClient
- Testes unitários

**Phase 2: API Expansion (Semanas 4-6)**
- REST endpoints
- DTOs + serialização
- Testes integração
- Swagger/OpenAPI

**Phase 3: Client Implementation (Semanas 7-10)**
- Connection pooling
- Retry logic + circuit breaker
- Cache multinível
- Testes de carga

**Phase 4: UI Integration (Semanas 11-13)**
- Refatorar AppMain
- Remote connection dialog
- Fallback local
- Testes E2E

**Phase 5: Security (Semanas 14-16)**
- JWT + RBAC
- TLS setup
- Audit logging
- Security testing

**Phase 6: Deployment (Semanas 17-19)**
- Docker containerization
- Kubernetes manifests
- Load balancer config
- Runbooks

**Phase 7: Documentation (Semana 20)**
- API documentation
- Operator guide
- Troubleshooting
- Release notes

### 8.2 Recursos

**Equipe**:
- 1x Architect (0.5 FTE)
- 1x Lead Dev (1.0 FTE)
- 2x Backend Dev (1.5 FTE)
- 1x Frontend Dev (1.0 FTE)
- 1x QA (0.5 FTE)
- 1x DevOps (0.5 FTE)

**Total**: 5.5 FTE

**Budget**: ~$363K

---

## 9. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|---------------|--------|-----------|
| Latência inaceitável | Alta | Alto | Cache multinível + compressão |
| Incompatibilidade antigos | Média | Médio | Modo local preservado |
| Segurança inadequada | Média | Crítico | Penetration testing |
| Performance WAN | Alta | Médio | CDN + replicação |
| Gerenciamento sessão | Média | Médio | Redis + JWT |
| Sincronização índices | Baixa | Alto | Rsync + checksum |
| Escalabilidade falha | Baixa | Alto | Load testing |
| API versioning | Baixa | Médio | Versioning (v1, v2) |

---

## 10. Referências

- JWT: https://tools.ietf.org/html/rfc7519
- HTTP/2: https://tools.ietf.org/html/rfc7540
- TLS 1.3: https://tools.ietf.org/html/rfc8446
- Circuit Breaker: https://martinfowler.com/bliki/CircuitBreaker.html
- Cache-Aside: https://docs.microsoft.com/azure/architecture/patterns/cache-aside

---

**Documento finalizado**: 2025-05-25  
**Versão**: 1.0 (Proposta Inicial)
