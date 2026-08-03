---
description: Create or update scm-info entries by researching Maven artifacts. Takes a groupId, groupId:artifactId, or groupId:artifactId:version and finds the git repository and tag mapping.
argument-hint: "[groupId or groupId:artifactId or groupId:artifactId:version]"
allowed-tools: Bash(curl *), Bash(git ls-remote *), Bash(gh *), Bash(mkdir *), WebSearch, WebFetch, Read, Write, Edit
---

# Create scm-info Entry

You are creating or validating an `scm.yaml` entry for a JVM artifact. Follow each step carefully and interact with the user throughout.

## Step 1: Parse the Input

The user provided: `$ARGUMENTS`

Split on `:` to determine the input type:
- **1 part** → groupId only (G)
- **2 parts** → groupId:artifactId (GA)
- **3 parts** → groupId:artifactId:version (GAV)
- **4 parts** → groupId:artifactId:packaging:version — strip the third part (packaging type like `jar`, `pom`, `war`, `bundle`, `aar`) and treat as GAV

Derive these variables:
- `groupId` — the first part (e.g., `org.apache.commons`)
- `artifactId` — the second part if present (e.g., `commons-lang3`)
- `version` — the third part if present, or the fourth part if packaging was stripped (e.g., `3.14.0`)
- `groupPath` — groupId with dots replaced by `/` (e.g., `org/apache/commons`)

## Step 2: Check for Existing Entries

Before doing any discovery, search the `scm-info/` directory for existing entries that already cover this artifact. Check in order from most specific to least specific, and **read every match you find** (not just the first one):

### 2a. Version-level (GAV only)
If version is known, check:
```
scm-info/{groupPath}/_artifact/{artifactId}/_version/{version}/scm.yaml
```

### 2b. Artifact-level (GA or GAV)
If artifactId is known, check:
```
scm-info/{groupPath}/_artifact/{artifactId}/scm.yaml
```

### 2c. Group-level
Check for a group-level entry at the exact groupPath:
```
scm-info/{groupPath}/scm.yaml
```

### 2d. Parent group levels
If no group-level entry was found at the exact groupPath, walk up the path to check parent groups. For example, for groupId `com.fasterxml.jackson.core` (groupPath `com/fasterxml/jackson/core`), also check:
- `scm-info/com/fasterxml/jackson/scm.yaml`
- `scm-info/com/fasterxml/scm.yaml`

Stop walking up as soon as you find one.

### 2e. Report findings

Tell the user what you found:
- "Found an artifact-level entry at `scm-info/com/google/guava/_artifact/failureaccess/scm.yaml`" — then show the full content
- "No artifact-level entry, but found a group-level entry at `scm-info/com/google/guava/scm.yaml`" — then show the full content
- "No existing entry found at any level for this groupId/artifactId"

If multiple levels exist (e.g., both group and artifact), show all of them and note which one takes precedence (most specific wins: version > artifact > group).

**Determine the effective entry** — the most specific match that applies. This is what will be validated in Step 3.

If **no entry was found at any level**, skip Step 3 and proceed directly to Step 4 (Discovery).

## Step 3: Validate the Existing Entry

If an existing entry was found, validate it against the requested GAV.

### 3a. Validate the URI

Run `git ls-remote {uri}` (using the URI from the effective entry) to confirm the repository is still accessible.

- **Accessible**: Report success and continue to 3b.
- **Inaccessible**: Try adding/removing `.git` suffix. If still inaccessible:
  - Tell the user: "The repository URI `{uri}` is no longer accessible."
  - If the entry has `legacyRepos`, note that these are known previous locations and are expected to be inaccessible.
  - Ask the user whether to:
    1. Proceed to discovery (Step 4) to find the current repository
    2. Provide a corrected URI manually
    3. Abort

### 3b. Validate tag resolution (GAV only — skip if no version was provided)

If the effective entry has a `tagMapping`, apply each pattern to the provided version:
- For regex patterns (e.g., `pattern: (.*)` with `tag: v$1`): mentally apply the regex substitution to the version string to determine what the resulting tag would be.
- For literal patterns (e.g., `pattern: 3.14.0` with `tag: some-tag-3.14.0`): check if the version exactly matches the pattern string.
- `$0` refers to the full regex match; `$1`, `$2`, etc. refer to capture groups.

For each pattern that matches, derive the candidate tag name and verify it exists by running:
```
git ls-remote --tags {uri} {candidateTag}
```

If the entry has **no tagMapping**, check whether a tag matching the bare version exists:
```
git ls-remote --tags {uri} {version}
```

**If the tag is NOT found in the primary repo and the entry has `legacyRepos`:**

Before reporting failure, check each legacy repo in order. For each legacy repo, apply its `tagMapping` (or try the bare version if it has none) and verify with `git ls-remote --tags {legacyUri} {candidateTag}`. If the tag is found in a legacy repo, report that:
> "Version `{version}` resolves to tag `{resolvedTag}` in legacy repo `{legacyUri}` (not the primary repo). The entry is valid — the build system checks legacy repos automatically."

This is expected behavior for older versions that predate a repo move.

### 3c. Report the validation result

Based on what you found, report one of these outcomes:

- **All good**: The URI is accessible and (if version was provided) the tag resolves correctly (in the primary repo or a legacy repo).
  > "The existing entry is valid. URI `{uri}` is accessible and version `{version}` resolves to tag `{resolvedTag}`. No changes needed."
  
  Stop here unless the user wants to make changes.

- **URI broken**: The repository is inaccessible. Proceed to Step 4 (Discovery) or ask user for the corrected URI.

- **Tag does not resolve**: The entry exists and the URI is valid, but no tagMapping pattern produces a tag that exists in the repository (or any legacy repos) for this version. Tell the user:
  > "The entry at `{path}` has a valid URI, but the tagMapping does not cover version `{version}`."
  
  Then run `git ls-remote --tags {uri}` and search the output for tags containing the version string. Show matching tags to the user and suggest appropriate tagMapping additions. Proceed to Step 5 to update the entry.

- **Entry exists at group level but this artifact needs different handling**: If only a group-level entry was found and tag validation fails, the artifact may live in a different repo or use a different tag convention. Tell the user:
  > "The group-level entry points to `{uri}`, but version `{version}` of `{artifactId}` does not resolve there. This artifact may need its own artifact-level entry."
  
  Proceed to Step 4 (Discovery) to find the correct repo for this specific artifact.

## Step 4: Discovery (Only If Needed)

**Only reach this step if:**
- No existing entry was found at any level, OR
- The existing entry's URI is broken, OR
- The existing entry doesn't cover this artifact/version and a new or updated entry is needed

### 4a: Try Maven POM SCM metadata (for GA and GAV inputs)

Construct the POM URL and fetch it. Try these Maven repositories in order until you find the POM:

1. **Maven Central**: `https://repo1.maven.org/maven2/{groupPath}/{artifactId}/{version}/{artifactId}-{version}.pom`
2. **JBoss Public**: `https://repository.jboss.org/nexus/content/groups/public/{groupPath}/{artifactId}/{version}/{artifactId}-{version}.pom`
3. **Gradle Plugin Portal**: `https://plugins.gradle.org/m2/{groupPath}/{artifactId}/{version}/{artifactId}-{version}.pom`
4. **Spring Releases**: `https://repo.spring.io/release/{groupPath}/{artifactId}/{version}/{artifactId}-{version}.pom`

If only GA was provided (no version), first query the Maven Central search API to find the latest version:
```
curl -s "https://search.maven.org/solrsearch/select?q=g:{groupId}+AND+a:{artifactId}&rows=1&wt=json"
```
Extract `latestVersion` from the response and use that to construct the POM URL.

If only G was provided, try to find any artifact in the group:
```
curl -s "https://search.maven.org/solrsearch/select?q=g:{groupId}&rows=5&wt=json"
```
Pick one and fetch its POM for SCM info.

From the POM, extract:
- `<scm><connection>` — the SCM connection URL
- `<scm><developerConnection>` — alternative SCM URL
- `<scm><url>` — human-readable URL (often the GitHub page)
- `<scm><tag>` — the git tag for this release (may be `HEAD` or empty)

**Parse the SCM URL:**
- Strip `scm:git:` prefix
- Convert `git@github.com:org/repo.git` to `https://github.com/org/repo`
- Convert `git://` to `https://`
- Prefer the `<url>` field if it points to GitHub/GitLab and the connection URLs are non-git

**CRITICAL — Reject SVN and CVS:**
- If `<connection>` starts with `scm:svn:` or `scm:cvs:`, DO NOT use it
- Tell the user: "The POM's SCM info points to SVN/CVS, falling back to web search"
- Proceed to step 4b

**Security warning for non-standard repos:**
If the POM was found on a repo other than Maven Central, warn the user:
> "This artifact was found on {repo name}, not Maven Central. Please verify this is an expected/trusted source before proceeding."

### 4b: Web search fallback

If the POM had no SCM info, had SVN/CVS info, or for G-only inputs where no POM was fetched, search the web:

Use WebSearch with queries like:
- `"{groupId}" "{artifactId}" github.com` (if artifactId is known)
- `"{groupId}" source code github` (for G-only)
- `"{artifactId}" maven java github repository`

Look for GitHub/GitLab repository links. Evaluate results for relevance — the repo should actually produce artifacts with this groupId.

### 4c: Present findings to the user

Show what you found:
- The candidate git URI
- Where it came from (POM SCM metadata from which repo, or web search)
- The raw SCM fields from the POM if available
- If there was a pre-existing entry that is being replaced, remind the user what the old URI was

**Detect repo moves:** If discovery finds a different repo URI than the existing entry's `uri`, this likely means the project has moved. In this case:
- Tell the user: "The existing entry points to `{oldUri}`, but the current repository appears to be `{newUri}`. This project may have moved repositories."
- Suggest using `legacyRepos` to track both: the new URI becomes the primary `uri`, and the old URI moves to `legacyRepos` (preserving any existing tagMapping it had).
- If the existing entry already has `legacyRepos`, the old primary URI should be added to the existing list.

Ask the user to confirm the URI or provide a different one.

### 4d: Validate the discovered repository

Run `git ls-remote {uri}` to confirm the repository is accessible. If it fails:
- Try adding/removing `.git` suffix
- Tell the user the URL appears invalid and ask for an alternative

### 4e: Determine tag mapping

#### For GAV (version specified):

**Check POM SCM tag:**
If the POM's `<scm><tag>` field had a value other than `HEAD` or empty, note it as a candidate.

**List tags from the repository:**
Run: `git ls-remote --tags {uri}`

Search for tags containing the version string. Show the user matching tags.

**Determine if tagMapping is needed:**

- **Tag exactly matches version** (e.g., tag `3.14.0` for version `3.14.0`): No tagMapping needed. Tell the user.
- **Tag has a consistent prefix/suffix** (e.g., `v3.14.0`, `commons-lang-3.14.0`): Suggest a regex tagMapping. For example, if the tag is `v3.14.0`, suggest:
  ```yaml
  tagMapping:
    - pattern: (.*)
      tag: v$1
  ```
  Show the user the proposed pattern and ask them to confirm.
- **No matching tag found**: Before asking the user, automatically search the commit history to find a commit that corresponds to this version release. This is the last-resort approach when no tags exist.

  **Step 1 — Search commit messages for version references:**
  For GitHub repos (extract `{owner}` and `{repo}` from the URI), use the GitHub API:
  ```
  gh api "repos/{owner}/{repo}/commits" --paginate -q '.[].sha' | head -50
  ```
  Then for each commit (or a reasonable subset), check if the commit message references the version:
  ```
  gh api "repos/{owner}/{repo}/commits/{sha}" -q '.commit.message' 
  ```
  Look for commit messages containing the version string (e.g., `3.0.2`), phrases like "release", "bump version", "prepare release", or "[maven-release-plugin]".

  **Step 2 — Check pom.xml at candidate commits:**
  For any promising commits (or if no commit messages matched, try the most recent commits), check if the pom.xml at that commit has the target version:
  ```
  gh api "repos/{owner}/{repo}/contents/pom.xml?ref={sha}" -q '.content' | base64 -d | grep '<version>'
  ```
  If the pom.xml is in a subdirectory (known from the `path` field or POM structure), adjust the path accordingly.

  The goal is to find the commit where `<version>` in pom.xml matches the target version. If multiple pom.xml files exist, check the one that corresponds to the artifactId being researched.

  **Step 3 — Walk backward to find the version-setting commit:**
  If you find a commit where the pom.xml has the right version, also check its parent to confirm this is where the version was set (or was already set). The best commit to pin is:
  - A release commit (message mentions "release" or "bump")
  - Or the latest commit where pom.xml has the target version before it changed to the next version

  **Step 4 — Report findings:**
  If a commit SHA was found, tell the user:
  > "Found commit `{sha}` where pom.xml version is `{version}`. Commit message: `{message}`. This will be used as a version pin."

  Then create a literal version-to-SHA tagMapping:
  ```yaml
  tagMapping:
    - pattern: {version}
      tag: {commitSHA}
  ```

  If no commit could be found after searching, present the situation to the user:
  > "No git tag or commit matching version {version} was found in {uri}. Options:"
  > 1. Provide a specific commit SHA manually
  > 2. This repo may not produce this artifact — abort and try a different repo
  >
  > "Which approach would you like to try?"

  If the user provides a commit SHA, use it as an exact version pin as shown above.

#### Multiple repositories for the same project

During discovery (or when POM SCM metadata across different versions points to different repos), you may find that a project has moved repositories. Common signals:

- An older version's POM has a different `<scm><url>` than a newer version
- The existing entry's URI works for some versions but not others
- A GitHub repo has a notice like "This repo has been archived" or "Moved to {new-location}"
- Web search reveals a project migration announcement

When this happens:
1. Identify which repo is **current** (the one with the latest releases) — this becomes the primary `uri`
2. The previous repo(s) become `legacyRepos` entries
3. Determine the tag mapping for each repo independently (they may use different tag conventions)
4. Verify that older versions resolve in the legacy repos and newer versions in the primary repo

Present this to the user:
> "This project appears to have moved from `{oldUri}` to `{newUri}`. I recommend creating an entry with `{newUri}` as the primary repo and `{oldUri}` in `legacyRepos`. Older versions (e.g., `{oldVersion}`) resolve in the old repo, and newer versions (e.g., `{newVersion}`) resolve in the new repo."

#### For GA (no version):

Run `git ls-remote --tags {uri}` and show a sample of tags to reveal the naming convention.

If tags are just version numbers (e.g., `1.0`, `1.1`, `2.0`): No tagMapping needed.

If tags follow a pattern (e.g., `commons-lang-1.0`, `LANG_1_0`): Suggest a regex tagMapping and ask the user to confirm.

#### For G (groupId only):

No tag mapping is typically needed. Optionally show tags so the user can assess whether a group-level entry is appropriate or if artifact-level entries are needed.

## Step 5: Write or Update the scm.yaml

### Determine the target file path

- **G-only input**: `scm-info/{groupPath}/scm.yaml`
- **GA or GAV input**: Default to `scm-info/{groupPath}/_artifact/{artifactId}/scm.yaml`
- **But**: If in Step 3 you determined the group-level entry is sufficient and just needs a tagMapping update, update the group-level file instead.
- **Version-level override** (rare): Only use `scm-info/{groupPath}/_artifact/{artifactId}/_version/{version}/scm.yaml` if the user explicitly requests it or if this specific version needs a different URI than the artifact-level entry.

### Determine the action

- **New entry**: No existing file at the target path. Create it.
- **Update existing entry**: A file already exists at the target path. Common updates include:
  - Adding new tagMapping patterns to cover additional versions (append to the existing tagMapping list)
  - Adding a literal version-to-tag or version-to-SHA pin for a specific version
  - Changing the URI (e.g., repo has moved)
  - Adding `legacyRepos` when a project has moved repos — move the old primary `uri` (along with its `type` and `tagMapping`) into the `legacyRepos` list, and set the new repo as the primary `uri`. If the entry already has `legacyRepos`, append the old primary to the existing list rather than replacing it.

### Construct the YAML content

The format is always:

```yaml
---
type: "git"
uri: "{confirmed_uri}"
```

With optional fields as needed:

```yaml
---
type: "git"
uri: "{confirmed_uri}"
tagMapping:
  - pattern: {pattern}
    tag: {tag_template}
path: "{subdirectory}"
legacyRepos:
  - type: "git"
    uri: "{old_uri}"
    tagMapping:
      - pattern: {old_pattern}
        tag: {old_tag_template}
```

Each legacy repo entry has its own `type`, `uri`, and optional `tagMapping`. The build system checks legacy repos when a version's tag is not found in the primary repository, so older versions that predate a repo move will still resolve correctly.

When updating an existing entry to add tagMapping patterns, preserve all existing patterns and append the new ones.

### Write the file

Show the user the complete file content you plan to write and the target path. **Ask the user to confirm before writing.**

Create the directory structure if it doesn't exist:
```
mkdir -p scm-info/{groupPath}/_artifact/{artifactId}/
```
(or `mkdir -p scm-info/{groupPath}/` for G-only)

Write the file.

## Step 6: Verify

After writing, verify the entry:

- If a tagMapping was created or updated, apply the pattern to the version and confirm the resulting tag exists with `git ls-remote --tags {uri} {resultingTag}`
- For exact version pins, confirm the tag or commit SHA exists with `git ls-remote`

Report the result to the user:
- The file path that was created/updated
- The scm.yaml content
- Whether this was a new entry, an update, or a validation that required no changes

## Important Rules

- **NEVER use SVN or CVS URLs** — only git
- **NEVER guess tag patterns** — always verify against actual tags in the repository
- **Always ask the user before writing** — show them what you plan to write and get confirmation
- **Prefer HTTPS URLs** — convert git@, git://, and other schemes to https://
- **Be skeptical of SCM metadata** — POMs sometimes have stale or incorrect SCM info, especially older ones. Cross-reference with web search results when in doubt.
- **Check existing entries first** — the scm-info directory has thousands of entries. Most lookups will find an existing entry that just needs validation, not discovery from scratch.
- **Prefer the least-specific level that works** — if a group-level entry correctly covers an artifact, do not create a redundant artifact-level entry. Only create more-specific entries when the artifact genuinely differs from the group default.
