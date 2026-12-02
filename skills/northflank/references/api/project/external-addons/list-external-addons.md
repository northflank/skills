# List external addons

Source: https://northflank.com/docs/v1/api/project/external-addons/list-external-addons.md

Gets a list of external addons belonging to the project

Required permission: Project > ExternalAddons > General > Read

**Path parameters:**

{object}
- `projectId`: (string) (required) ID of the project

**Query parameters:**

{object}
- `per_page`: (integer) The number of results to display per request. Maximum of 100 results per page.
- `page`: (integer) The page number to access.
- `cursor`: (string) The cursor returned from the previous page of results, used to request the next page. (min length: 24) (max length: 24)
- `resourceType`: (string) Filter by resource type (s3, rds)
- `status`: (string) Filter by status (creating, active, error, deleting, deleted)

**Response body:**

{object} Response object.
- `data`: {object} (required) Result data.
  - `data`: {object} (required)
    - `externalAddons`: [array of] (required) List of external addons {object} External addon object
        - `tags`: [array of] An array of previously defined tags to help identify and group the resource. (string) (pattern: ^[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*$) (min length: 3) (max length: 100)
        - `stageId`: (string) (nullable) (pattern: ^[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*$) (min length: 3) (max length: 100)
        - `environmentId`: (string)
        - `spec`: {object}
          - `resourceType`: (string) (required) (enum: s3, rds, cloudSql, memorystore)
          - `provider`: {object}
            - `aws`: {object}
              - `region`: (string) (required)
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `google`: {object}
              - `project`: (string) (required)
              - `region`: (string)
              - `zone`: (string)
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `cloudflare`: {object}
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `aiven`: {object}
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `backblaze`: {object}
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `azure`: {object}
              - `features`: {object}
              - `resource_provider_registrations`: (string) (enum: none)
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `akamai`: {object}
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `planetscale`: {object}
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `openai`: {object}
              - `organization`: (string) OpenAI organization ID.
              - `project`: (string) OpenAI project ID.
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
            - `anthropic`: {object}
              - `workspace_id`: (string) Workspace for an API key not scoped to one workspace. Omit for workspace-scoped keys. (pattern: ^wrkspc_[0-9A-Za-z]+$)
              - `integrationId`: (string) (required) Integration to use for this job. (pattern: ^((org|team)\/)?[a-zA-Z](-?[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*)?$)
          - `config`: {object} (required)
            - `aws_s3_bucket`: {object}
            - `aws_s3_bucket_acl`: {object}
            - `aws_s3_bucket_versioning`: {object}
            - `aws_s3_bucket_ownership_controls`: {object}
            - `aws_db_parameter_group`: {object}
            - `aws_rds_cluster_parameter_group`: {object}
            - `aws_db_option_group`: {object}
            - `aws_db_instance`: {object}
            - `aws_backup_selection`: {object}
            - `aws_rds_cluster`: {object}
            - `aws_rds_cluster_instance`: {object}
            - `aws_db_subnet_group`: {object}
            - `google_sql_database_instance`: {object}
            - `google_sql_database`: {object}
            - `google_sql_user`: {object}
            - `google_memorystore_instance`: {object}
            - `random_password`: {object}
          - `outputs`: {object}
          - `workloadIdentityId`: (string) (pattern: ^[a-zA-Z0-9]+(-[a-zA-Z0-9]+)*$) (min length: 3) (max length: 100)
        - `description`: (string) (pattern: ^[a-zA-Z0-9.,?\s\\/'"()[\];`%^&*\-_:!]+$) (max length: 200)
        - `name`: (string) (required) (pattern: ^[a-zA-Z0-9]+((-|\s)[a-zA-Z0-9]+)*$) (min length: 3) (max length: 100)
    - `pagination`: {object} (required) Pagination information
      - `page`: (integer) (required) Current page number
      - `perPage`: (integer) (required) Items per page
      - `total`: (integer) (required) Total number of items
- `pagination`: {object} (required) Data about the endpoint pagination.
  - `hasNextPage`: (boolean) (required) Is there another page of results available?
  - `cursor`: (string) The cursor to access the next page of results.
  - `count`: (number) (required) The number of results returned by this request. (format: float)

### API reference

GET /v1/projects/{projectId}/external-addons

GET /v1/teams/{teamId}/projects/{projectId}/external-addons

```curl
curl --header "Content-Type: application/json" \
  --header "Authorization: Bearer NORTHFLANK_API_TOKEN" \
  --request GET \
  "https://api.northflank.com/v1/projects/{projectId}/external-addons?per_page=50&page=1&resourceType=s3&status=active"
```

```python
import requests

url = "https://api.northflank.com/v1/projects/{projectId}/external-addons?per_page=50&page=1&resourceType=s3&status=active"

headers = {"Content-Type": "application/json", "Authorization": "Bearer NORTHFLANK_API_TOKEN"}

response = requests.request("GET", url, headers = headers)

print(response.json())
```

#### Example Response

200 OK: A list of external addons belonging to the project.

```json
{
  "data": {
    "data": {
      "externalAddons": [
        {
          "spec": {
            "provider": {
              "aws": {
                "region": "eu-west-1",
                "integrationId": "string"
              },
              "google": {
                "region": "us-central1",
                "zone": "us-central1-c",
                "project": "string",
                "integrationId": "string"
              }
            },
            "resourceType": "s3",
            "config": {}
          },
          "name": "string"
        }
      ],
      "pagination": {
        "page": 1,
        "perPage": 1,
        "total": 1
      }
    }
  },
  "pagination": {
    "hasNextPage": false,
    "count": 1
  }
}
```

### CLI reference

$ northflank list external-addons

Options:

- `--projectId <projectId>`: ID of the project

- `--per_page <per_page>`: The number of results to display per request. Maximum of 100 results per page.

- `--page <page>`: The page number to access.

- `--cursor <cursor>`: The cursor returned from the previous page of results, used to request the next page.

- `--resourceType <resourceType>`: Filter by resource type (s3, rds)

- `--status <status>`: Filter by status (creating, active, error, deleting, deleted)

- `--verbose `: Verbose output

- `--quiet `: No console output

- `-o --output <format>`: Output formatting - custom-columns only applies for list commands

#### Example Response

 A list of external addons belonging to the project.

```json
{
  "data": {
    "externalAddons": [
      {
        "spec": {
          "provider": {
            "aws": {
              "region": "eu-west-1",
              "integrationId": "string"
            },
            "google": {
              "region": "us-central1",
              "zone": "us-central1-c",
              "project": "string",
              "integrationId": "string"
            }
          },
          "resourceType": "s3",
          "config": {}
        },
        "name": "string"
      }
    ],
    "pagination": {
      "page": 1,
      "perPage": 1,
      "total": 1
    }
  }
}
```

### JavaScript client reference

#### Example request

With an organization token, add `parameters.teamId`. [Organization API access](../../use-the-api.md#organization-api-access).

```javascript
await apiClient.list.externalAddons({
  parameters: {
    "projectId": "default-project"
  },
  options: {
    "per_page": 50,
    "page": 1,
    "resourceType": "s3",
    "status": "active"
  }
});
```

#### Example Response

 A list of external addons belonging to the project.

```json
{
  "data": {
    "data": {
      "externalAddons": [
        {
          "spec": {
            "provider": {
              "aws": {
                "region": "eu-west-1",
                "integrationId": "string"
              },
              "google": {
                "region": "us-central1",
                "zone": "us-central1-c",
                "project": "string",
                "integrationId": "string"
              }
            },
            "resourceType": "s3",
            "config": {}
          },
          "name": "string"
        }
      ],
      "pagination": {
        "page": 1,
        "perPage": 1,
        "total": 1
      }
    }
  },
  "pagination": {
    "hasNextPage": false,
    "count": 1
  },
  "rawResponse": "...",
  "request": "...",
  "error": "..."
}
```

### Python client reference

#### Example request

[Set up the Python client](../../use-the-python-client.md#usage).

With an organization token, add `team_id`. [Organization API access](../../use-the-api.md#organization-api-access).

```python
from northflank import ApiClient

# Reads NORTHFLANK_API_TOKEN or NF_API_TOKEN
client = ApiClient()

response = client.list.external_addons(
    project_id="default-project",
    page=1,
    per_page=50,
    resource_type="s3",
    status="active",
)
print(response.data)
```

#### Example Response

 Example value of response.data:

```json
{
  "data": {
    "externalAddons": [
      {
        "spec": {
          "provider": {
            "aws": {
              "region": "eu-west-1",
              "integrationId": "string"
            },
            "google": {
              "region": "us-central1",
              "zone": "us-central1-c",
              "project": "string",
              "integrationId": "string"
            }
          },
          "resourceType": "s3",
          "config": {}
        },
        "name": "string"
      }
    ],
    "pagination": {
      "page": 1,
      "perPage": 1,
      "total": 1
    }
  }
}
```
