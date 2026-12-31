# drools-rule-app-tool-use-policy
Simple Drools KJAR that evaluates whether an AI model can use a tool based on
risk and context. The rules produce a ToolUseDecision with ALLOW, REVIEW, or DENY.

## Facts
- com.dotcomrow.rules.tooluse.ToolUseRequest
- com.dotcomrow.rules.tooluse.ToolUseDecision

## Build
```
mvn -q -DskipTests package
```

Note: KJAR builds use `org.kie:kie-maven-plugin` and require running Maven under Java 11 (CI uses Temurin 11).

## Workbench import

Argo CD manages one named import Job. Keep the completed Job until a sync
replaces it. A completion TTL deletes desired state and triggers an unnecessary
self-heal import. The publish workflow stamps the Job with the release version
so a new release still triggers a fresh import.

Temporary connection failures and HTTP 408, 429 and 5xx responses back off
from five seconds to one minute for up to two hours. The Job deadline is
135 minutes including scheduling, setup and import. A terminal token error
or exhausted token budget exits with code 42 and fails the Job without
replaying credentials. Other failures retain the Kubernetes retry budget.

Run `bash scripts/test-workbench-token.sh` with kubectl, yq v4 and jq to check
the rendered Job and exercise token recovery offline.

## Settings
Run the generator to list all available import/register settings and their defaults:

```
python scripts/generate-settings-doc.py
```

Outputs:
- `docs/settings.md`
- `manifests/workbench-import-config.full.yaml`
- `manifests/register-container-config.full.yaml`

Leaving `REPO_VERSION`/`VERSION` empty (or `auto`) resolves the version from `pom.xml` and git history.

## Project Placeholders
This repo includes placeholders for Workbench project settings:
- `src/main/resources/META-INF/kie-deployment-descriptor.xml` provides slots for environment entries,
  listeners, custom tasks (work item handlers), and globals.
- `src/main/resources/db/example.sql` is a minimal schema stub for app-owned data.

Git is the only authoring source for these files. Business Central is an
operational inspection surface; Workbench edits are unsupported and discarded
by GitOps reconciliation.

## Yugabyte Database Example
`manifests/vault-yugabyte-tool-use-policy.yaml` provisions an app-owned Yugabyte DB using the same
GitOps job pattern as the Drools system:
- Creates DB `rules_tool_use` (if missing)
- Creates DB role `tool_use_app` (static username)
- Creates/uses a Vault KV secret at `secret/tool-use-policy/db` containing `username` + `password` (static password stored in Vault)
- Writes Vault policy `tool-use-policy-yb-app` granting read access to that KV secret
- Ensures the Vault Kubernetes auth role `drools` includes that policy (merged with existing policies)
- Creates schema/table: `tool_use.tool_use_audit`

No static DB password is stored in Kubernetes for this app.

Runtime expectations:
- KIE Server provides a server-managed datasource at `java:jboss/datasources/ToolUsePolicyDS` wired to the app DB.
- The KJAR itself remains stateless (`NONE` persistence/audit and `PER_REQUEST`
  runtime). The example datasource is application-owned persistence, not KIE
  process or session persistence.
- Optional overrides in this KJAR:
  - `TOOL_USE_POLICY_DB_JNDI` (defaults to `java:jboss/datasources/ToolUsePolicyDS`)
  - `TOOL_USE_POLICY_DB_SCHEMA` (defaults to `tool_use`)

## Publish to GitHub Packages
Update the owner/repo in pom.xml if needed, then configure Maven credentials:

`~/.m2/settings.xml`

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USER</username>
      <password>YOUR_GITHUB_TOKEN</password>
    </server>
  </servers>
</settings>
```

Deploy:

```
mvn deploy
```

CI publish: `.github/workflows/publish.yml` runs on pushes to `main` and `prod`.

## KIE Server call example
Container id: tool-use-policy
Session: tool-use-ksession

### Tool decision
```
POST /kie-server/services/rest/server/containers/tool-use-policy
Content-Type: application/json

{
  "lookup": "tool-use-ksession",
  "commands": [
    {
      "insert": {
        "object": {
          "com.dotcomrow.rules.tooluse.ToolUseRequest": {
            "tool": "refund",
            "userRole": "member",
            "riskScore": 72,
            "amount": 150.0
          }
        },
        "out-identifier": "request"
      }
    },
    { "fire-all-rules": {} },
    {
      "get-objects": {
        "out-identifier": "decisions",
        "object-filter": "com.dotcomrow.rules.tooluse.ToolUseDecision"
      }
    }
  ]
}
```

### DB test (server-managed datasource)
```
POST /kie-server/services/rest/server/containers/tool-use-policy
Content-Type: application/json

{
  "lookup": "tool-use-ksession",
  "commands": [
    {
      "insert": {
        "object": {
          "com.dotcomrow.rules.tooluse.DbTestRequest": {
            "message": "OK"
          }
        },
        "out-identifier": "dbRequest"
      }
    },
    { "fire-all-rules": {} },
    {
      "get-objects": {
        "out-identifier": "dbResults",
        "object-filter": "com.dotcomrow.rules.tooluse.DbTestResult"
      }
    }
  ]
}
```

## License

Original work in this repository is licensed under the
[GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`).
Third-party materials and files with separate license notices retain their own terms.
