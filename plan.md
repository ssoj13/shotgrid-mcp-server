# Plan: Porting ShotGrid MCP Server to Rust using RMCP

## Executive Summary

This document outlines the migration plan for porting the existing Python-based ShotGrid MCP Server to Rust using the RMCP (Rust Model Context Protocol) SDK. The migration aims to achieve better performance, lower memory footprint, and improved type safety.

## Current State Analysis

### Python Project Overview

**Tech Stack:**
- **MCP Framework**: fastmcp
- **ShotGrid Client**: shotgun_api3 (Python SDK)
- **Validation**: Pydantic
- **Async Server**: uvicorn/ASGI
- **Caching**: diskcache_rs
- **CLI**: Click

**Transport Modes:**
1. `stdio` - Local MCP clients (Claude Desktop, Cursor)
2. `http` - HTTP Streamable transport for remote deployments
3. `asgi` - Production ASGI application

**Source Code Structure:**
```
src/shotgrid_mcp_server/
├── __init__.py
├── __main__.py
├── server.py              # MCP server factory (create_server)
├── cli.py                 # CLI entrypoint (stdio/http commands)
├── asgi.py                # ASGI application factory
├── connection_pool.py     # ShotGrid connection management
├── http_context.py        # HTTP header credential extraction
├── api_client.py          # ShotGrid API wrapper with Pydantic
├── api_models.py          # Pydantic request models
├── models.py              # Response/filter models
├── response_models.py     # MCP response structures
├── schema_cache.py        # Schema caching layer
├── schema_loader.py       # Schema loading utilities
├── schema_validator.py    # Field validation
├── schema_resources.py    # MCP resources for schema
├── custom_types.py        # Type definitions
├── data_types.py          # Data type enums
├── constants.py           # Constants
├── exceptions.py          # Custom exceptions
├── error_handler.py       # Error handling
├── filters.py             # Filter utilities
├── logger.py              # Logging setup
├── utils.py               # Utilities
├── mockgun_ext.py         # Testing mock
├── shotgun_args.py        # Connection args
└── tools/
    ├── __init__.py        # Tool registration
    ├── base.py            # Base utilities
    ├── types.py           # Tool types
    ├── helper_types.py    # Helper types
    ├── api_tools.py       # Direct API tools (~30 tools)
    ├── search_tools.py    # Search tools (~10 tools)
    ├── create_tools.py    # Create tools (~3 tools)
    ├── read_tools.py      # Read tools
    ├── update_tools.py    # Update tools
    ├── delete_tools.py    # Delete tools
    ├── thumbnail_tools.py # Thumbnail tools
    ├── note_tools.py      # Note management
    ├── playlist_tools.py  # Playlist management
    ├── vendor_tools.py    # Vendor tools
    ├── utils_date.py      # Date utilities
    └── utils_file.py      # File utilities
```

**Tool Categories (50+ tools total):**
| Category | Tools Count | Examples |
|----------|-------------|----------|
| CRUD | 8 | entity_create, entity_update, entity_delete, batch_operations |
| Search | 10 | search_entities, search_entities_with_related, sg_find, sg_text_search |
| API Direct | 25 | sg_create, sg_update, sg_delete, sg_batch, sg_summarize, sg_revive |
| Thumbnails | 3 | download_thumbnail, upload_thumbnail |
| Notes | 4 | shotgrid_note_create, shotgrid_note_read, shotgrid_note_update |
| Playlists | 3 | create_playlist, find_playlists, add_versions_to_playlist |
| Schema | 3 | sg_schema_entity_read, sg_schema_field_read, schema_get |
| Activity | 5 | sg_activity_stream_read, sg_follow, sg_unfollow, sg_followers |
| Helpers | 5 | project_find_active, user_find_active, entity_find_by_date |

---

## Target Architecture (Rust)

### Technology Stack

| Component | Rust Equivalent |
|-----------|-----------------|
| MCP Framework | [rmcp](https://crates.io/crates/rmcp) v0.9.x |
| HTTP Client | reqwest + tokio |
| Serialization | serde + serde_json |
| Validation | validator crate |
| Async Runtime | tokio |
| CLI | clap |
| Caching | cached or sled |
| Logging | tracing + tracing-subscriber |
| Error Handling | thiserror + anyhow |

### Transport Support (RMCP)
- `transport-io` - stdio transport (feature flag)
- `transport-sse-server` - Server-Sent Events (feature flag)
- Custom HTTP transport via axum/actix-web integration

### Proposed Project Structure

```
shotgrid-mcp-server-rs/
├── Cargo.toml
├── src/
│   ├── main.rs                # CLI entrypoint
│   ├── lib.rs                 # Library exports
│   ├── server/
│   │   ├── mod.rs
│   │   ├── builder.rs         # Server builder
│   │   └── handlers.rs        # MCP handlers
│   ├── shotgrid/
│   │   ├── mod.rs
│   │   ├── client.rs          # REST API client
│   │   ├── auth.rs            # Token authentication
│   │   ├── models.rs          # Entity models
│   │   ├── filters.rs         # Filter builders
│   │   └── error.rs           # ShotGrid errors
│   ├── tools/
│   │   ├── mod.rs             # Tool registry
│   │   ├── crud.rs            # CRUD operations
│   │   ├── search.rs          # Search tools
│   │   ├── api.rs             # Direct API tools
│   │   ├── thumbnails.rs      # Thumbnail tools
│   │   ├── notes.rs           # Note tools
│   │   ├── playlists.rs       # Playlist tools
│   │   └── schema.rs          # Schema tools
│   ├── cache/
│   │   ├── mod.rs
│   │   └── schema.rs          # Schema caching
│   ├── transport/
│   │   ├── mod.rs
│   │   ├── stdio.rs           # Stdio transport
│   │   └── http.rs            # HTTP transport
│   ├── config/
│   │   ├── mod.rs
│   │   └── env.rs             # Environment config
│   └── error.rs               # Error types
├── tests/
│   ├── integration/
│   └── unit/
└── examples/
```

---

## Migration Phases

### Phase 1: Foundation (Weeks 1-2)

**1.1 Project Setup**
- [ ] Create new Cargo workspace
- [ ] Configure Cargo.toml with dependencies
- [ ] Set up CI/CD (GitHub Actions)
- [ ] Configure linting (clippy) and formatting (rustfmt)

**1.2 ShotGrid REST API Client**
- [ ] Implement authentication (token-based)
  - Access token acquisition
  - Token refresh logic
  - Token caching
- [ ] Implement core API methods:
  - `find()` - Entity search
  - `find_one()` - Single entity lookup
  - `create()` - Entity creation
  - `update()` - Entity update
  - `delete()` - Entity deletion (retire)
  - `revive()` - Entity restoration
  - `batch()` - Batch operations
- [ ] Implement error handling
- [ ] Add connection pooling (reqwest connection pool)

**1.3 Core Data Types**
- [ ] Define entity type enums (Shot, Asset, Task, etc.)
- [ ] Define filter models with serde
- [ ] Define response models
- [ ] Implement serialization/deserialization

### Phase 2: MCP Server Core (Weeks 3-4)

**2.1 RMCP Integration**
- [ ] Implement ServerHandler trait
- [ ] Set up tool registration using `#[tool]` macros
- [ ] Configure stdio transport
- [ ] Implement tool metadata (descriptions, parameters)

**2.2 Core CRUD Tools**
- [ ] `entity_create` - Create entity
- [ ] `entity_update` - Update entity
- [ ] `entity_delete` - Delete entity
- [ ] `batch_entity_create` - Batch create
- [ ] `batch_operations` - Mixed batch ops

**2.3 Search Tools**
- [ ] `search_entities` - Basic search
- [ ] `search_entities_with_related` - Field hopping
- [ ] `entity_find_one` - Single entity
- [ ] `sg_search_advanced` - Time-based filters

### Phase 3: Extended Tools (Weeks 5-6)

**3.1 Direct API Tools**
- [ ] `sg_find`, `sg_find_one`
- [ ] `sg_create`, `sg_update`, `sg_delete`
- [ ] `sg_batch`, `sg_revive`
- [ ] `sg_summarize`, `sg_text_search`
- [ ] `sg_schema_entity_read`, `sg_schema_field_read`
- [ ] `sg_upload`, `sg_download_attachment`
- [ ] `sg_activity_stream_read`
- [ ] `sg_follow`, `sg_unfollow`, `sg_followers`, `sg_following`
- [ ] `sg_note_thread_read`
- [ ] `sg_preferences_read`

**3.2 Domain-Specific Tools**
- [ ] Note tools: create, read, update
- [ ] Playlist tools: create, find, add_versions
- [ ] Thumbnail tools: download, upload
- [ ] Vendor tools: find_users, find_versions

**3.3 Helper Tools**
- [ ] `project_find_active`
- [ ] `user_find_active`
- [ ] `entity_find_by_date`

### Phase 4: Transport & Deployment (Weeks 7-8)

**4.1 HTTP Transport**
- [ ] Implement HTTP transport using axum
- [ ] Add header-based credential extraction
- [ ] Multi-site support
- [ ] CORS middleware

**4.2 Schema Caching**
- [ ] Implement schema cache with TTL
- [ ] Preload common entity schemas
- [ ] Cache invalidation

**4.3 CLI**
- [ ] `stdio` command
- [ ] `http` command with host/port options
- [ ] Environment variable handling

**4.4 Docker**
- [ ] Multi-stage Dockerfile
- [ ] Docker Compose configuration
- [ ] Health checks

### Phase 5: Testing & Documentation (Weeks 9-10)

**5.1 Testing**
- [ ] Unit tests for all modules
- [ ] Integration tests with mock ShotGrid
- [ ] End-to-end MCP protocol tests
- [ ] Performance benchmarks

**5.2 Documentation**
- [ ] API documentation (rustdoc)
- [ ] README updates
- [ ] Migration guide from Python
- [ ] Example configurations

**5.3 Release**
- [ ] Version 1.0.0 release
- [ ] Publish to crates.io
- [ ] GitHub release with binaries

---

## Technical Details

### ShotGrid REST API Client

Since there is no official Rust SDK for ShotGrid, we need to implement a client using the REST API.

**Authentication Flow:**
```rust
// Token-based authentication
pub struct ShotGridAuth {
    base_url: String,
    script_name: String,
    api_key: String,
    access_token: Option<String>,
    refresh_token: Option<String>,
    token_expires_at: Option<DateTime<Utc>>,
}

impl ShotGridAuth {
    pub async fn authenticate(&mut self) -> Result<String> {
        // POST to /api/v1/auth/access_token
        // Returns access_token (10 min TTL) and refresh_token
    }

    pub async fn refresh(&mut self) -> Result<String> {
        // POST to /api/v1/auth/access_token with refresh_token
    }
}
```

**API Client:**
```rust
pub struct ShotGridClient {
    http_client: reqwest::Client,
    auth: Arc<RwLock<ShotGridAuth>>,
    base_url: String,
}

impl ShotGridClient {
    pub async fn find<T: DeserializeOwned>(
        &self,
        entity_type: &str,
        filters: &[Filter],
        fields: Option<&[&str]>,
        order: Option<&[Order]>,
        limit: Option<u32>,
    ) -> Result<Vec<T>> {
        // POST to /api/v1/entity/{entity_type}/_search
    }

    pub async fn create(
        &self,
        entity_type: &str,
        data: &serde_json::Value,
    ) -> Result<Entity> {
        // POST to /api/v1/entity/{entity_type}
    }

    // ... other methods
}
```

### RMCP Tool Registration

Using RMCP macros for tool registration:

```rust
use rmcp::{tool, ServerHandler, ToolBox};

#[derive(ToolBox)]
pub struct ShotGridToolBox {
    client: Arc<ShotGridClient>,
}

#[tool(tool_box)]
impl ShotGridToolBox {
    /// Create a single entity in ShotGrid
    #[tool(description = "Create a single entity in ShotGrid")]
    pub async fn entity_create(
        &self,
        #[tool(param, description = "Type of entity to create")]
        entity_type: String,
        #[tool(param, description = "Entity data")]
        data: serde_json::Value,
    ) -> Result<serde_json::Value> {
        self.client.create(&entity_type, &data).await
    }

    /// Search for entities in ShotGrid
    #[tool(description = "Search for entities with filters")]
    pub async fn search_entities(
        &self,
        #[tool(aggr)]
        request: SearchEntitiesRequest,
    ) -> Result<SearchResult> {
        self.client.find(
            &request.entity_type,
            &request.filters,
            request.fields.as_deref(),
            request.order.as_deref(),
            request.limit,
        ).await
    }
}
```

### Filter System

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Filter {
    pub field: String,
    pub operator: FilterOperator,
    pub value: serde_json::Value,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum FilterOperator {
    Is,
    IsNot,
    Contains,
    NotContains,
    StartsWith,
    EndsWith,
    GreaterThan,
    LessThan,
    Between,
    InLast,
    InNext,
    In,
    NotIn,
    // ... etc
}

impl Filter {
    pub fn to_api_format(&self) -> Vec<serde_json::Value> {
        vec![
            serde_json::json!(self.field),
            serde_json::json!(self.operator),
            self.value.clone(),
        ]
    }
}
```

### Transport Configuration

**Stdio Transport:**
```rust
use rmcp::transport::TokioStdio;

async fn run_stdio() -> Result<()> {
    let server = create_server().await?;
    let transport = TokioStdio::new();
    server.serve(transport).await?;
    Ok(())
}
```

**HTTP Transport (with axum):**
```rust
use axum::{Router, routing::post};
use rmcp_axum::McpRouter;

async fn run_http(host: &str, port: u16) -> Result<()> {
    let server = create_server().await?;

    let app = Router::new()
        .route("/mcp", post(mcp_handler))
        .with_state(server);

    let addr = format!("{}:{}", host, port);
    axum::Server::bind(&addr.parse()?)
        .serve(app.into_make_service())
        .await?;

    Ok(())
}
```

---

## Dependencies (Cargo.toml)

```toml
[package]
name = "shotgrid-mcp-server"
version = "0.1.0"
edition = "2021"

[dependencies]
# MCP
rmcp = { version = "0.9", features = ["transport-io", "transport-sse-server"] }

# Async runtime
tokio = { version = "1", features = ["full"] }

# HTTP client
reqwest = { version = "0.12", features = ["json", "rustls-tls"] }

# Serialization
serde = { version = "1", features = ["derive"] }
serde_json = "1"

# CLI
clap = { version = "4", features = ["derive"] }

# Logging
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }

# Error handling
thiserror = "1"
anyhow = "1"

# Time
chrono = { version = "0.4", features = ["serde"] }

# Caching
cached = "0.52"

# Config
dotenvy = "0.15"

# HTTP server (for HTTP transport)
axum = "0.7"
tower = "0.4"
tower-http = { version = "0.5", features = ["cors"] }

[dev-dependencies]
tokio-test = "0.4"
mockito = "1"
```

---

## Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| No official Rust ShotGrid SDK | High | Implement REST API client from scratch |
| REST API differences from Python SDK | Medium | Thorough API documentation review |
| RMCP is relatively new | Medium | Pin specific version, contribute fixes upstream |
| Complex filter system | Medium | Comprehensive testing, type-safe builders |
| Performance regression | Low | Benchmark against Python version |
| Docker image size | Low | Multi-stage builds, musl target |

---

## Success Criteria

1. **Feature Parity**: All 50+ tools ported with identical functionality
2. **Performance**: 2x faster response times for typical operations
3. **Memory**: 50% lower memory footprint
4. **Binary Size**: Single static binary < 20MB
5. **Compatibility**: Works with all existing MCP clients
6. **Documentation**: Complete rustdoc + migration guide

---

## Timeline Summary

| Phase | Duration | Deliverables |
|-------|----------|--------------|
| Phase 1: Foundation | 2 weeks | ShotGrid client, core types |
| Phase 2: MCP Core | 2 weeks | Server, CRUD tools, search |
| Phase 3: Extended Tools | 2 weeks | All remaining tools |
| Phase 4: Transport | 2 weeks | HTTP, caching, CLI, Docker |
| Phase 5: Testing | 2 weeks | Tests, docs, release |
| **Total** | **10 weeks** | **v1.0.0 Release** |

---

## References

- [RMCP Crate](https://crates.io/crates/rmcp) - Rust MCP SDK
- [RMCP GitHub](https://github.com/4t145/rmcp) - Source code and examples
- [Model Context Protocol Spec](https://spec.modelcontextprotocol.io/) - Official MCP specification
- [ShotGrid REST API](https://developers.shotgridsoftware.com/rest-api/) - Flow Production Tracking REST API
- [ShotGrid Developer Portal](https://help.autodesk.com/view/SGDEV/ENU/) - Official documentation

---

*Document Version: 1.0*
*Created: 2025-11-25*
*Branch: dev*
