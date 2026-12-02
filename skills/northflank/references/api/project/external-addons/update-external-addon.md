# Update external addon

Source: https://northflank.com/docs/v1/api/project/external-addons/update-external-addon.md

Updates configuration for an external addon

Required permission: Project > ExternalAddons > General > Update

**Path parameters:**

{object}
- `projectId`: (string) (required) ID of the project
- `externalAddonId`: (string) (required) ID of the external addon

**Request body:**

{object} Request body for updating an external addon
- `description`: (string) (pattern: ^[a-zA-Z0-9.,?\s\\/'"()[\];`%^&*\-_:!]+$) (max length: 200)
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

**Response body:**

{object} Response object.
- `data`: {object} (required) Result data.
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

### API reference

PATCH /v1/projects/{projectId}/external-addons/{externalAddonId}

PATCH /v1/teams/{teamId}/projects/{projectId}/external-addons/{externalAddonId}

#### Example request

Request body

```curl
curl --header "Content-Type: application/json" \
  --header "Authorization: Bearer NORTHFLANK_API_TOKEN" \
  --request PATCH \
  --data '{"spec":{"provider":{"aws":{"region":"eu-west-1","integrationId":"string"},"google":{"region":"us-central1","zone":"us-central1-c","project":"string","integrationId":"string"}},"resourceType":"s3","config":{}}}' \
  "https://api.northflank.com/v1/projects/{projectId}/external-addons/{externalAddonId}"
```

```javascript
const payload = {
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
  }
}

const response = await fetch('https://api.northflank.com/v1/projects/{projectId}/external-addons/{externalAddonId}', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${NORTHFLANK_API_TOKEN}`
  },
  body: JSON.stringify(payload)
})

const json = await response.json()
console.log(json)
```

```python
import requests

url = "https://api.northflank.com/v1/projects/{projectId}/external-addons/{externalAddonId}"

payload = "{\"spec\":{\"provider\":{\"aws\":{\"region\":\"eu-west-1\",\"integrationId\":\"string\"},\"google\":{\"region\":\"us-central1\",\"zone\":\"us-central1-c\",\"project\":\"string\",\"integrationId\":\"string\"}},\"resourceType\":\"s3\",\"config\":{}}}".encode("utf-8")
headers = {"Content-Type": "application/json", "Authorization": "Bearer NORTHFLANK_API_TOKEN"}

response = requests.request("PATCH", url, headers = headers, data = payload)

print(response.json())
```

```go
package main

import (
  "bytes"
  "fmt"
  "io/ioutil"
  "net/http"
)

func main() {
  url := "https://api.northflank.com/v1/projects/{projectId}/external-addons/{externalAddonId}"

  var jsonStr = []byte("{\"spec\":{\"provider\":{\"aws\":{\"region\":\"eu-west-1\",\"integrationId\":\"string\"},\"google\":{\"region\":\"us-central1\",\"zone\":\"us-central1-c\",\"project\":\"string\",\"integrationId\":\"string\"}},\"resourceType\":\"s3\",\"config\":{}}}")
  req, err := http.NewRequest("PATCH", url, bytes.NewBuffer(jsonStr))
  req.Header.Set("Content-Type", "application/json")
  req.Header.Set("Authorization", "Bearer NORTHFLANK_API_TOKEN")

  client := &http.Client{}
  resp, err := client.Do(req)
  if err != nil {
    panic(err)
  }
  defer resp.Body.Close()

  fmt.Println("Response status:", resp.Status)
  fmt.Println("Response headers:", resp.Header)
  body, _ := ioutil.ReadAll(resp.Body)
  fmt.Println("Response body:", string(body))
}
```

#### Example Response

200 OK: Details about the updated external addon.

```json
{
  "data": {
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
}
```

### CLI reference

$ northflank update external-addon

Options:

- `--projectId <projectId>`: ID of the project

- `--externalAddonId <externalAddonId>`: ID of the external addon

- `-f --file <file>`: Path to a JSON/YAML resource definition file

- `-i --input <definition>`: JSON/YAML resource definition string (takes precedence over --file)

- `--verbose `: Verbose output

- `--quiet `: No console output

- `-o --output <format>`: Output formatting

```json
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
  }
}
```

#### Example Response

 Details about the updated external addon.

```json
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
```

### JavaScript client reference

#### Example request

With an organization token, add `parameters.teamId`. [Organization API access](../../use-the-api.md#organization-api-access).

```javascript
await apiClient.update.externalAddon({
  parameters: {
    "projectId": "default-project",
    "externalAddonId": "my-s3-bucket"
  },
  data: {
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
    }
  }
});
```

#### Example Response

 Details about the updated external addon.

```json
{
  "data": {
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

response = client.update.external_addon(
    external_addon_id="my-s3-bucket",
    project_id="default-project",
    data={
        "spec": {
            "provider": {
                "aws": {
                    "region": "eu-west-1",
                    "integrationId": "string",
                },
                "google": {
                    "region": "us-central1",
                    "zone": "us-central1-c",
                    "project": "string",
                    "integrationId": "string",
                },
            },
            "resourceType": "s3",
            "config": {},
        },
    },
)
print(response.data)
```

#### Example Response

 Example value of response.data:

```json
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
```
