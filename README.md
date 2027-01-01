# Access Control & Authentication Pull Request Security Benchmarks

[![Secured by Qedix](https://qedix.qohere.ai/badge.svg)](https://qedix.qohere.ai/benchmarks)

Public evaluation summary and real-world open-source disclosure index from **[Qedix by Qohere](https://qedix.qohere.ai/benchmarks)** — measuring precision, clean-PR false positive rate, and real-world CVE recall on **Broken Access Control (OWASP A01)**, **Authentication (OWASP A07)**, **Multi-Tenant Isolation**, and **MCP Server Security**.

> **Canonical Benchmark Report:** [https://qedix.qohere.ai/benchmarks](https://qedix.qohere.ai/benchmarks)  
> **Full 60+ Verified Disclosure Archive:** [https://qedix.qohere.ai/advisories](https://qedix.qohere.ai/advisories)

---

## Headline Benchmark Metrics (`1,477` Real-World GitHub Pull Requests)

Measured across **1,477 real-world GitHub pull requests** spanning **56 OWASP security classes** across multi-language repositories — **zero custom YAML rules**:

| Metric | Score | Definition |
| :--- | :---: | :--- |
| **Production Precision** | **99.7%** | Findings verified verbatim against exact file & line at the PR head commit |
| **Clean-PR False Positives** | **0.77%** | Percentage of clean production PRs receiving a false alert |
| **Real-World CVE Recall** | **72.5%** | Recall on real-world vulnerability-introducing PRs across 56 security classes |
| **Verified 1-Click Fixes** | **98.3%** | Syntax- and symbol-checked 1-click GitHub patch suggestions |

---

## Real-World Multi-Class Proof (`63+` Credited Repos · `58` Published GHSAs & CVEs — Access Control, Auth, RCE, SQLi, SSRF & Crypto)

Every entry below is a publicly patched, maintainer-credited vulnerability discovered on an unseen open-source repository (strictly post-patch & embargo-safe):

| Repository | Security Class | Severity | Advisory Brief |
| :--- | :--- | :---: | :--- |
| **`useplunk/plunk`** | Multi-tenant verified sending domain takeover (mixed-case ownership bypass) | **Critical (CVSS 9.6)** | [GHSA-5572-jgph-jm78](https://qedix.qohere.ai/advisories/ghsa-5572-jgph-jm78) |
| **`CaviraOSS/LongMemory`** | `/mcp` proxy blocklist bypass (`%2e%2e` injecting `x-api-key`) + IPv6 `::` loopback auth bypass | **Critical** | [GHSA-j5px-jgqj-qmv9](https://qedix.qohere.ai/advisories/ghsa-j5px-jgqj-qmv9) |
| **`spring-projects/spring-ai`** | Cross-tenant RAG vector store metadata filter isolation bypass | **Official CVE** | [CVE-2026-123888](https://qedix.qohere.ai/advisories/cve-2026-123888) |
| **`ash-project/ash`** | Field-policy authorization bypasses across atomic updates, bulk actions & struct loading | **3 Official CVEs** | [CVE-2026-155842](https://qedix.qohere.ai/advisories/cve-2026-155842) · [CVE-2026-140865](https://qedix.qohere.ai/advisories/cve-2026-140865) · [CVE-2026-154312](https://qedix.qohere.ai/advisories/cve-2026-154312) |
| **`abpframework/abp`** | SignalR hub methods executing with stale dynamic claims after role removal | **Medium (CVSS 4.2)** | [GHSA-9q4v-wm7w-9vhj](https://qedix.qohere.ai/advisories/ghsa-9q4v-wm7w-9vhj) |
| **`feathersjs/feathers`** | Arbitrary record disclosure via `get(null, query)` in `@feathersjs/knex` | **High** | [GHSA-77c3-x627-mx27](https://qedix.qohere.ai/advisories/ghsa-77c3-x627-mx27) |
| **`onury/accesscontrol`** | RBAC deny-rule & ownership check bypasses in an access-control library | **High (×2)** | [GHSA-q53h-g3h3-fxx9](https://qedix.qohere.ai/advisories/ghsa-q53h-g3h3-fxx9) · [GHSA-w8mq-h2gf-p7g4](https://qedix.qohere.ai/advisories/ghsa-w8mq-h2gf-p7g4) |
| **`CherryHQ/cherry-studio-app`** | Cross-origin MCP header credential exfiltration via `mcp_update_server` | **High** | [GHSA-7h6v-qccr-fq5g](https://qedix.qohere.ai/advisories/ghsa-7h6v-qccr-fq5g) |
| **`TabularisDB/tabularis`** | MCP query plan previews executing SQL prior to user approval | **High (CVSS 8.2)** | [GHSA-jf5c-fgwg-wchf](https://qedix.qohere.ai/advisories/ghsa-jf5c-fgwg-wchf) |
| **`mikro-orm/mikro-orm`** | MongoDB operator keys in `em.upsert()` bypassing `onConflict*` write protections | **High (CVSS 7.1)** | [GHSA-qj3h-jqgv-2g94](https://qedix.qohere.ai/advisories/ghsa-qj3h-jqgv-2g94) |
| **`platformatic/platformatic`** | Missing authorization on GraphQL subscriptions broadcasting deleted row keys cross-tenant | **Medium** | [GHSA-qm87-c3h3-vq79](https://qedix.qohere.ai/advisories/ghsa-qm87-c3h3-vq79) |
| **`chibisafe/chibisafe`** | Delegated admin privilege escalation via missing permission-dominance checks | **Medium** | [GHSA-2h2p-g7g2-q9fm](https://qedix.qohere.ai/advisories/ghsa-2h2p-g7g2-q9fm) |
| **`electerm/electerm`** | RCE & SFTP path traversal via widget `postMessage` origin bypass | **High** | [GHSA-27q5-52mr-9j8c](https://qedix.qohere.ai/advisories/ghsa-27q5-52mr-9j8c) |
| **`yuzutech/kroki`** | Arbitrary JavaScript execution & local file access in diagrams.net under `SECURE` mode | **High (CVSS 7.5)** | [GHSA-f7pc-7m8x-4w8m](https://qedix.qohere.ai/advisories/ghsa-f7pc-7m8x-4w8m) |
| **`langchain4j/langchain4j`** | `OracleDocumentLoader` SQL injection, cross-origin MCP redirect header leak & JSONPath injection | **Medium (4 GHSAs)** | [GHSA-g9px-85h7-m7f6](https://qedix.qohere.ai/advisories/ghsa-g9px-85h7-m7f6) |
| **`epicweb-dev/epic-stack`** | Server-Side Request Forgery (SSRF) & unbounded fetch via client-supplied `imageUrl` | **High** | [GHSA-hccv-j7vm-gx5w](https://qedix.qohere.ai/advisories/ghsa-hccv-j7vm-gx5w) |
| **`debridmediamanager/debrid-media-manager`** | Cross-tenant name hijack & wildcard TLS private key disclosure | **High** | [GHSA-fw83-c38v-68jp](https://qedix.qohere.ai/advisories/ghsa-fw83-c38v-68jp) |
| **`invoicerr-app/invoicerr`** | SSRF via unvalidated Portuguese AT (`pt-at`) reporting channel URL & custom CA | **Medium (CVSS 6.4)** | [GHSA-p59p-vm8p-c367](https://qedix.qohere.ai/advisories/ghsa-p59p-vm8p-c367) |
| **`atinux/nuxt-auth-utils`** | OAuth & WebAuthn authentication bypasses (2 Critical + 1 High) | **Critical (×2)** | [Release v0.6.4](https://github.com/atinux/nuxt-auth-utils/releases/tag/v0.6.4) |

---

## Deep Engineering Field Studies

- **[How Broken Access Control Slips Past SAST: Multi-Tenant, RBAC & Field-Policy Bypasses](https://qedix.qohere.ai/guides/broken-access-control-multi-tenant-rbac-open-source-study)**
- **[Authentication, OAuth & MCP Proxy Bypasses in Modern Pull Requests](https://qedix.qohere.ai/guides/authentication-oauth-mcp-proxy-bypasses-pull-requests)**
- **[Preventing Broken Access Control & IDOR in TypeScript PRs](https://qedix.qohere.ai/guides/broken-access-control-idor-typescript)**
- **[Production-Readiness Security Checks for Pull Requests](https://qedix.qohere.ai/guides/production-readiness-security-checks-pull-requests)**
- **[Injection Security Guide (SQLi, NoSQLi, CMDi, XSS & SSTI)](https://qedix.qohere.ai/guides/injection-security-typescript-nodejs)**
- **[SSRF, Path Traversal & TOCTOU Race Conditions Guide](https://qedix.qohere.ai/guides/ssrf-race-conditions-toctou-typescript)**
- **[Cryptography, TLS & Secrets Guide](https://qedix.qohere.ai/guides/cryptography-tls-secrets-typescript)**
- **[Catch Production Security Issues in GitHub PRs](https://qedix.qohere.ai/guides/production-security-issues-pull-requests)**
- **[Qedix vs. Pattern SAST & AI PR Reviewers (1,477 PR Benchmark)](https://qedix.qohere.ai/guides/qedix-vs-traditional-sast-and-ai-reviewers)**
- **[Low False Positive PR Security Scanner (0.77% Clean-PR FP Rate)](https://qedix.qohere.ai/guides/low-false-positive-pr-security-scanner)**
- **[AI-Generated Code & Coding-Agent PR Security Checks](https://qedix.qohere.ai/guides/ai-generated-code-pr-security-checks)**
- **[Private PR Security Scanning for Public GitHub Repos](https://qedix.qohere.ai/guides/private-security-scanning-public-github-repos)**
- **[Next.js App Router, Server Actions & Prisma PR Security](https://qedix.qohere.ai/guides/nextjs-server-actions-prisma-pr-security)**
- **[C# / .NET, ASP.NET Core & SignalR PR Security Checks](https://qedix.qohere.ai/guides/csharp-dotnet-aspnet-signalr-pr-security)**
- **[PHP, Rust & Elixir Pull Request Security Checks](https://qedix.qohere.ai/guides/php-rust-elixir-pull-request-security)**
- **[GitHub App Permissions & Security Model](https://qedix.qohere.ai/docs/permissions)**

---

## Responsible Disclosure Policy

All advisories listed in this repository were reported privately to upstream maintainers and published only after upstream patches shipped. See [Qedix Responsible Disclosure](https://qedix.qohere.ai/responsible-disclosure).
