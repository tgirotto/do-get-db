# Digital Ocean Get Database

Retrieves information about an existing database from Digital Ocean using the Digital Ocean API.

## Usage

The action expects a JSON object with the database configuration as input:

```json
{
  "api_token": "your-digital-ocean-api-token",
  "database_id": "database-uuid"
}
```

### Required Parameters

- `api_token`: Digital Ocean API token (required)
- `database_id`: UUID of the database to retrieve (required)

## Output

The action outputs a `DigitalOceanDatabase` object containing all information about the retrieved database.

Example output:
```json
{
  "id": "database-uuid",
  "name": "my-database",
  "engine": "pg",
  "version": "15",
  "region": "nyc3",
  "size": "db-s-1vcpu-1gb",
  "status": "online",
  "created_at": "2024-01-01T00:00:00Z",
  "connection": {
    "uri": "postgresql://...",
    "database": "defaultdb",
    "host": "...",
    "port": 25060,
    "user": "doadmin",
    "password": "...",
    "ssl": true
  },
  "private_connection": {
    "uri": "postgresql://...",
    "database": "defaultdb",
    "host": "...",
    "port": 25060,
    "user": "doadmin",
    "password": "...",
    "ssl": true
  },
  "users": [...],
  "db_names": [...],
  "autoscale": {...},
  "maintenance_window": {...},
  "private_network_uuid": "network-uuid",
  "project_id": "project-uuid",
  "semantic_version": "15.1.0",
  "tags": ["production", "database"]
}
```

### Output Fields

- `id`: Unique identifier for the database
- `name`: Name of the database
- `engine`: Database engine (e.g., "pg", "mysql", "redis", "mongodb")
- `version`: Version of the database engine
- `region`: Region where the database is located
- `size`: Size slug of the database (e.g., "db-s-1vcpu-1gb")
- `status`: Current status of the database (e.g., "online", "creating", "resizing")
- `created_at`: ISO 8601 timestamp of when the database was created
- `connection`: Public connection details object
- `private_connection`: Private connection details object
- `users`: Array of database users
- `db_names`: Array of database names
- `autoscale`: Autoscale configuration object
- `maintenance_window`: Maintenance window configuration object
- `private_network_uuid`: UUID of the private network (if applicable)
- `project_id`: UUID of the project the database belongs to
- `semantic_version`: Semantic version of the database engine
- `tags`: Array of tags associated with the database

## Features

- ✅ Retrieves complete database information from Digital Ocean API
- ✅ Returns all database metadata including connection details
- ✅ Supports all database engines (PostgreSQL, MySQL, Redis, MongoDB)
- ✅ Returns both public and private connection information
- ✅ Includes user and database name information
- ✅ Returns maintenance window and autoscale configuration

