# ShotGrid Rust SDK: Complete Porting Plan

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Current State Analysis](#current-state-analysis)
3. [Existing Rust Solutions](#existing-rust-solutions)
4. [REST API Analysis](#rest-api-analysis)
5. [Object Model Design](#object-model-design)
6. [Implementation Plan](#implementation-plan)
7. [API Reference](#api-reference)

---

## Executive Summary

This document provides a comprehensive plan for creating a full-featured Rust SDK for Autodesk ShotGrid (Flow Production Tracking), including:

- **Complete port of shotgun_api3 functionality** to Rust
- **Object-oriented entity model** for type-safe ShotGrid operations
- **REST API client** with full CRUD, batch, and schema operations
- **Integration with RMCP** for MCP server capabilities

### Key Findings

| Aspect | Finding |
|--------|---------|
| Existing Rust Crate | `shotgrid-rs` by Laika Studios (limited functionality) |
| Python SDK Methods | 40+ methods in Shotgun class |
| REST API Version | v1.1 (current stable) |
| Authentication | Token-based (access + refresh tokens) |
| Object Model | Possible with trait-based approach + generics |

---

## Current State Analysis

### shotgun_api3 Python SDK Architecture

The official Python SDK (`shotgun_api3`) provides a single `Shotgun` class with all API functionality.

#### Constructor Signature

```python
class Shotgun(
    base_url: str,
    script_name: str = None,
    api_key: str = None,
    convert_datetimes_to_utc: bool = True,
    http_proxy: str = None,
    ensure_ascii: bool = True,
    connect: bool = True,
    ca_certs: str = None,
    login: str = None,
    password: str = None,
    sudo_as_login: str = None,
    session_token: str = None,
    auth_token: str = None
)
```

#### Authentication Methods

| Method | Description |
|--------|-------------|
| `connect()` | Establish connection to server |
| `close()` | Close connection |
| `authenticate_human_user(login, password)` | User-based auth |
| `get_session_token()` | Get session token |
| `set_session_uuid(uuid)` | Set session UUID |

#### CRUD Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `find()` | `(entity_type, filters, fields=None, order=None, filter_operator=None, limit=0, retired_only=False, page=0, include_archived_projects=True, additional_filter_presets=None) -> List[Entity]` | Search entities |
| `find_one()` | `(entity_type, filters, fields=None, order=None, filter_operator=None, retired_only=False, include_archived_projects=True) -> Entity | None` | Find single entity |
| `create()` | `(entity_type, data, return_fields=None) -> Entity` | Create entity |
| `update()` | `(entity_type, entity_id, data, multi_entity_update_mode=None) -> Entity` | Update entity |
| `delete()` | `(entity_type, entity_id) -> bool` | Delete (retire) entity |
| `revive()` | `(entity_type, entity_id) -> bool` | Restore deleted entity |
| `batch()` | `(requests) -> List[Result]` | Batch operations |

#### Advanced Query Methods

| Method | Description |
|--------|-------------|
| `summarize(entity_type, filters, summary_fields, filter_operator=None, grouping=None)` | Aggregate data |
| `text_search(text, entity_types, project_ids=None, limit=None)` | Full-text search |

#### Schema Methods

| Method | Description |
|--------|-------------|
| `schema_entity_read()` | Get all entity types |
| `schema_field_read(entity_type, field_name=None)` | Get field definitions |
| `schema_field_create(entity_type, data_type, display_name, properties=None)` | Create custom field |
| `schema_field_update(entity_type, field_name, properties)` | Update field properties |
| `schema_field_delete(entity_type, field_name)` | Delete custom field |

#### Media Methods

| Method | Description |
|--------|-------------|
| `upload(entity_type, entity_id, path, field_name=None, display_name=None)` | Upload file |
| `upload_thumbnail(entity_type, entity_id, path)` | Upload thumbnail |
| `upload_filmstrip_thumbnail(entity_type, entity_id, path)` | Upload filmstrip |
| `download_attachment(attachment, file_path=None)` | Download attachment |
| `get_attachment_download_url(attachment)` | Get download URL |

#### Social Methods

| Method | Description |
|--------|-------------|
| `follow(user, entity)` | Follow entity |
| `unfollow(user, entity)` | Unfollow entity |
| `followers(entity)` | Get followers |
| `following(user, entity_type=None, project=None)` | Get following |
| `note_thread_read(note_id, entity_fields=None)` | Read note thread |
| `activity_stream_read(entity_type, entity_id, limit=None)` | Read activity |

#### Other Methods

| Method | Description |
|--------|-------------|
| `preferences_read()` | Read user preferences |
| `work_schedule_read(start_date, end_date, project=None, user=None)` | Read work schedule |
| `work_schedule_update(date, working, project=None, user=None, recalculate_field=None)` | Update schedule |
| `update_project_last_accessed(project)` | Update last accessed |
| `share_thumbnail(entities, thumbnail_path=None, filmstrip_thumbnail_path=None, source_entity=None)` | Share thumbnail |

---

## Existing Rust Solutions

### shotgrid-rs (Laika Studios)

**Repository**: https://github.com/LaikaStudios/shotgrid-rs
**Crate**: https://crates.io/crates/shotgrid
**License**: Apache-2.0 / MIT

#### Current State

| Feature | Status |
|---------|--------|
| Authentication (script) | Implemented |
| Search/Find | Implemented |
| Create | Not implemented |
| Update | Not implemented |
| Delete | Not implemented |
| Batch | Not implemented |
| Schema | Not implemented |
| Media/Upload | Not implemented |
| Object Model | Not implemented (generics only) |

#### Architecture

```rust
// Current shotgrid-rs pattern
let client = Client::new(server, Some(script_name), Some(script_key))?;
let session = client.authenticate_script().await?;

// Search with generics (no object model)
let resp: ResourceArrayResponse<Project, PaginationLinks> = session
    .search("Project", &return_fields, &filters::empty())
    .execute()
    .await?;
```

#### Limitations

1. **Limited API coverage** - only authentication and search
2. **No object model** - relies on user-defined structs
3. **No type-safe entity operations** - everything is stringly-typed
4. **No batch operations** - critical for performance
5. **No schema introspection** - cannot query field definitions
6. **Alpha status** - version 0.0.0-alpha on crates.io

---

## REST API Analysis

### Authentication Endpoints

#### Token Request
```
POST /api/v1.1/auth/access_token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id={script_name}&client_secret={api_key}
```

#### Response
```json
{
  "token_type": "Bearer",
  "access_token": "eyJ...",
  "expires_in": 600,
  "refresh_token": "eyJ..."
}
```

#### Token Refresh
```
POST /api/v1.1/auth/access_token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token={refresh_token}
```

### Entity Endpoints

| Operation | Method | Endpoint |
|-----------|--------|----------|
| Search | POST | `/api/v1.1/entity/{entity_type}/_search` |
| Read | GET | `/api/v1.1/entity/{entity_type}/{id}` |
| Create | POST | `/api/v1.1/entity/{entity_type}` |
| Update | PUT | `/api/v1.1/entity/{entity_type}/{id}` |
| Delete | DELETE | `/api/v1.1/entity/{entity_type}/{id}` |
| Revive | POST | `/api/v1.1/entity/{entity_type}/{id}?revive=true` |
| Batch | POST | `/api/v1.1/entity/_batch` |

### Schema Endpoints

| Operation | Method | Endpoint |
|-----------|--------|----------|
| All entities | GET | `/api/v1.1/schema` |
| Entity schema | GET | `/api/v1.1/schema/{entity_type}` |
| Field schema | GET | `/api/v1.1/schema/{entity_type}/fields/{field_name}` |

### Filter Syntax

#### Simple Filter
```json
{
  "filters": [
    ["code", "is", "my_project"],
    ["sg_status", "is", "Active"]
  ]
}
```

#### Complex Filter
```json
{
  "filters": {
    "logical_operator": "or",
    "conditions": [
      ["code", "contains", "test"],
      {
        "logical_operator": "and",
        "conditions": [
          ["sg_status", "is", "Active"],
          ["created_at", "in_last", [7, "DAY"]]
        ]
      }
    ]
  }
}
```

#### Filter Operators

| Operator | Description | Example Value |
|----------|-------------|---------------|
| `is` | Exact match | `"value"` |
| `is_not` | Not equal | `"value"` |
| `contains` | Substring match | `"text"` |
| `not_contains` | Excludes substring | `"text"` |
| `starts_with` | Prefix match | `"prefix"` |
| `ends_with` | Suffix match | `"suffix"` |
| `greater_than` | Greater than | `100` |
| `less_than` | Less than | `100` |
| `between` | Range | `[10, 20]` |
| `in` | In list | `["a", "b", "c"]` |
| `not_in` | Not in list | `["a", "b"]` |
| `in_last` | Time relative | `[7, "DAY"]` |
| `in_next` | Future relative | `[30, "DAY"]` |
| `in_calendar_day` | Today | `0` |
| `in_calendar_week` | This week | `0` |
| `in_calendar_month` | This month | `0` |
| `type_is` | Entity type | `"Asset"` |
| `type_is_not` | Not entity type | `"Shot"` |
| `name_contains` | Name field contains | `"hero"` |
| `name_not_contains` | Name excludes | `"test"` |

---

## Object Model Design

### Core Traits

```rust
/// Base trait for all ShotGrid entities
pub trait Entity: Serialize + DeserializeOwned + Send + Sync {
    /// Entity type name (e.g., "Shot", "Asset")
    const ENTITY_TYPE: &'static str;

    /// Get entity ID
    fn id(&self) -> i32;

    /// Get entity type
    fn entity_type(&self) -> &str {
        Self::ENTITY_TYPE
    }
}

/// Trait for entities that can be created
pub trait Creatable: Entity {
    type CreateInput: Serialize;

    fn into_create_data(input: Self::CreateInput) -> serde_json::Value;
}

/// Trait for entities that can be updated
pub trait Updatable: Entity {
    type UpdateInput: Serialize;

    fn into_update_data(input: Self::UpdateInput) -> serde_json::Value;
}

/// Trait for entities with thumbnails
pub trait HasThumbnail: Entity {
    fn thumbnail_url(&self) -> Option<&str>;
    fn filmstrip_url(&self) -> Option<&str>;
}

/// Trait for linkable entities
pub trait Linkable: Entity {
    fn as_link(&self) -> EntityLink {
        EntityLink {
            entity_type: self.entity_type().to_string(),
            id: self.id(),
            name: None,
        }
    }
}
```

### Entity Reference Types

```rust
/// Generic entity reference for linked fields
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct EntityLink {
    #[serde(rename = "type")]
    pub entity_type: String,
    pub id: i32,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub name: Option<String>,
}

/// Multi-entity field value
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(transparent)]
pub struct MultiEntityField(pub Vec<EntityLink>);

/// Status field with predefined values
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(transparent)]
pub struct StatusField(pub String);

impl StatusField {
    pub const ACTIVE: &'static str = "act";
    pub const WAITING: &'static str = "wtg";
    pub const IN_PROGRESS: &'static str = "ip";
    pub const FINAL: &'static str = "fin";
    pub const ON_HOLD: &'static str = "hld";
    pub const OMITTED: &'static str = "omt";
}
```

### Core Entity Definitions

```rust
/// Project entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Project {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    // Core fields
    pub name: Option<String>,
    pub code: Option<String>,
    pub sg_status: Option<String>,
    pub sg_description: Option<String>,

    // Dates
    pub start_date: Option<NaiveDate>,
    pub end_date: Option<NaiveDate>,
    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,

    // Links
    pub created_by: Option<EntityLink>,
    pub updated_by: Option<EntityLink>,

    // Media
    pub image: Option<String>,

    // Allow extra fields
    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for Project {
    const ENTITY_TYPE: &'static str = "Project";
    fn id(&self) -> i32 { self.id }
}

/// Shot entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Shot {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    // Core fields
    pub code: Option<String>,
    pub description: Option<String>,
    pub sg_status_list: Option<StatusField>,

    // Shot-specific
    pub sg_cut_in: Option<i32>,
    pub sg_cut_out: Option<i32>,
    pub sg_cut_duration: Option<i32>,
    pub sg_head_in: Option<i32>,
    pub sg_tail_out: Option<i32>,
    pub sg_working_duration: Option<i32>,

    // Links
    pub project: Option<EntityLink>,
    pub sg_sequence: Option<EntityLink>,
    pub assets: Option<MultiEntityField>,
    pub tasks: Option<MultiEntityField>,

    // Dates
    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,

    // Media
    pub image: Option<String>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for Shot {
    const ENTITY_TYPE: &'static str = "Shot";
    fn id(&self) -> i32 { self.id }
}

impl HasThumbnail for Shot {
    fn thumbnail_url(&self) -> Option<&str> { self.image.as_deref() }
    fn filmstrip_url(&self) -> Option<&str> { None }
}

/// Asset entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Asset {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    pub code: Option<String>,
    pub description: Option<String>,
    pub sg_status_list: Option<StatusField>,
    pub sg_asset_type: Option<String>,

    pub project: Option<EntityLink>,
    pub tasks: Option<MultiEntityField>,
    pub shots: Option<MultiEntityField>,
    pub parents: Option<MultiEntityField>,
    pub assets: Option<MultiEntityField>, // Child assets

    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,
    pub image: Option<String>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for Asset {
    const ENTITY_TYPE: &'static str = "Asset";
    fn id(&self) -> i32 { self.id }
}

/// Task entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    pub content: Option<String>,
    pub sg_status_list: Option<StatusField>,
    pub step: Option<EntityLink>,

    // Scheduling
    pub start_date: Option<NaiveDate>,
    pub due_date: Option<NaiveDate>,
    pub duration: Option<i32>,
    pub milestone: Option<bool>,

    // Assignments
    pub task_assignees: Option<MultiEntityField>,

    // Links
    pub project: Option<EntityLink>,
    pub entity: Option<EntityLink>, // Parent entity (Shot/Asset)

    // Bidding
    pub bid_est: Option<f32>, // Estimated hours
    pub time_logs_sum: Option<f32>, // Actual hours

    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for Task {
    const ENTITY_TYPE: &'static str = "Task";
    fn id(&self) -> i32 { self.id }
}

/// Version entity (for review)
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Version {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    pub code: Option<String>,
    pub description: Option<String>,
    pub sg_status_list: Option<StatusField>,

    // Version-specific
    pub sg_uploaded_movie: Option<serde_json::Value>,
    pub sg_path_to_frames: Option<String>,
    pub sg_path_to_movie: Option<String>,
    pub frame_count: Option<i32>,
    pub frame_range: Option<String>,
    pub sg_first_frame: Option<i32>,
    pub sg_last_frame: Option<i32>,

    // Links
    pub project: Option<EntityLink>,
    pub entity: Option<EntityLink>, // Shot or Asset
    pub sg_task: Option<EntityLink>,
    pub user: Option<EntityLink>,
    pub playlists: Option<MultiEntityField>,
    pub published_files: Option<MultiEntityField>,

    // Media
    pub image: Option<String>,
    pub filmstrip_image: Option<String>,

    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for Version {
    const ENTITY_TYPE: &'static str = "Version";
    fn id(&self) -> i32 { self.id }
}

impl HasThumbnail for Version {
    fn thumbnail_url(&self) -> Option<&str> { self.image.as_deref() }
    fn filmstrip_url(&self) -> Option<&str> { self.filmstrip_image.as_deref() }
}

/// Published File entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PublishedFile {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    pub code: Option<String>,
    pub description: Option<String>,
    pub name: Option<String>,

    // File info
    pub path: Option<serde_json::Value>, // URL or local path
    pub path_cache: Option<String>,
    pub path_cache_storage: Option<EntityLink>,
    pub published_file_type: Option<EntityLink>,
    pub version_number: Option<i32>,

    // Links
    pub project: Option<EntityLink>,
    pub entity: Option<EntityLink>,
    pub task: Option<EntityLink>,
    pub version: Option<EntityLink>,
    pub created_by: Option<EntityLink>,

    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,
    pub image: Option<String>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for PublishedFile {
    const ENTITY_TYPE: &'static str = "PublishedFile";
    fn id(&self) -> i32 { self.id }
}

/// Note entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Note {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    pub subject: Option<String>,
    pub content: Option<String>,
    pub sg_status_list: Option<StatusField>,

    // Addressing
    pub addressings_to: Option<MultiEntityField>,
    pub addressings_cc: Option<MultiEntityField>,

    // Links
    pub project: Option<EntityLink>,
    pub note_links: Option<MultiEntityField>,
    pub user: Option<EntityLink>,
    pub replies: Option<MultiEntityField>,

    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for Note {
    const ENTITY_TYPE: &'static str = "Note";
    fn id(&self) -> i32 { self.id }
}

/// Human User entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct HumanUser {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    pub name: Option<String>,
    pub login: Option<String>,
    pub email: Option<String>,
    pub sg_status_list: Option<StatusField>,

    pub department: Option<EntityLink>,
    pub groups: Option<MultiEntityField>,
    pub projects: Option<MultiEntityField>,

    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,
    pub image: Option<String>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for HumanUser {
    const ENTITY_TYPE: &'static str = "HumanUser";
    fn id(&self) -> i32 { self.id }
}

/// Playlist entity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Playlist {
    pub id: i32,
    #[serde(rename = "type")]
    pub entity_type: String,

    pub code: Option<String>,
    pub description: Option<String>,
    pub sg_status_list: Option<StatusField>,

    pub versions: Option<MultiEntityField>,
    pub project: Option<EntityLink>,
    pub created_by: Option<EntityLink>,

    pub created_at: Option<DateTime<Utc>>,
    pub updated_at: Option<DateTime<Utc>>,

    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}

impl Entity for Playlist {
    const ENTITY_TYPE: &'static str = "Playlist";
    fn id(&self) -> i32 { self.id }
}
```

### Type-Safe Repository Pattern

```rust
/// Generic repository for entity operations
pub struct Repository<E: Entity> {
    client: Arc<ShotGridClient>,
    _phantom: PhantomData<E>,
}

impl<E: Entity> Repository<E> {
    pub fn new(client: Arc<ShotGridClient>) -> Self {
        Self {
            client,
            _phantom: PhantomData,
        }
    }

    /// Find entities with filters
    pub async fn find(&self) -> QueryBuilder<E> {
        QueryBuilder::new(self.client.clone())
    }

    /// Find single entity by ID
    pub async fn find_one(&self, id: i32) -> Result<Option<E>> {
        self.client.find_one::<E>(E::ENTITY_TYPE, id).await
    }

    /// Get entity by ID (returns error if not found)
    pub async fn get(&self, id: i32) -> Result<E> {
        self.find_one(id).await?.ok_or(Error::NotFound {
            entity_type: E::ENTITY_TYPE.to_string(),
            id,
        })
    }

    /// Delete entity by ID
    pub async fn delete(&self, id: i32) -> Result<bool> {
        self.client.delete(E::ENTITY_TYPE, id).await
    }

    /// Revive deleted entity
    pub async fn revive(&self, id: i32) -> Result<bool> {
        self.client.revive(E::ENTITY_TYPE, id).await
    }
}

impl<E: Entity + Creatable> Repository<E> {
    /// Create new entity
    pub async fn create(&self, input: E::CreateInput) -> Result<E> {
        let data = E::into_create_data(input);
        self.client.create::<E>(E::ENTITY_TYPE, data).await
    }
}

impl<E: Entity + Updatable> Repository<E> {
    /// Update entity
    pub async fn update(&self, id: i32, input: E::UpdateInput) -> Result<E> {
        let data = E::into_update_data(input);
        self.client.update::<E>(E::ENTITY_TYPE, id, data).await
    }
}
```

### Query Builder

```rust
/// Type-safe query builder
pub struct QueryBuilder<E: Entity> {
    client: Arc<ShotGridClient>,
    filters: Vec<Filter>,
    fields: Option<Vec<String>>,
    order: Option<Vec<Order>>,
    limit: Option<u32>,
    page: Option<u32>,
    retired_only: bool,
    include_archived: bool,
    _phantom: PhantomData<E>,
}

impl<E: Entity> QueryBuilder<E> {
    pub fn filter(mut self, field: &str, op: FilterOp, value: impl Into<Value>) -> Self {
        self.filters.push(Filter::new(field, op, value));
        self
    }

    pub fn filter_by_project(self, project_id: i32) -> Self {
        self.filter("project", FilterOp::Is, EntityLink::project(project_id))
    }

    pub fn filter_by_status(self, status: &str) -> Self {
        self.filter("sg_status_list", FilterOp::Is, status)
    }

    pub fn fields(mut self, fields: &[&str]) -> Self {
        self.fields = Some(fields.iter().map(|s| s.to_string()).collect());
        self
    }

    pub fn order_by(mut self, field: &str, direction: OrderDir) -> Self {
        let order = self.order.get_or_insert_with(Vec::new);
        order.push(Order { field: field.to_string(), direction });
        self
    }

    pub fn limit(mut self, limit: u32) -> Self {
        self.limit = Some(limit);
        self
    }

    pub fn page(mut self, page: u32) -> Self {
        self.page = Some(page);
        self
    }

    pub fn include_retired(mut self) -> Self {
        self.retired_only = true;
        self
    }

    pub async fn execute(self) -> Result<Vec<E>> {
        self.client.find::<E>(
            E::ENTITY_TYPE,
            &self.filters,
            self.fields.as_deref(),
            self.order.as_deref(),
            self.limit,
            self.page,
            self.retired_only,
            self.include_archived,
        ).await
    }

    pub async fn first(self) -> Result<Option<E>> {
        let mut results = self.limit(1).execute().await?;
        Ok(results.pop())
    }

    pub async fn count(self) -> Result<u64> {
        self.client.count(E::ENTITY_TYPE, &self.filters).await
    }
}
```

### High-Level Client API

```rust
/// Main ShotGrid client with object model
pub struct ShotGrid {
    client: Arc<ShotGridClient>,

    // Repositories for common entities
    pub projects: Repository<Project>,
    pub shots: Repository<Shot>,
    pub assets: Repository<Asset>,
    pub tasks: Repository<Task>,
    pub versions: Repository<Version>,
    pub published_files: Repository<PublishedFile>,
    pub notes: Repository<Note>,
    pub users: Repository<HumanUser>,
    pub playlists: Repository<Playlist>,
}

impl ShotGrid {
    /// Create client with script credentials
    pub async fn connect(
        base_url: &str,
        script_name: &str,
        api_key: &str,
    ) -> Result<Self> {
        let client = Arc::new(
            ShotGridClient::new(base_url, script_name, api_key)
                .authenticate()
                .await?
        );

        Ok(Self {
            projects: Repository::new(client.clone()),
            shots: Repository::new(client.clone()),
            assets: Repository::new(client.clone()),
            tasks: Repository::new(client.clone()),
            versions: Repository::new(client.clone()),
            published_files: Repository::new(client.clone()),
            notes: Repository::new(client.clone()),
            users: Repository::new(client.clone()),
            playlists: Repository::new(client.clone()),
            client,
        })
    }

    /// Create repository for any entity type
    pub fn repository<E: Entity>(&self) -> Repository<E> {
        Repository::new(self.client.clone())
    }

    /// Raw client access for advanced operations
    pub fn raw(&self) -> &ShotGridClient {
        &self.client
    }

    /// Batch operations
    pub fn batch(&self) -> BatchBuilder {
        BatchBuilder::new(self.client.clone())
    }

    /// Schema operations
    pub async fn schema(&self) -> Result<Schema> {
        self.client.schema().await
    }
}
```

### Usage Examples

```rust
// Connect to ShotGrid
let sg = ShotGrid::connect(
    "https://studio.shotgunstudio.com",
    "my_script",
    "abc123..."
).await?;

// Find active projects
let projects = sg.projects
    .find()
    .filter_by_status("Active")
    .order_by("name", OrderDir::Asc)
    .execute()
    .await?;

// Get specific shot
let shot = sg.shots.get(1234).await?;

// Find shots in project
let shots = sg.shots
    .find()
    .filter_by_project(100)
    .filter("sg_status_list", FilterOp::In, vec!["ip", "wtg"])
    .fields(&["code", "sg_cut_in", "sg_cut_out", "tasks"])
    .order_by("code", OrderDir::Asc)
    .limit(50)
    .execute()
    .await?;

// Create new task
let task = sg.tasks.create(TaskCreate {
    content: "Animation".to_string(),
    project: EntityLink::project(100),
    entity: shot.as_link(),
    task_assignees: vec![EntityLink::user(42)],
    ..Default::default()
}).await?;

// Update task status
let updated = sg.tasks.update(task.id, TaskUpdate {
    sg_status_list: Some(StatusField::IN_PROGRESS.into()),
    ..Default::default()
}).await?;

// Batch operations
let results = sg.batch()
    .create::<Shot>(ShotCreate { code: "shot_010".into(), project: EntityLink::project(100), ..Default::default() })
    .create::<Shot>(ShotCreate { code: "shot_020".into(), project: EntityLink::project(100), ..Default::default() })
    .update::<Task>(task.id, TaskUpdate { sg_status_list: Some("fin".into()), ..Default::default() })
    .execute()
    .await?;

// Custom entity using generics
#[derive(Deserialize)]
struct CustomEntity {
    id: i32,
    #[serde(rename = "type")]
    entity_type: String,
    code: Option<String>,
    // custom fields...
}

impl Entity for CustomEntity {
    const ENTITY_TYPE: &'static str = "CustomEntity01";
    fn id(&self) -> i32 { self.id }
}

let custom_repo = sg.repository::<CustomEntity>();
let entities = custom_repo.find().execute().await?;
```

---

## Implementation Plan

### Phase 1: Core Client (Week 1-2)

#### 1.1 HTTP Client Foundation
- [ ] Async HTTP client with reqwest
- [ ] Connection pooling
- [ ] Retry logic with exponential backoff
- [ ] Rate limiting

#### 1.2 Authentication
- [ ] Token acquisition (`/api/v1.1/auth/access_token`)
- [ ] Token refresh (automatic)
- [ ] Token caching
- [ ] Multiple auth methods (script, user, session)

#### 1.3 Error Handling
- [ ] Custom error types with thiserror
- [ ] HTTP error mapping
- [ ] API error parsing
- [ ] Retry-able error detection

### Phase 2: CRUD Operations (Week 3-4)

#### 2.1 Find Operations
- [ ] `find()` with filters
- [ ] `find_one()` shortcut
- [ ] Pagination support
- [ ] Field selection

#### 2.2 Write Operations
- [ ] `create()` - single entity
- [ ] `update()` - single entity
- [ ] `delete()` - retire entity
- [ ] `revive()` - restore entity

#### 2.3 Batch Operations
- [ ] Batch create
- [ ] Batch update
- [ ] Batch delete
- [ ] Mixed batch

### Phase 3: Filter System (Week 4-5)

#### 3.1 Filter Types
- [ ] Simple filters (is, is_not, contains, etc.)
- [ ] Comparison filters (greater_than, less_than, between)
- [ ] List filters (in, not_in)
- [ ] Time filters (in_last, in_next, in_calendar_*)
- [ ] Entity filters (type_is, name_contains)

#### 3.2 Complex Filters
- [ ] Logical operators (and, or)
- [ ] Nested conditions
- [ ] Filter builder DSL

### Phase 4: Schema & Media (Week 5-6)

#### 4.1 Schema Operations
- [ ] `schema_entity_read()` - all entities
- [ ] `schema_field_read()` - field definitions
- [ ] Schema caching
- [ ] Runtime type validation

#### 4.2 Media Operations
- [ ] File upload
- [ ] Thumbnail upload
- [ ] Attachment download
- [ ] URL generation

### Phase 5: Object Model (Week 6-8)

#### 5.1 Core Entities
- [ ] Project, Shot, Asset
- [ ] Task, Version, PublishedFile
- [ ] Note, HumanUser, Playlist
- [ ] Sequence, Episode

#### 5.2 Repository Pattern
- [ ] Generic Repository<E>
- [ ] QueryBuilder<E>
- [ ] Type-safe operations

#### 5.3 High-Level API
- [ ] ShotGrid client struct
- [ ] Pre-configured repositories
- [ ] Batch builder

### Phase 6: Advanced Features (Week 8-10)

#### 6.1 Social Features
- [ ] Follow/unfollow
- [ ] Activity stream
- [ ] Note threads

#### 6.2 Preferences & Schedule
- [ ] User preferences
- [ ] Work schedule read/update

#### 6.3 Performance
- [ ] Connection pooling
- [ ] Request batching
- [ ] Response caching
- [ ] Async streaming

---

## API Reference

### Crate Structure

```
shotgrid-rs/
├── Cargo.toml
├── src/
│   ├── lib.rs                 # Public API exports
│   ├── client/
│   │   ├── mod.rs
│   │   ├── http.rs            # HTTP transport
│   │   ├── auth.rs            # Authentication
│   │   └── error.rs           # Client errors
│   ├── api/
│   │   ├── mod.rs
│   │   ├── find.rs            # Find operations
│   │   ├── create.rs          # Create operations
│   │   ├── update.rs          # Update operations
│   │   ├── delete.rs          # Delete operations
│   │   ├── batch.rs           # Batch operations
│   │   ├── schema.rs          # Schema operations
│   │   └── media.rs           # Media operations
│   ├── filter/
│   │   ├── mod.rs
│   │   ├── operators.rs       # Filter operators
│   │   └── builder.rs         # Filter builder
│   ├── entities/
│   │   ├── mod.rs
│   │   ├── traits.rs          # Entity traits
│   │   ├── project.rs         # Project entity
│   │   ├── shot.rs            # Shot entity
│   │   ├── asset.rs           # Asset entity
│   │   ├── task.rs            # Task entity
│   │   ├── version.rs         # Version entity
│   │   ├── published_file.rs  # PublishedFile entity
│   │   ├── note.rs            # Note entity
│   │   ├── user.rs            # HumanUser entity
│   │   └── playlist.rs        # Playlist entity
│   ├── repository/
│   │   ├── mod.rs
│   │   ├── generic.rs         # Repository<E>
│   │   └── query.rs           # QueryBuilder<E>
│   └── shotgrid.rs            # High-level ShotGrid client
└── tests/
    ├── integration/
    └── unit/
```

### Dependencies (Cargo.toml)

```toml
[package]
name = "shotgrid"
version = "0.1.0"
edition = "2021"
license = "MIT OR Apache-2.0"
description = "Full-featured Rust SDK for Autodesk ShotGrid (Flow Production Tracking)"
repository = "https://github.com/..."
keywords = ["shotgrid", "vfx", "pipeline", "autodesk", "flow-production-tracking"]
categories = ["api-bindings", "multimedia"]

[features]
default = ["rustls-tls"]
native-tls = ["reqwest/native-tls"]
rustls-tls = ["reqwest/rustls-tls"]
blocking = ["tokio/rt", "tokio/rt-multi-thread"]

[dependencies]
# HTTP
reqwest = { version = "0.12", default-features = false, features = ["json", "gzip"] }
tokio = { version = "1", features = ["sync", "time"] }

# Serialization
serde = { version = "1", features = ["derive"] }
serde_json = "1"

# Types
chrono = { version = "0.4", features = ["serde"] }
url = "2"
uuid = { version = "1", features = ["v4", "serde"] }

# Error handling
thiserror = "2"

# Logging
tracing = "0.1"

# Utilities
parking_lot = "0.12"
async-trait = "0.1"

[dev-dependencies]
tokio = { version = "1", features = ["full", "test-util"] }
tokio-test = "0.4"
mockito = "1"
pretty_assertions = "1"
wiremock = "0.6"
```

---

## References

### Official Documentation
- [ShotGrid Python API Reference](https://developers.shotgridsoftware.com/python-api/reference.html)
- [ShotGrid REST API v1.x](https://developers.shotgridsoftware.com/rest-api/)
- [ShotGrid Developer Portal](https://developers.shotgridsoftware.com/)

### Existing Implementations
- [shotgrid-rs (Laika Studios)](https://github.com/LaikaStudios/shotgrid-rs)
- [shotgrid_api_ruby](https://github.com/shotgunsoftware/shotgrid_api_ruby)
- [shotgun_api3 (Python)](https://github.com/shotgunsoftware/python-api)

### Community Resources
- [ShotGrid Community Forums](https://community.shotgridsoftware.com/)
- [Postman Collection](https://www.postman.com/shotgrid-rest-356288/)

---

*Document Version: 1.0*
*Created: 2025-11-25*
*Branch: dev*
