---
parent: Decisions
nav_order: 116
status: accepted
date: 12026-12-06
decision-makers: Yunseo Kim
---

# Auto-merge Eligible Minor and Patch Dependabot Version Updates with Trust-Base Exclusions

## Context and Problem Statement

The repository uses Dependabot for routine dependency maintenance. Version updates are scheduled
weekly and subject to a cooldown before adoption. Named, pattern-based dependency groups include
only minor and patch updates; ungrouped updates, including major updates, can still open pull
requests. Until now the maintainer has manually reviewed, approved, and merged every Dependabot pull
request. In practice, dependency-only minor and patch updates outside the signing trust base have
not required rejection or modification.

That manual gate has two costs. It consumes maintainer attention on mechanical changes, and it
delays adoption when review is postponed, including delay of updates that address known defects or
vulnerabilities. A policy that makes every routine update wait for a human also creates an incentive
to turn review into habitual approval, which provides little actual scrutiny.

The opposite policy also has a cost. A dependency release can be intentionally malicious while being
a valid minor or patch release with green tests, a consistent lockfile, and no known vulnerability.
CI, dependency review, vulnerability scanning, cooldowns, lockfile integrity, and upstream
provenance each address different failure classes; none proves that dependency code is benign. The
signing trust base additionally has coupled specification, fixture, and provenance artifacts, so a
version-only bump is not a complete change for those modules.

For Dependabot version-update pull requests containing only dependency bumps, which updates should
be eligible for automatic approval and automatic merge, and under which gates?

## Decision Drivers

- Reduce recurring review and merge work for mechanical updates without treating green CI as a
  security attestation for a dependency release.
- Keep trust-base modules and coupled-artifact changes under explicit human review.
- Preserve existing required checks, dependency review, vulnerability scanning, branch protection,
  signed-commit, DCO, and review requirements as real merge gates rather than bypassing them.
- Limit automatic eligibility to the already configured minor and patch version-update scope.
- Account for grouped pull requests, whose highest represented update type must not widen the
  configured scope.
- Preserve an auditable trail and a practical post-merge review path for the maintainer.
- Avoid expanding this decision into dependency-bot replacement, coupled-artifact regeneration
  automation, or a change to security-update handling.

## Considered Options

- Continue manual review, approval, and merge for every Dependabot pull request.
- Require human approval but reserve automatic merge for approved pull requests.
- Automatically approve and merge only development-tooling dependency updates.
- Automatically approve and merge only GitHub Actions reference updates.
- Automatically approve and merge patch updates only, leaving minor updates manual.
- Automatically approve and merge eligible minor and patch updates outside an explicit trust-base
  exclusion set.
- Automatically approve and merge every minor and patch update without exclusions.

## Decision Outcome

Chosen option: "Automatically approve and merge eligible minor and patch updates outside an explicit
trust-base exclusion set", because it removes recurring mechanical work while reserving human
attention for changes that can affect the trust base or require coupled artifacts.

### Eligibility

Automatic approval and automatic merge apply only to Dependabot version-update pull requests that
satisfy all of the following conditions:

- The pull request is authored by Dependabot and contains only Dependabot-created dependency update
  commits. Metadata-based eligibility must fail closed when that provenance is unavailable.
- Every represented update is within the configured minor or patch version-update scope. For a
  grouped pull request, the highest represented update type governs eligibility; a group containing
  a major update is not eligible.
- No updated dependency belongs to the trust-base exclusion set.
- The change is limited to dependency manifests and lockfiles, with no coupled-artifact or other
  source edits supplied by automation under this policy.

The initial exclusion set contains the `github.com/sigstore/*` and `github.com/in-toto/*` update
group and any dependency whose update requires synchronized specification, fixture, descriptor, or
other generated-artifact changes. The exclusion set is governed configuration, not an implication
that all other dependencies are harmless. Adding or removing an exclusion requires review of the
dependency's role and coupling, not merely whether CI currently passes.

### Merge gates

Automatic merge is deferred until all branch-protection or ruleset requirements are satisfied.
Required status checks, dependency review, vulnerability scanning, and any required review remain in
force. This policy does not disable or weaken a required check, grant a required-check bypass, or
enable unconditional immediate merging.

Sensitive paths must be protected by required code-owner review where repository rules support it.
The initial sensitive set includes trusted dependency pins, conformance fixtures, dependency
selection documentation, and privileged automation workflow definitions. A pull request that changes
those paths requires the applicable human approval even if its dependency metadata would otherwise
be eligible.

The automation that approves or enables merge must use least-privileged credentials, must not
execute candidate dependency code in a privileged context, and must distinguish bot approval from
any rule that requires human or independent review. If repository review rules do not accept the
automation identity for a required approval, that pull request remains blocked pending the required
review.

### Security updates and audit scope

This decision covers version updates only. Security-update pull requests retain their existing
review and merge handling unless a separate decision changes it; in particular, the version-update
cooldown must not be represented as a security-update control.

Automation distinguishes security updates through their Dependabot alert association, not through PR
labels or prose. Metadata retrieval enables alert lookup (`alert-lookup` in
`dependabot/fetch-metadata`) using a least-privileged App token or PAT with Dependabot-alerts read
access; a nonempty `alert-state` or `ghsa-id` result excludes the pull request from automatic
approval and merge. A grouped pull request with any alert-associated update is treated as a security
update. Lookup failure or unavailable evidence fails closed and leaves the pull request under manual
handling. Default dependency, ecosystem, and SemVer labels do not distinguish security updates from
version updates and are not an eligibility signal.

Automatic merge does not eliminate maintainer accountability. Merged eligible updates remain subject
to post-merge review and audit, with a recorded notification or review path. A later discovery of a
malicious or defective release follows the ordinary remediation and rollback process; prior
automatic merge is not evidence that the release was vetted as benign.

Adoption may be staged from narrower classes to the full eligible set. Staging changes operational
rollout only and does not alter the eligibility boundary selected here.

### Consequences

- Good, because routine minor and patch updates no longer consume a manual review and merge cycle
  solely because they were opened by Dependabot.
- Good, because delayed adoption of ordinary fixes and improvements is reduced.
- Good, because trust-base modules and coupled-artifact changes remain explicitly human-reviewed.
- Good, because required checks and branch protection remain effective; automatic merge waits for
  them rather than bypassing them.
- Neutral, because human attention shifts from pre-merge review of every routine update to exception
  review plus post-merge audit.
- Bad, because a malicious or defective minor or patch release outside the exclusion set can be
  adopted without a person inspecting that specific update first.
- Bad, because the exclusion set and sensitive-path rules require maintenance as dependency roles
  and artifact coupling evolve.
- Bad, because grouped updates, unavailable metadata, review-identity rules, and repository merge
  settings can create operational failures that must fail closed rather than silently widen
  eligibility.

### Confirmation

Confirmation requires configuration and operational evidence, not merely a workflow file:

- Repository settings demonstrate that the intended checks are required and that automatic merge
  cannot complete before required checks and required reviews succeed.
- Eligibility accepts only Dependabot-authored, dependency-only minor or patch version updates and
  rejects major-containing groups, unavailable or non-Dependabot metadata provenance, excluded
  modules, and non-dependency edits.
- The sigstore/in-toto exclusion set and coupled-artifact exclusions are exercised by negative
  cases, and a version-only trust-base bump does not merge automatically.
- Sensitive-path changes require the configured human code-owner approval.
- Automation uses least-privileged credentials and does not execute candidate dependency code in a
  privileged context; merge-queue or credential limitations do not cause an unsafe fallback.
- Security updates remain governed by their existing policy and are not accidentally covered by the
  version-update cooldown rationale. Alert-associated and alert-lookup-failure cases do not merge
  automatically, including grouped updates with an alert-associated member.
- Notifications or an equivalent audit path record automatic merges, and a simulated defective
  update can be found and remediated through that path.

## Pros and Cons of the Options

### Manual review, approval, and merge for every pull request

- Good, because a person inspects each dependency update before adoption.
- Good, because no eligibility automation or exclusion-set maintenance is required.
- Bad, because recurring mechanical work consumes attention and invites habitual approval.
- Bad, because postponed review delays fixes and security-relevant maintenance.

### Human approval followed by automatic merge

- Good, because the pre-merge security posture remains manual while merge-waiting work disappears.
- Good, because it has the smallest automation surface.
- Bad, because review effort and adoption delay remain for every update.

### Development-tooling updates only

- Good, because automatic adoption is initially limited to dependencies that are not production
  runtime inputs.
- Good, because it provides a narrow operational trial.
- Bad, because development tools still execute in CI and release paths, so the risk is reduced
  rather than eliminated.
- Bad, because production dependency updates retain manual delay and review load.

### GitHub Actions reference updates only

- Good, because digest-pinned action changes are easy to inspect and do not directly change Go
  runtime dependencies.
- Bad, because actions execute with workflow privileges and some action bumps require reviewed
  workflow-contract updates, so this class is not uniformly low risk.
- Bad, because routine Go module updates remain manual.

### Patch updates only

- Good, because it is a conservative initial eligibility class.
- Bad, because patch status does not establish benignness; malicious patch releases are a documented
  supply-chain risk.
- Bad, because minor updates retain the same manual bottleneck despite no corresponding security
  guarantee from the patch-only boundary.

### Eligible minor and patch updates outside an exclusion set

- Good, because it addresses both routine production and development maintenance while keeping
  trust-base and coupled-artifact exceptions human-reviewed.
- Good, because existing required checks, cooldown, dependency review, and scanning continue to
  constrain adoption.
- Neutral, because it accepts that routine updates receive exception-focused and post-merge review
  rather than individual pre-merge human inspection.
- Bad, because exclusions and sensitive-path rules must remain accurate, and residual malicious
  release risk remains for eligible dependencies.

### Every minor and patch update without exclusions

- Good, because it minimizes routine maintenance work and policy complexity.
- Bad, because trust-base modules and coupled-artifact updates are not suitable for automatic
  adoption in this repository.
- Bad, because it removes the intended distinction between mechanical updates and changes that
  require explicit review.

## More Information

Primary policy references:

- [GitHub: Automating Dependabot with GitHub Actions](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/automate-dependabot-with-actions):
  metadata-driven approval and automatic-merge patterns, required-check interaction, and credential
  limitations.
- [GitHub: Automatically merging a pull request](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request):
  automatic merge waits for configured branch-protection requirements.
- [GitHub: Dependabot options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference):
  grouping, cooldown, and update-scope semantics, including the version-update/security-update
  distinction.
- [Dependabot fetch-metadata](https://github.com/dependabot/fetch-metadata/blob/main/README.md):
  dependency role, update type, grouped-update highest-type behavior, and metadata provenance.
- [GitHub: About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
  and protected-branch review requirements: sensitive-path gating when code-owner review is
  required.
- [OWASP: Dependency Management and Cooldown Policies](https://owasp.github.io/DevSecOpsGuideline/2-Process/2-3-Build/2-3-2-Software-Composition-Analysis/2-3-2-2-Dependency-Management-and-Cooldown-Policies/):
  cooldown benefits and their limits, including the need not to delay urgent security fixes.
- [OpenSSF: Simplifying Software Component Updates](https://best.openssf.org/Simplifying-Software-Component-Updates.html)
  and [OpenSSF Scorecard checks](https://github.com/ossf/scorecard/blob/main/docs/checks.md):
  lockfiles, tests, review, and branch protection as complementary controls, with explicit limits
  for small-maintainer projects.

Incident evidence informing the residual-risk assessment:

- [npm's event-stream incident analysis](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident.html)
  and the [systematic event-stream analysis](https://es-incident.github.io/paper.html): targeted,
  concealed payloads can evade ordinary static and dynamic testing.
- [Google Cloud/Mandiant on ua-parser-js](https://cloud.google.com/blog/topics/threat-intelligence/supply-chain-node-js)
  and the
  [CISA alert](https://www.cisa.gov/news-events/alerts/2021/10/22/malware-discovered-popular-npm-package-ua-parser-js):
  maintainer-account compromise produced malicious patch releases.
- [Sonatype on colors/faker](https://www.sonatype.com/blog/npm-libraries-colors-and-faker-sabotaged-in-protest-by-their-maintainer-what-to-do-now):
  a valid release from an established maintainer can still be harmful.
