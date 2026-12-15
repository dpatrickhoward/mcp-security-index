# MCP registry evidence

null_sentinel. Methodology NS-MCP-INDEX-0.1.

This repository publishes evidence from two reads. Every server named here is **UNRATED**. A row on these pages is not a certification, an attestation, a penetration test, or a compliance determination. UNRATED means the stored evidence is not sufficient for a safety rating. It does not mean a server is safe, unsafe, malicious, or compliant.

The same material is on [index.html](index.html). The 400-row sample is on [scorecard.html](scorecard.html).

## Census

One walk of the official registry, `GET /v0.1/servers?limit=100&version=latest`, finished at `2026-12-15T00:31:10Z`.

| Measure | Value |
| --- | --- |
| Registry build | version 1.8.31, commit `cdab17310b1c5c981d13e89aa48e8a925e8aade1`, build time `2026-12-14T10:58:15Z` |
| Latest rows read | 92,740 across 928 pages |
| Status | active 91,329, deprecated 1,411 |
| `isLatest` | true on all 92,740 rows |
| GitHub-identified | 62,512 |
| Not GitHub-identified | 30,228 |
| Name starts with `io.github.` | 47,662 |
| `repository.source` github | 56,408 |
| Repository host `github.com` | 56,408 |
| GitHub-identified with a package | 31,785 |
| GitHub-identified remote-only | 30,207 |
| Registry metrics gauge at the start of the walk | 64,938 (`mcp_registry_ai_catalog_entries`, mode reader). That gauge is not the latest-row count. |

A latest row is GitHub-identified when the name starts with `io.github.`, or `repository.source` is `github`, or the repository URL host is `github.com` or `www.github.com`. A row can match more than one of those tests.

The sample is 400 GitHub-identified rows drawn by reservoir sampling (Algorithm R), seed `20261214`. Each GitHub-identified row had inclusion probability 400/62512. The table in [scorecard.html](scorecard.html) is sorted by name after the draw. The sample file is [data/sample-github.jsonl](data/sample-github.jsonl). Its SHA-256, including trailing newlines, is `e2cbd6607cb222a8bc0eacc97da03f8f7051775c8da840ce2391dc9bc8bbe01c`. That hash is of the stored lines. It is not a hash of a package, a repository, or the upstream registry document. The census record is [data/pull.json](data/pull.json).

Eight stored extracts were truncated by the field caps (title 300 characters, description 2,000). The visible scorecard cuts titles at 120 characters and descriptions at 180. The line hash covers the stored line.

The registry moderation policy fetched with this walk says the registry does not make guarantees about moderation and that consumers should assume minimal-to-no moderation.

## How the top ten were chosen

Rank is the order on [https://github.com/mcp?page=1](https://github.com/mcp?page=1) at `2026-12-15T00:53:33Z`. That list reported 1,343 servers across 45 pages. Page 1 `stargazer_count` values were strictly descending, and page 2 started lower than page 1 ended. Stars in the table are GitHub repository stars from the GitHub API at that time, not MCP install counts. API star counts differed from the list by at most 10 and did not change the order.

Stars count the whole repository. For MarkItDown, Netdata, OpenSEO, and Skyvern, the GitHub description is the product, so the star count is the product repository.

This ten is not the 400-row sample, not page 1 of the official registry (that page is alphabetical and starts at `ac.compare/air-conditioners`), and not the 62,512 GitHub-identified official rows. A high-star repository that GitHub has not placed on `https://github.com/mcp` is outside this ten. The official list API has no popularity field.

The evidence for each row is [data/top10.json](data/top10.json): the GitHub list fields, a GitHub API repository read, one official-registry GET, and at most three README lines that matched `npx`, `uvx`, `docker run`, `pnpm dlx`, or `bunx`. Each captured line is at most 180 characters. No package was downloaded. No remote MCP endpoint was contacted. `tools/list` was not called. mcp-guard was not run.

## The ten

| Rank | Repository | API stars | Official registry name | Version | Package on the registry record | Remote (text) | License | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [microsoft/markitdown](https://github.com/microsoft/markitdown) | 201917 | HTTP 404 for both names GitHub supplied |  |  |  | MIT | UNRATED |
| 2 | [netdata/netdata](https://github.com/netdata/netdata) | 81913 | [io.github.netdata/mcp-server](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.netdata%2Fmcp-server/versions/2.13.0) | 2.13.0 active | none | `streamable-http https://app.netdata.cloud/api/v1/mcp` | GPL-3.0 | UNRATED |
| 3 | [upstash/context7](https://github.com/upstash/context7) | 66419 | [io.github.upstash/context7](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.upstash%2Fcontext7/versions/4.9.9) | 4.9.9 active | npm `@upstash/context7-mcp` 4.9.9 stdio; mcpb `context7.mcpb` 4.9.9 stdio | `streamable-http https://mcp.context7.com/mcp` | MIT | UNRATED |
| 4 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63656 | [io.github.ChromeDevTools/chrome-devtools-mcp](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.ChromeDevTools%2Fchrome-devtools-mcp/versions/1.16.0) | 1.16.0 active | npm `chrome-devtools-mcp` 1.16.0 stdio |  | BSD-3-Clause | UNRATED |
| 5 | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | 41031 | [io.github.microsoft/playwright-mcp](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.microsoft%2Fplaywright-mcp/versions/0.0.86) | 0.0.86 active | npm `@playwright/mcp` 0.0.86 stdio |  | Apache-2.0 | UNRATED |
| 6 | [github/github-mcp-server](https://github.com/github/github-mcp-server) | 35276 | [io.github.github/github-mcp-server](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.github%2Fgithub-mcp-server/versions/2.3.0) | 2.3.0 active | oci `ghcr.io/github/github-mcp-server:2.3.0` (version field empty) stdio | `streamable-http https://api.githubcopilot.com/mcp/` | MIT | UNRATED |
| 7 | [oraios/serena](https://github.com/oraios/serena) | 32241 | [io.github.oraios/serena](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.oraios%2Fserena/versions/1.5.3) | 1.5.3 active | pypi `serena-agent` 1.5.3 stdio |  | NOASSERTION | UNRATED |
| 8 | [every-app/open-seo](https://github.com/every-app/open-seo) | 30649 | [com.everyapp/openseo](https://registry.modelcontextprotocol.io/v0.1/servers/com.everyapp%2Fopenseo/versions/0.1.27) | 0.1.27 active | none | `streamable-http https://app.openseo.so/mcp` | MIT | UNRATED |
| 9 | [Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern) | 23684 | [io.github.Skyvern-AI/skyvern](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.Skyvern-AI%2Fskyvern/versions/1.0.23) | 1.0.23 active | none | `streamable-http https://api.skyvern.com/mcp/` | AGPL-3.0 | UNRATED |
| 10 | [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server) | 20853 | [com.apify/apify-mcp-server](https://registry.modelcontextprotocol.io/v0.1/servers/com.apify%2Fapify-mcp-server/versions/0.25.0) | 0.25.0 active | none | `streamable-http https://mcp.apify.com/` | MIT | UNRATED |

`NOASSERTION` is the SPDX identifier the GitHub API returned for Serena. None of the ten repositories were archived at the API read. The nine registry hits have `isLatest` true.

## Observations

These are observations about the records above. They are not grades.

1. **MarkItDown is on GitHub's MCP list and absent from the official registry under the names GitHub supplied.** `GET` of `io.github.microsoft/markitdown` and `microsoft/markitdown` both returned HTTP 404, rechecked after the table was built. A registry search for `markitdown` with `version=latest` returned `com.pagespool/markitdown` 1.0.4, `io.github.majiayu000/markitdown-rs` 0.2.1, and `io.github.quickdraw84/markitdown-mcp` 0.1.0. It did not return `io.github.microsoft/markitdown`. The captured README line is `docker run --rm -i markitdown:latest < ~/your-file.pdf > output.md`. That line is a converter invocation. The API star count, 201917, is the MarkItDown project.

2. **Two list rows needed a different official name than GitHub's `full_name` field.** For OpenSEO, `io.github.com.everyapp/openseo` did not resolve. The record that returned HTTP 200 is `com.everyapp/openseo` 0.1.27. For Apify, `io.github.com.apify/apify-mcp-server` did not resolve. The record that returned HTTP 200 is `com.apify/apify-mcp-server` 0.25.0. GitHub's `api_name` field held those working names.

3. **Where a package version field is present, it matches the registry version.** Context7 npm and mcpb are both 4.9.9. `chrome-devtools-mcp` is 1.16.0. `@playwright/mcp` is 0.0.86. `serena-agent` is 1.5.3. The GitHub MCP server OCI identifier is `ghcr.io/github/github-mcp-server:2.3.0`. The tag matches registry version 2.3.0. The package version field on that record is empty. The identifier is a tag, not an image digest.

4. **Four of the nine registry hits list a remote and no package:** Netdata, OpenSEO, Skyvern, and Apify. Context7 and the GitHub MCP server list both a package and a remote.

5. **One captured README line names `@latest` while the registry record names a version.** Playwright's registry package is `@playwright/mcp` 0.0.86. One captured line is `amp mcp add playwright -- npx @playwright/mcp@latest`. Two other captured Playwright lines are only `"command": "npx",`.

6. **The other captured command lines are fragments, not install audits.** Chrome DevTools captured only `"command": "npx",`. Context7 captured `npx ctx7 setup`, which is a different command name from the npm package `@upstash/context7-mcp`. The GitHub MCP server captured `claude mcp add github -e GITHUB_PERSONAL_ACCESS_TOKEN=$GITHUB_PAT -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server` and two continuation lines that begin `docker run -i --rm \`. The captured line has no image tag. The registry identifier includes `:2.3.0`. OpenSEO captured `npx skills add every-app/open-seo --skill simple-issue-description`, which is not an MCP package install. Apify captured a summary line "Local stdio (npx)", `"command": "npx",`, and a sentence that names `npx @apify/actors-mcp-server --help` with no version on that line. The Apify registry record lists no package. Netdata, Serena, and Skyvern had no matching command line in the capture.

7. **Registry `updatedAt` is earlier than the repository `pushedAt` for every hit.** The wide gaps are Serena (`2026-05-26T19:08:05.780271Z` against a push at `2026-12-14T21:40:42Z`) and Skyvern (`2026-03-13T03:08:33.117806Z` against a push at `2026-12-15T00:00:12Z`). No content diff was taken. A timestamp gap is not a finding that the registry record and the repository disagree.

## What this read did not do

Packages were not downloaded. Source was not inspected beyond the short README lines above. Remote MCP endpoints were not contacted. `tools/list` was not called. mcp-guard was not run. No letter grade was assigned. Coverage of the registry is not a safety score.

## Counts other sites display

These are the numbers those pages displayed when read for this repository. They are not recounts, and they are not reconciled with 92,740.

- [mcpwatch](https://www.mcpwatch.io) displayed 90,559 servers graded daily, last run dated 2026-12-14, with grade counts A 85,361, B 5,067, C 69, D 57, F 5.
- [Canopii Trust Index](https://index.canopii.dev/) displayed 93,992 servers listed and 75,193 scored, with grade counts A 19,598, B 28,637, C 3,181, D 19,625, F 4,152, plus 20,419 unverifiable.
- [otter](https://nirberko.github.io/otter/) displayed 81,770 servers, 2,501 danger, 4,258 warn, scanner v1.6.0.
- [MCPgrade](https://mcpgrade.dev) displayed 31,103 servers, with grade counts A 1,697, B 19,538, C 3,427, D 744, F 54, and 5,643 insufficient.
- DevToolHub's article [The MCP Registry, By the Numbers](https://devtoolhub.com/mcp-registry-by-the-numbers/) reports 85,111 unique servers on 7 December 2026, from a `/v0/servers` walk that kept `isLatest`. That is their snapshot, eight days before the census in this repository.

The grade piles on those pages do not match each other. This repository does not copy their scores.

## License

Apache License 2.0. See [LICENSE](LICENSE).
