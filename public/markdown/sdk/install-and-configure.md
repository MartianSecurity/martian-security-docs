# Configure the SDK for a workspace

> Install the Martian SDK and configure a workspace key, agent registration, and tested Git revision.

Source: [Web version](https://docs.martiansecurity.ai/sdk/install-and-configure/)

Python SDK · Owner/admin to create a key; scoped machine key for SDK execution

Install the Python package and create the platform connection used by Evals and red teaming. At the end, you will have a verified SDK installation, a scoped API key, and a validated tutorial configuration.

For account-free evaluation and local results, start with the [Local SDK guides](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/local-sdk.md). See [PyPI release history](https://pypi.org/project/martian-sdk/#history) for package releases.

## SDK versions and workflows

| Distribution | Version in these guides | Install |
| --- | --- | --- |
| Python package | **0.3.1** on Python 3.12 or newer; the [CI guide](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/local-ci.md) uses **0.7.0** | [PyPI releases](https://pypi.org/project/martian-sdk/#history) and [Local SDK setup](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/local-installation.md) |
| Local Evals UI container | **0.2.0** for Linux AMD64 | [Container registry](https://github.com/MartianSecurity/martian-redteam/pkgs/container/martian-evals) and [Docker setup](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/local-ui.md#6-run-the-ui-in-a-container) |

The Python package and Docker image have separate release versions. Use the Python package for features that require SDK 0.3.1. Choose a workflow by where you want the result.

| I want to | Start here | Where the result lives |
| --- | --- | --- |
| Run an evaluation and compare two versions without an account | [Community quickstart](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/get-started/quickstart.md) | Local result files and the packaged Evals UI |
| Gate pull requests with a suite and a red team run | [Run local Evals and red team checks in CI](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/local-ci.md) | Actions job summary and selected artifacts |
| Move a local Evals store to another machine | [Export and restore Evals records](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/local-ui.md#export-and-restore-evals-records) | A directory of JSONL files and a manifest, with known transport credentials removed |
| Save a gate against an agent and a tested revision | [Persisted CI session](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/ci.md) | An enabled Martian workspace, using a scoped key |

The Evals Action reports in the job summary, and each invocation evaluates the suite afresh. Portable Evals exports and pushes remove private connection settings and mask known credential values. Review the files and destination access before sharing them.

## Before you start

For an account-free Python test, follow [Run Python Evals with pytest](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/local-pytest.md).

-   Use **Python 3.12 or newer** and Bash or Zsh on macOS, Linux, or WSL.
-   Install Git. The tutorial creates a local Git repository so a persisted CI result can name the exact committed code revision.
-   An **owner or admin** creates API keys. Running the SDK uses that key’s permissions and restrictions; the key does not grant console administration.
-   Your organization must have the compatible Backend services enabled. Hosted red teaming also needs enabled organization entitlement and configured generation/judging. Installing the package does not activate those services.
-   Obtain your organization’s approved **Backend origin**. It may differ from the browser console address. Use the origin without `/v1`, a query, or another path.

## 1\. Download the runnable tutorial and install the release

[Download the complete tutorial](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/examples/sdk/martian-sdk-tutorial.zip). Start in the directory containing that download. The following commands extract a new folder, make that folder an isolated Git repository, commit the tutorial source, and install the SDK there:

```sh
unzip martian-sdk-tutorial.zip -d martian-sdk-tutorial
cd martian-sdk-tutorial
git init -b main
git add -- .gitignore README.md demo_agent.py pytest.ini \
  support-regressions.jsonl redteam.yaml redteam.py combined_ci.py \
  key_agent_id.py github-actions.yml tests/evals
git commit -m 'Add Martian SDK tutorial'
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade 'martian-sdk[evals]'
martian --version
```

If Git asks for your identity, set `git config user.name 'Your Name'` and `git config user.email 'your-email@example.com'` **inside this tutorial repository**, using your own details, then repeat the commit. The extracted ZIP itself has no Git history; the commit above is what makes the later revision command meaningful.

Run the remaining local commands from this repository’s root with `.venv` active. Its relevant layout is:

```text
martian-sdk-tutorial/
  .gitignore
  demo_agent.py
  pytest.ini
  support-regressions.jsonl
  redteam.yaml
  redteam.py
  combined_ci.py
  key_agent_id.py
  github-actions.yml
  tests/evals/test_quality.py
  tests/evals/test_dataset.py
  .venv/                         # local; ignored by Git
```

`git rev-parse --show-toplevel` should identify this folder. The callback, test imports, YAML-relative callback path and CI commands all use this layout. To use an existing customer repository instead, follow the [complete copy and adaptation checklist](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/ci.md#use-an-existing-customer-repository); copying the workflow alone is insufficient.

The final command prints your installed SDK version. The `evals` extra adds the pytest/MLflow dependencies needed for evaluations and persisted CI; base redteam support is part of the distribution. The optional `mcp` extra is for customer-side MCP integration, not a requirement for this tutorial.

Use a fresh environment when migrating from old code-bearing `martian-redteam` or `martian-evals-kit` installations. The modern package retains compatibility imports, but the examples here use `martian.evals` and `martian.redteam`.

### Use the environment in a new terminal

From your tutorial folder, activate the environment again.

```sh
source .venv/bin/activate
martian --version
```

Activation adds `.venv/bin` to the front of this shell’s `PATH`. Commands such as `python -m pip` and `martian ui` then use that environment. [Python virtual environments](https://docs.python.org/3.12/library/venv.html#how-venvs-work)

## 2\. Open API-key management

1.  Sign in to the intended organization as an **owner or admin**.
2.  Select **Evals**, then **Runs**.
3.  Find the **API keys** section and select **Create key**.

![Actual SDK key metadata with four Evals and CI permissions and an agent restriction.](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/media/screenshots/sdk-api-keys.png)

The owner can manage SDK keys on Evals → Runs. This list shows permissions, restriction, expiry and a prefix; the once-shown credential was closed and is absent from the image.

API keys are managed on the Evals Runs page. If the section is absent, check the selected organization and your role before looking for another settings page.

## 3\. Choose the smallest useful permissions

In **Create API key**, enter **Key name**, set **Expires in days**, then select the required **Permissions**.

| UI permission | Capability | Needed for |
| --- | --- | --- |
| Read evaluation datasets and results | `evals:read` | Pulling datasets and reading evaluation results |
| Upload evaluation results | `evals:write` | Uploading locally executed dataset outputs |
| Read CI sessions | `ci:read` | Reading saved sessions and export status |
| Upload CI sessions | `ci:write` | Persisting checks and CI sessions |
| Run hosted redteam generation and judging | `redteam:run` | Hosted attack generation and judging |

![Create API key form with four Evals and CI permissions, a one-day expiry and the teaching agent restriction.](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/media/screenshots/sdk-key-form.png)

Choose the permissions and registration before creating the key.

For the complete Evals/CI tutorial, keep the four evaluation/CI permissions. Add **Run hosted redteam generation and judging** for redteam or combined runs. If that option is disabled, the dialog explains that hosted redteam is not enabled and configured; request access from your workspace administrator instead of changing credentials or retrying execution.

For the persisted CI tutorial, select the intended existing registration **by name** under **Agent restriction**. If no registration exists, complete [agent connection onboarding](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/agents/connections.md) first or have your workspace owner identify the existing demo registration to use. Running a local Python callback does not create a registration.

**All agents / standalone use** is available for an unrestricted key, but it does not identify one agent UUID for the lookup below. **Dataset restrictions** accepts one dataset name per line; an empty list permits datasets otherwise available to the key. Restrictions and permissions cannot be edited after creation.

Select **Create API key**. In **Save your API key**, save the once-shown value in your secret manager, then select **Done**. The ordinary key list contains safe metadata and a prefix, not the secret. Keep this disclosure out of screenshots, recordings, logs, and Git.

## 4\. Configure your local process

Set the approved origin. For a local tutorial, this masked prompt reads the key without putting its value in shell history:

```sh
export MARTIAN_API_URL='https://YOUR-APPROVED-BACKEND-ORIGIN'
export MARTIAN_API_TOKEN="$(python -c 'import getpass; print(getpass.getpass("Martian API key: "))')"
```

Replace the example origin with the value supplied for your workspace. HTTPS is required except loopback development. The SDK does not load `.env` automatically and does not use YAML to select a different platform origin.

The equivalent explicit Python connection is:

```python
import os
from martian import MartianConfig

config = MartianConfig(
    api_url=os.environ["MARTIAN_API_URL"],
    token=os.environ["MARTIAN_API_TOKEN"],
)
```

Supply one `MartianConfig` or the complete URL/token pair. The default request timeout is 120 seconds, within a supported 1–240-second range. Redirects and environment proxies are disabled by default. Your callback’s model/provider credentials are separate from this platform key.

## 5\. Resolve the exact CI agent UUID

With the agent-bound key loaded, run the included [key\_agent\_id.py](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/examples/sdk/key_agent_id.py) helper:

```sh
MARTIAN_AGENT_ID="$(python key_agent_id.py)" && export MARTIAN_AGENT_ID
```

The helper performs the supported, read-only **`GET /v1/sdk/capabilities`** operation using your platform key and reads its `agent_id` field. Backend validates organization ownership when an agent-bound key is issued. The helper prints only that exact UUID on success; it never prints the key and never executes a target or model.

If it reports that the key is not agent-bound, create a replacement key with the intended **Agent restriction**, load the new token, and repeat. Do not invent a UUID or use a UUID from another organization.

The registration provides a label and access binding for saved CI records. The SDK still invokes `demo_agent.answer` from the committed local checkout; it does not call the registration’s remote connection. Selecting a registration does not attest that the local callback is the same binary as a deployed agent. Choose the registration deliberately with the workspace owner and describe a tutorial run as a tutorial.

Standalone dataset reads and standalone redteam need no CI agent UUID or Git revision. If you are only using those interfaces, you can omit this step.

## 6\. Validate and pin the tested revision

```sh
martian redteam validate redteam.yaml
```

Exit `0` means the YAML, catalog choices and callback reference are valid. Validation does not call a model or invoke the target callback. It does not prove platform authentication or hosted readiness.

From the same tutorial Git repository, set the tested revision and private local store for persisted CI:

```sh
git status --short
export MARTIAN_EVALS_GIT_SHA="$(git rev-parse HEAD)"
export MARTIAN_EVALS_STORE_DIR="$PWD/.martian-local-mlflow"
```

Review `git status --short`: commit any intended callback, test or configuration edits before setting the revision and running the gate. Generated environments, stores and result files are ignored by the tutorial’s `.gitignore`. An agent-bound key must match the exact `MARTIAN_AGENT_ID` obtained above. When moving to your customer repository, commit the actual target code and tests there and take that repository’s revision instead.

## Verify success and handle failures

-   **Installed:** `martian --version` reports an installed release.
-   **Configured:** the origin is correct and the key is available only to the intended process or trusted CI job.
-   **Validated:** the tutorial YAML exits `0`. A later authenticated command is still required to establish service access.
-   **Permission denied:** check capabilities, agent/dataset restrictions, organization, expiration and revocation. Do not switch to an operator credential.
-   **Key lost or restrictions changed:** create a replacement, update consumers, and select **Revoke** on the old key. Revocation blocks later requests; already admitted work may finish. Issuer removal or disablement also revokes issuer keys.
-   **Network or setup failure:** preserve the safe error code/operation ID and follow [troubleshooting](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/reference/troubleshooting.md). An uncertain execution is not a reason to submit the same work again.

Continue with [SDK evaluations](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/evaluations.md), [one redteam probe](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/redteam.md), or [combined CI](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/sdk/ci.md). See [permissions](https://raw.githubusercontent.com/MartianSecurity/martian-security-docs/main/public/markdown/reference/permissions.md) for role and capability boundaries.
