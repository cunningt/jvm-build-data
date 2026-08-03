# jvm-build-data

This repository stores source control metadata (SCM info) for JVM artifacts. It is primarily consumed by the [Quarkus Platform BOM Generator](https://github.com/quarkusio/quarkus-platform-bom-generator) build system to locate and check out source code for JVM dependencies.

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
- `legacyRepos` (optional) — list of previous repositories for projects that have moved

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

### Entry with legacy repositories

When a project has moved between repositories (e.g., `spring-data-r2dbc` was absorbed into `spring-data-relational`), use `legacyRepos` to list the previous repositories. The primary `uri` points to the current repository, and each legacy repo entry has its own `type`, `uri`, and optional `tagMapping`:

```yaml
---
type: git
uri: https://github.com/example/repo.git
tagMapping:
  - pattern: "(.+)"
    tag: "v$1"
legacyRepos:
  - type: git
    uri: https://github.com/example/old-repo.git
    tagMapping:
      - pattern: "(.+)"
        tag: "release-$1"
```

This is supported by the [ScmInfo](https://github.com/quarkusio/quarkus-platform-bom-generator/blob/main/domino/build-recipes/src/main/java/io/quarkus/domino/recipes/scm/ScmInfo.java) class in the consumer. The build system will check legacy repositories when a version's tag is not found in the primary repository.

## Group-level entries

When a group ID has no artifact-specific entries, a `scm.yaml` can be placed at the group level. The path follows the same group-to-directory mapping but without the `_artifact/` subdirectory:

```
scm-info/commons-codec/scm.yaml
scm-info/dk/brics/automaton/scm.yaml
```

These serve as defaults for all artifacts in that group.
