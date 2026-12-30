```{eval-rst}
:og:title: Security for Python Packages
:og:description: Practical security practices for scientific Python packages: static code analysis, dependency vulnerability auditing, supply-chain hardening, and vulnerability reporting.
```

(package-security)=
# Security for Python Packages

Scientific Python packages often run on researchers' laptops, shared lab
servers, high-performance computing (HPC) clusters, and automated CI pipelines.
Even a small library can become a security risk if it parses untrusted input
unsafely, pulls in a compromised dependency, leaks an access token, or has no
private way for users to report a vulnerability. With automated scanning tools
making it faster than ever to discover weaknesses in open-source software, a
few lightweight security habits protect both your users and your time as a
maintainer.

:::{admonition} Takeaways
:class: tip

Package security rests on two complementary practices:

1. **Prevent common vulnerabilities** before code is merged or released by
   running static security checks, auditing dependencies, and blocking leaked
   secrets.
2. **Limit exposure and prepare to respond** by keeping dependencies lean,
   hardening CI/CD and release workflows, and providing a private channel for
   vulnerability reports.
:::

## Preventing common vulnerabilities

Automated checks catch many routine mistakes during local development and pull
request review—before vulnerable code reaches a release.

### Static security analysis

Static analysis inspects your source code without executing it, flagging
patterns that commonly lead to security bugs.

#### Ruff security rules (`flake8-bandit`)

If you already use [Ruff](about-ruff) for linting and formatting, you can
enable its built-in security rules (prefixed with `S`, modeled on
[Bandit](https://bandit.readthedocs.io/en/latest/)) in `pyproject.toml`
without adding another tool:

```toml
[tool.ruff.lint]
extend-select = ["S"]

[tool.ruff.lint.per-file-ignores]
# Allow pytest assert statements in tests
"tests/**/*.py" = ["S101"]
```

Then run `ruff check .` locally or in [CI](ci-cd). In scientific Python
codebases, the [`flake8-bandit` (`S`) rule set](https://docs.astral.sh/ruff/rules/#flake8-bandit-s)
commonly flags:

* **Unsafe deserialization** (for example, loading untrusted `pickle` files —
  [`S301`](https://docs.astral.sh/ruff/rules/suspicious-pickle-usage/) — or
  calling `yaml.load()` instead of `yaml.safe_load()`). Prefer safe data
  formats such as JSON, Parquet, HDF5, or Zarr when reading files from
  external sources.
* **Shell injection** (for example, passing user-supplied strings to
  `subprocess.run(..., shell=True)` —
  [`S602`](https://docs.astral.sh/ruff/rules/subprocess-popen-with-shell-equals-true/)).
  Pass argument lists with `shell=False` instead.
* **Hardcoded credentials** (such as API tokens or passwords committed in
  source files — [`S105`](https://docs.astral.sh/ruff/rules/hardcoded-password-string/)).
* **Use of `assert` for runtime validation**
  ([`S101`](https://docs.astral.sh/ruff/rules/assert/)): Python strips `assert`
  statements when invoked with `-O`, so security or input checks in library
  code should raise explicit exceptions (`ValueError`, `TypeError`) rather than
  relying on `assert`.

:::{note}
Static security rules occasionally produce false positives—for instance, using
`random` for reproducible Monte Carlo simulations rather than cryptography, or
calling a trusted local binary with `subprocess`. When a finding is genuinely
safe, silence only the specific rule on that line (for example,
`# noqa: S311`) with a short comment explaining why, rather than disabling the
entire `S` rule set.
:::

#### Bandit and CodeQL

For deeper static analysis on larger or security-sensitive packages:

* [**Bandit**](https://bandit.readthedocs.io/en/latest/) is a dedicated Python
  security linter that lets you filter findings by severity and confidence and
  export SARIF reports for GitHub's Security tab.
* [**GitHub CodeQL**](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning)
  is free for public GitHub repositories and performs semantic data-flow
  analysis—tracing untrusted inputs across function and module boundaries—to
  detect injection, path traversal, and unsafe deserialization issues that
  single-file linters miss.

### Auditing dependencies for known vulnerabilities

Even well-written package code can be exposed through known vulnerabilities in
third-party dependencies. Two complementary tools make dependency auditing
straightforward in Python projects:

#### Scanning with `pip-audit`

[`pip-audit`](https://github.com/pypa/pip-audit) is maintained by the Python
Packaging Authority (PyPA). It checks Python environments, requirements files,
and [PEP 751 `pylock.toml` lock files](../package-structure-code/declare-dependencies.md#dependency-locking)
against the [PyPI Advisory Database](https://github.com/pypa/advisory-database)
(default) or [OSV](https://osv.dev/).

Run `pip-audit` locally from your project root:

```bash
# Audit packages installed in the active environment
pip-audit

# Audit a PEP 751 lock file (pylock.toml) in the current project
pip-audit --locked .

# Audit a pinned requirements file
pip-audit -r requirements.txt
```

To catch newly disclosed advisories automatically on pull requests and on a
weekly schedule, run [`pypa/gh-action-pip-audit`](https://github.com/pypa/gh-action-pip-audit)
in a dedicated GitHub Actions workflow (`.github/workflows/security-audit.yml`):

```yaml
name: Dependency audit

on:
  pull_request:
  schedule:
    - cron: "0 6 * * 1" # Weekly on Mondays at 06:00 UTC
  workflow_dispatch:

permissions: {}

jobs:
  pip-audit:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: pypa/gh-action-pip-audit@1220774d901786e6f652ae159f7b6bc8fea6d266 # v1.1.0
        with:
          inputs: .
```

Setting `inputs: .` audits the project's `pyproject.toml` at the repository
root (omitting `inputs` audits the runner's active Python environment instead).
You can also pass `inputs: requirements.txt` to audit a requirements file, or
run `pip-audit --locked .` in a workflow step to audit a committed
`pylock.toml` lock file directly.

When `pip-audit` reports a vulnerability, it lists the affected package, the
installed version, an advisory identifier (such as `GHSA-...`, `PYSEC-...`, or
`CVE-...`), and any fixed versions:

1. **Check whether the package is a direct or transitive dependency.** If it is
   a direct dependency in `pyproject.toml`, ensure your minimum supported
   version allows the patched release. If it is a transitive dependency,
   upgrading your lock file (or upgrading the parent dependency) usually
   resolves it.
2. **Avoid silently suppressing alerts.** Only pass `--ignore-vuln <ID>`
   (or `ignore-vulns` in GitHub Actions) when you have verified that the
   affected code path cannot be reached by your package or no fix exists yet,
   and leave a comment noting why and when to revisit it.

#### Dependabot alerts and security updates

On GitHub, you can also enable
[Dependabot alerts](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-alerts)
and [Dependabot security updates](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-security-updates)
in **Settings → Advanced Security** (both are free for public repositories).
Dependabot monitors your dependency manifests and lock files continuously and
can open pull requests automatically when a patched version is available.

### Preventing accidental secret leaks

API tokens, cloud credentials, database passwords, and private SSH keys should
never be committed to a Git repository—even temporarily in a test fixture or
notebook output.

* **Enable GitHub secret scanning and push protection.** Available for free on
  public repositories, [secret scanning with push protection](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)
  blocks commits containing recognized secret formats before they reach GitHub.
* **Catch secrets locally with `pre-commit`.** Add the `detect-private-key`
  hook from [`pre-commit-hooks`](https://github.com/pre-commit/pre-commit-hooks)
  or a dedicated scanner such as [`gitleaks`](https://github.com/gitleaks/gitleaks)
  to catch accidental keys before committing.
* **Load credentials from environment variables.** Use environment variables or
  local `.env` files listed in `.gitignore` instead of hardcoding tokens in
  scripts or notebooks.

:::{warning}
If a secret is ever pushed to a public repository, **revoke and rotate the
credential immediately**. Automated bots scan public GitHub commits within
seconds, so deleting the commit or rewriting Git history alone does not make
a leaked token safe.
:::

## Limiting exposure and preparing to respond

Even with careful code review and automated scanning, dependencies can be
compromised and new vulnerabilities will eventually be discovered. Good
hygiene limits the blast radius of an incident and makes responding calm and
predictable.

### Dependency hygiene and supply-chain hardening

Supply-chain attacks on open-source ecosystems commonly target package
installation and update pipelines—including typosquatting, dependency
confusion, and compromised maintainer accounts (see PyPI's overview of
[common package security attacks](https://docs.pypi.org/using-pypi/package-security/common-attacks/)).

* **Minimize required dependencies.** Every package in `project.dependencies`
  brings along its own transitive dependencies. Keep
  [required dependencies](required-dependencies) lean and move non-core
  integrations into [optional dependencies](optional-dependencies).
* **Use lock files with hashes and dependency cooldowns in CI.** Pinning a
  [PEP 751 `pylock.toml` lock file](../package-structure-code/declare-dependencies.md#dependency-locking)
  with cryptographic hashes prevents silent tampering, and configuring a
  **dependency cooldown** (for example, `exclude-newer = "3 days"` in `uv`)
  avoids automatically pulling newly uploaded packages before the community has
  had time to detect malicious releases.
* **Verify package names before installing or adding them.** Double-check the
  spelling and PyPI project page of every new dependency to guard against
  typosquatting.

### Hardening CI/CD and release workflows

Your CI/CD pipelines run code automatically and often hold publishing
privileges, making them high-value targets. Apply the principles of least
privilege across *every* workflow in `.github/workflows/`:

* **Use {term}`Trusted publishing` instead of long-lived PyPI tokens.** Follow
  our [Setup Trusted Publishing tutorial](../tutorials/trusted-publishing.md)
  to publish from a dedicated release job using short-lived OIDC tokens and a
  protected GitHub `pypi` deployment environment. Publishing via
  `pypa/gh-action-pypi-publish` with Trusted Publishing also generates
  [PEP 740](https://peps.python.org/pep-0740/)
  [PyPI digital attestations](https://docs.pypi.org/attestations/)
  automatically, cryptographically linking uploaded distributions back to the
  source repository and workflow run that built them.
* **Scope workflow `permissions` tightly.** Set `permissions: {}` at the top of
  each workflow file and grant only the minimum permissions needed on each job
  (usually `contents: read`), as shown in our hardened release workflow and the
  `pip-audit` workflow above.
* **Pin third-party GitHub Actions to full commit SHAs.** Tags such as `@v4`
  are mutable; pinning to a 40-character commit SHA with a version comment
  prevents a compromised action tag from running unexpected code in your CI.
* **Be careful with pull requests from forks.** Prefer `pull_request` over
  `pull_request_target` for running tests on external contributions. Workflows
  using `pull_request_target` run with repository secrets and write
  permissions, so checking out and executing untrusted PR code inside them can
  expose credentials. See GitHub's
  [security hardening guide for GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
  for safe patterns.
* **Lint your workflows with `zizmor`.** Tools like
  [`zizmor`](https://docs.zizmor.sh/) statically audit `.github/workflows/`
  files for overly broad permissions, unpinned actions, template injections,
  and unsafe triggers.
* **Protect maintainer accounts and release branches.** Require
  [two-factor authentication (2FA)](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication)
  on GitHub (PyPI already requires 2FA for all publishing accounts) and use
  [repository rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
  to protect your default branch and release tags from accidental force-pushes
  or unreviewed changes.

### Making it easy to report and respond to vulnerabilities

When someone discovers a security flaw in your package, they need a clear,
private way to reach you. Without one, reporters often open a public GitHub
issue—immediately exposing every user before a fix exists.

#### Add a `SECURITY.md` file and enable private reporting

GitHub surfaces a repository's `SECURITY.md` file in the **Security** tab and
tracks it as part of your
[repository community health files](../documentation/repository-files/intro.md)
(see [adding a security policy to your repository](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy)).

Pair `SECURITY.md` with
[GitHub Private Vulnerability Reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately)
(**Settings → Advanced Security → Private vulnerability reporting**). It adds
a **Report a vulnerability** button to your repository's **Security** tab so
reporters can submit details privately without you needing to maintain a
dedicated security email inbox or PGP key.

::::{dropdown} Example `SECURITY.md` template
:icon: shield
:color: primary

Save a file like this at the root of your repository (or in `.github/SECURITY.md`)
and adapt the supported versions and response timeline to match your team's
capacity:

```markdown
# Security Policy

## Supported Versions

Security fixes are backported to the following versions:

| Version | Supported          |
| ------- | ------------------ |
| 1.x     | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, report vulnerabilities privately through GitHub:

1. Open the **Security** tab of this repository.
2. Click **Report a vulnerability**.
3. Describe the affected version(s), steps to reproduce, and potential impact.

We aim to acknowledge reports within 5 business days and coordinate a fix and
public disclosure with the reporter.
```
::::

#### Responding when a vulnerability is reported

If you use [GitHub Repository Security Advisories](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/repository-security-advisories),
a straightforward four-step workflow keeps incident response organized:

1. **Acknowledge and triage privately.** Thank the reporter, reproduce the
   issue, and determine which versions are affected—all inside the private
   advisory thread rather than public issues or pull requests.
2. **Develop and test the fix privately.** From the draft advisory, create a
   GitHub-managed temporary private fork so maintainers and the reporter can
   review and test the patch before disclosure.
3. **Cut a patched release.** Merge the fix once ready, publish a new patch
   release to PyPI (and conda-forge if applicable), and verify the release
   installs cleanly.
4. **Disclose transparently.** Publish the security advisory (and request a
   CVE identifier through GitHub if the vulnerability has user-facing impact),
   document the fix in your changelog and release notes, and credit the
   reporter if they wish to be named.

## Security checklist for package maintainers

You do not need to adopt every security tool on day one. Start with the
high-impact defaults and add automated scanning as your package grows:

:::{admonition} Start here (high impact, minimal maintenance)
:class: tip

* Enable **2FA** on your GitHub and PyPI accounts.
* Publish to PyPI with **{term}`Trusted publishing`** instead of stored API tokens.
* Add a **`SECURITY.md`** file and enable **GitHub Private Vulnerability Reporting**.
* Turn on **GitHub secret scanning, push protection, and Dependabot alerts**.
* Set minimal **`permissions:`** (`permissions: {}` at workflow level, `contents: read` per job) in all GitHub Actions workflows.
:::

:::{admonition} Next steps for growing packages
:class: note

* Enable **Ruff `S` rules** (`extend-select = ["S"]`) in `pyproject.toml` and CI.
* Run **`pip-audit`** (locally and in CI) against your environment or `pylock.toml`.
* Commit a **`pylock.toml` lock file** with a **dependency cooldown** in CI.
* Pin third-party GitHub Actions to **full commit SHAs** and audit workflows with **`zizmor`**.
* Enable **GitHub CodeQL** and protect your main branch and release tags with **repository rulesets**.
* Periodically evaluate overall project hygiene with [OpenSSF Scorecard](https://securityscorecards.dev/) and the [OpenSSF Concise Guide for Developing More Secure Software](https://best.openssf.org/Concise-Guide-for-Developing-More-Secure-Software).
:::
