# jvm-build-data

This repository stores source control metadata (SCM info) for JVM artifacts. It is primarily consumed by a build system to locate and check out source code for JVM dependencies. It may also be used by security or SBOM tooling in the future.

## Repository structure

SCM info is organized by Maven coordinates, with the group ID mapped to a directory path and artifact IDs under an `_artifact/` subdirectory:

```
scm-info/{group-id-as-path}/_artifact/{artifact-id}/scm.yaml
```

For example, `org.springframework.data:spring-data-redis` maps to:

```
scm-info/org/springframework/data/_artifact/spring-data-redis/scm.yaml
```

A `scm.yaml` at the group level (without `_artifact/`) serves as the default for all artifacts in that group that don't have their own entry.

## scm.yaml format

Each `scm.yaml` file contains:

- `type` — the SCM type (typically `"git"`)
- `uri` — the repository URL
- `tagMapping` (optional) — maps artifact versions to git tags when the tag format doesn't match the version string exactly

### Simple entry (no tag mapping needed):

```yaml
---
type: "git"
uri: "https://github.com/spring-projects/spring-data-redis"
```

### Entry with tag mapping (regex pattern):

```yaml
---
type: "git"
uri: "https://github.com/couchbase/couchbase-jvm-clients"
tagMapping:
  - pattern: (\d+)\.(\d+)\.(\d+)
    tag: java-client-$1.$2.$3
```

Tag mapping patterns use regex capture groups. For example, the above maps version `3.2.6` to git tag `java-client-3.2.6`. Only add `tagMapping` when the git tag format differs from the Maven version string.

### Entry with tag mapping (exact version pin):

Tag mappings can also pin a specific version to a different tag name or a commit hash:

```yaml
---
type: "git"
uri: "https://github.com/apache/commons-codec.git"
tagMapping:
  - pattern: 1.6
    tag: 1_6
```

```yaml
---
type: "git"
uri: "https://github.com/netplex/json-smart-v2"
tagMapping:
  - pattern: 2.3
    tag: 64d8a2f4efa338749203f085961bc5ee3b63a02f
```

The `tag` field can be a git tag name or a commit SHA. Use exact version pins when a specific version has a non-standard tag or no tag at all.

### Group-level entries

When a group ID has no artifact-specific entries, a `scm.yaml` can be placed at the group level. The path follows the same group-to-directory mapping but without the `_artifact/` subdirectory:

```
scm-info/commons-codec/scm.yaml
scm-info/dk/brics/automaton/scm.yaml
```

These serve as defaults for all artifacts in that group.

### URI suffix convention

Some URIs include a `.git` suffix (e.g., `https://github.com/apache/commons-codec.git`) and others do not. There is no strict convention — either form works. Be consistent with what the user provides.

## Common tasks

- **Adding a new entry:** Create the directory structure and `scm.yaml` file following the format above.
- **Looking up an entry:** Navigate to `scm-info/{group-id-as-path}/_artifact/{artifact-id}/scm.yaml`. If no artifact-specific entry exists, check for a group-level default at `scm-info/{group-id-as-path}/scm.yaml`.
- **Bulk operations:** When adding or updating many entries, verify URLs and tag patterns against the actual repositories.

## Rules

- **Never delete existing entries** without explicit confirmation from the user.
- **Never guess tag patterns.** Only add `tagMapping` when the user provides the pattern or it has been verified against actual tags in the repository.
- **Verify when possible.** When adding entries, check that the repository URL is valid. When adding tag mappings, verify the pattern matches actual tags in the repo.

## Open issues

### Multiple URI support ([#5](https://github.com/project-ncl/jvm-build-data/issues/5))

The current format supports a single `uri` per entry. This is a problem when:

- A project moves repositories (e.g., `spring-data-r2dbc` was absorbed into `spring-data-relational`)
- Multiple repositories represent the same groupId

In these cases, older versions live in one repo and newer versions in another, but only one can be tracked today.

The proposed solution is to extend the format so that `uri` can also be a map keyed by URL, with `tagMapping` as a child of each URI:

```yaml
---
type: "git"
uri:
  "https://github.com/spring-projects/spring-data-r2dbc":
    tagMapping:
      - pattern: 1\.(\d+)\.(\d+)
        tag: v1.$1.$2
  "https://github.com/spring-projects/spring-data-relational":
    tagMapping:
      - pattern: 3\.(\d+)\.(\d+)
        tag: v3.$1.$2
```

The simple single-URI format would remain unchanged and fully supported. This design is not yet finalized — the consumer (build system) would need to be updated to handle both formats.
