# Installation and operations

This guide is for deployment administrators. The standard deployment uses the
companion Docker Compose file to run a managed JupyterHub beside datalab for
authenticated users in one organizational trust domain. For mutually untrusted
users or stronger tenant isolation, use the [external Hub](#external-jupyterhub)
path on a platform that provides spawning, storage, isolation, and lifecycle
management.

`datalab-jupyter` is trusted code. Review one exact source revision, its
dependencies and Dockerfile, and the resulting images before deployment. Install
the same version of its provider, Hub, and server components and upgrade them
atomically.

## Managed JupyterHub with datalab Compose

### 1. Prepare a reviewed image

Build the selected source revision in a trusted environment, publish it to a
trusted registry, and record the registry-reported digest. Production uses an
immutable `repository@sha256:digest` reference:

```shell
export DATALAB_JUPYTER_IMAGE_REPOSITORY='registry.example/datalab-jupyter'
export DATALAB_JUPYTER_IMAGE_DIGEST='sha256:<registry-reported-digest>'
```

The placeholders are not usable values. A version tag alone, including
`latest`, is mutable and is not sufficient. By default the Hub and user servers
use this same image. Set `DATALAB_JUPYTER_SINGLEUSER_IMAGE` only when a separate,
also digest-pinned user image is required.

### 2. Install the tool plugin in datalab

Add the provider extra to the datalab checkout's root `plugins.toml`, preserving
existing entries and pinning the same reviewed release:

```toml
dependencies = ["datalab-jupyter[plugin]"]

[tool.uv.sources]
datalab-jupyter = { git = "https://github.com/Matgenix/datalab-jupyter.git", rev = "<reviewed-tag-or-commit>" }
```

Run `uv run invoke dev.install` from `pydatalab/`. The datalab API loads the
tool provider at startup. Use datalab's
[plugin operations guide](https://docs.datalab-org.io/en/latest/plugins/#installing-and-maintaining-plugins)
for provider rollback, removal, and `TOOLS.DISABLED` or `TOOLS.ORDER`.

The provider exchange accepts request bodies up to 4 KiB and returns HTTP 413
for larger bodies. The provider requires Flask 3.1 or later in the datalab API.

### 3. Configure the shared integration

Give the API and Hub the same client ID and client secret. The tool ID is
`jupyter`. Generate a client secret of at least 32 characters and store it
with the deployment's secret manager.

```shell
export DATALAB_JUPYTER_CLIENT_ID='datalab-jupyter'
export DATALAB_JUPYTER_CLIENT_SECRET='<secret-with-at-least-32-characters>'
export PYDATALAB_APP_URL='https://datalab.example.org'
export DATALAB_JUPYTER_BROWSER_API_URL='https://api.datalab.example.org'
```

| Setting | Meaning |
|---|---|
| `PYDATALAB_APP_URL` | The canonical datalab webapp URL. |
| `DATALAB_JUPYTER_PUBLIC_URL` | The JupyterHub public URL. The provider and managed Hub default to `/jupyter/` under the datalab webapp URL. Set an override when the Hub uses a different address or path. |
| `DATALAB_JUPYTER_BROWSER_API_URL` | The required browser-facing datalab API URL for authorization. Set it explicitly. |
| `DATALAB_JUPYTER_API_URL` | The internal datalab API URL used by the Hub and user servers. The Compose default is `http://datalab-api:5001` on the tools network. |

Set both datalab API URLs before `/v0.1` and keep any API path prefix, such
as `/api`. The browser-facing datalab API URL and JupyterHub public URL
require HTTPS outside loopback, with the explicit exception described under
[Local development and insecure HTTP](#local-development-and-insecure-http).

Use `DATALAB_JUPYTER_PUBLIC_URL` for new deployments. The tool provider still
accepts `DATALAB_JUPYTER_EXTERNAL_URL` as a legacy setting and gives it
precedence. The managed Hub reads `DATALAB_JUPYTER_PUBLIC_URL`. When migrating
to the shared setting, remove the legacy value from the API environment.

### 4. Start the deployment

For checkouts of `datalab` and `datalab-jupyter` beside one another, run from
the datalab checkout:

```shell
docker compose \
  --file docker-compose.yml \
  --file ../datalab-jupyter/deployment/docker-compose.datalab.yml \
  --profile prod up --detach
```

Adjust the companion path if the repositories are laid out differently. Docker
Compose 2.20 or newer is required. The companion file adds the Hub, persistent
Hub state, and the private `tools` network, and gives the datalab API its
`datalab-api` alias. The normal datalab Compose deployment creates none of these
resources when this file is omitted.

### 5. Configure the reverse proxy

The managed Hub listens on `127.0.0.1:8000` and serves `/jupyter/` by default.
Proxy the public `/jupyter/` path to it, or set
`DATALAB_JUPYTER_PUBLIC_URL` to another browser-facing HTTPS URL. The proxy must:

- preserve the path prefix and forwarded host and protocol;
- support WebSocket upgrades and long-lived kernel connections;
- terminate TLS; and
- disable request-body, cookie, and authorization-header logging.

Limit request bodies for the Hub login and callback routes to 16 KiB, and apply
endpoint-specific request-rate limits before traffic reaches the Hub. Size rate
limits for the expected user population and allow for institutions where many
legitimate users share one NAT address. Derive client addresses only from
forwarding headers set by a known trusted proxy; accepting caller-supplied
forwarding headers makes per-address limits ineffective.

The Hub admits at most eight credential exchanges at once. One exchange runs
while at most seven wait behind the process-wide credential-ordering lock. A
waiting exchange receives a generic `503 Service Unavailable` after two seconds,
and a ninth request is rejected immediately. These application limits bound the
Hub-local queue even if proxy limits are absent, but sustained traffic can still
keep the single exchange position busy. Monitor proxy rejections together with
the Hub's `login.exchange_rejected` and `login.exchange_wait_timeout` counters.

The browser-facing datalab API URL must serve
`/v0.1/tools/jupyter/service-launch/authorize`, and the Hub prefix must cover
both `/hub/datalab-login` and `/hub/datalab-callback`; no new proxy rule is
needed when those prefixes are already proxied. Serve each fragment-clearing
page directly, without an intermediate canonical-host or path redirect. If a
redirect is unavoidable, review its target as part of the same trusted
credential boundary. Browsers can preserve URL fragments across redirects.

Handoff pages clear codes from URL fragments and submit them in same-origin
POST bodies. Follow the [datalab logging requirements](https://docs.datalab-org.io/en/latest/deployment/#plugin-provided-standalone-services),
including for `DATALAB-EXISTING-TOOL-TOKEN` and redirect `Location` values with
fragments. Verify through the proxy that logs omit launch codes, authorization
codes, selection codes, PKCE verifiers, tool access tokens, and user data.

### 6. Verify as a normal user

Confirm that a non-administrator can launch **JupyterLab**, use the preloaded
`datalab` client, and create a notebook with **Open in notebook**. Once the
tool access token enters its final hour, relaunch, choose **Extend Datalab access
and open JupyterLab**, and verify that the token, server, kernel state, running
terminal, and persistent files remain while the authoritative expiry advances.
Verify that **Continue without extending** can reuse an eligible token with at
least ten minutes left. If the token expires sooner, or the Hub cannot verify
the running server's token, the Hub replaces the user server once. Persistent
files should survive the replacement. Confirm idle
and maximum-age culling still apply, and that the Hub and user containers cannot
reach MongoDB or read datalab server secrets.
If the confirmation expires or reports changed access, launch JupyterLab again
from datalab and repeat the check.

Use two disposable datalab users and two independent browser cookie jars for the
security check. Confirm that A's copied initial URL fails in B's datalab
session, A's authorized callback fails in B's Hub cookie context, and both fail
when B has no prior Hub login. B's Hub cookie, authentication state, running
server, and persistent volume must remain B's. Then verify A's normal launch,
matching relaunch, both renewal choices, selected-item handoff, and replay
rejection. Do not inspect or write real user data for this test.

One browser cookie context has one outstanding launch: a second initial launch
overwrites the first verifier cookie, so the older callback fails closed. To
switch datalab identities in one browser, sign out of JupyterHub before
launching from the other account; the Hub never switches accounts automatically.

## Routine operations

Use the same Compose files and profile for every operation. For example:

```shell
docker compose \
  --file docker-compose.yml \
  --file ../datalab-jupyter/deployment/docker-compose.datalab.yml \
  --profile prod down
```

Omitting the companion file from `down` can leave the Hub running and the tools
network in use. Production and development profiles are alternatives; do not run
both simultaneously.

### Upgrade and rollback

This browser protocol requires an atomic upgrade of datalab core, the installed
provider, and the Hub image. First configure
`DATALAB_JUPYTER_BROWSER_API_URL`, render and review the deployment, then disable
Jupyter launches or place the Hub behind maintenance access. Deploy compatible
core and provider revisions together. Verify the provider loaded and that
`/exchange` expects an authorization code and PKCE verifier. Deploy the matching
Hub in the same maintenance window. Allow old launch grants to expire and run the
two-user check before restoring access.

The current Hub needs the browser authorization route and a provider that
issues codes for that route. An older Hub and provider can still use the
legacy non-browser service exchange on current core. Verify the provider
revision before restoring launch access.

For rollback, disable access first, restore all three previous revisions, and
recreate the components together. Never roll back only the Hub or provider.
Allow outstanding launch grants to expire before reopening access.

### Removal

Stop the combined deployment with the companion file, then remove the
`datalab-jupyter[plugin]` dependency and source from `plugins.toml`, rebuild
datalab, and remove the Jupyter proxy route and credentials. Named Hub and user
volumes are retained unless an administrator explicitly deletes them. Back up
required notebooks first and apply the deployment's retention policy before
removing any volume.

### Resource and lifetime settings

Managed user-server defaults are 2 CPU cores, 4 GiB memory, at most 512
processes, shutdown after one hour idle, and a maximum age of 24 hours. Override
them only after representative scientific-kernel testing:

Delegated tool sessions can renew for up to 24 hours from relaunch, within a
seven-day age cap. Those limits are independent of the Hub login
cookie, the one-hour idle timeout, and `DATALAB_JUPYTER_MAX_AGE`. Increasing the
server maximum age for multi-day computation requires a separate resource and
security review; credential renewal alone does not keep a server alive.

All of a user's JupyterLab workspaces share one user server and its resource
limits. See [Sessions and files](README.md#sessions-and-files) for how
workspaces, kernels, and persistent files behave across launches.

| Setting | Default | Purpose |
|---|---:|---|
| `DATALAB_JUPYTER_CPU_LIMIT` | `2` | CPU cores per user server |
| `DATALAB_JUPYTER_MEM_LIMIT` | `4G` | Memory per user server |
| `DATALAB_JUPYTER_PIDS_LIMIT` | `512` | Process limit; valid range 1–65,536 |
| `DATALAB_JUPYTER_START_TIMEOUT` | `120` | Server startup timeout in seconds |
| `DATALAB_JUPYTER_IDLE_TIMEOUT` | `3600` | Idle shutdown in seconds |
| `DATALAB_JUPYTER_MAX_AGE` | `86400` | Maximum server lifetime in seconds |

The Hub bind can be changed with `DATALAB_JUPYTER_BIND_ADDRESS` and
`DATALAB_JUPYTER_PORT`. `DATALAB_JUPYTER_CONNECT_IP` controls the Hub address
used by spawned containers. `DATALAB_JUPYTER_DOCKER_NETWORK` and
`DATALAB_JUPYTER_VOLUME_PREFIX` normally use deployment-specific Compose
defaults and should change only when integrating with an existing layout.

### Storage and retention

Hub state and encrypted authentication data use a persistent volume. Stopping a
user server removes its disposable container but retains its work volume.
Docker's local named-volume driver has no portable per-volume quota. Before
production use:

1. Put user-volume storage on a dedicated size-bounded or quota-backed
   filesystem or volume driver.
2. Monitor free space and alert before exhaustion.
3. Define backup and volume-retention policies, including removal for departed
   users.

This bounds total deployment storage; it does not prevent one user from filling
the shared backing store. Hard per-user quotas require external storage or an
orchestrator that can enforce a quota per user.

## Security boundaries

The API, Hub, and user servers share the dedicated tools network. MongoDB is not
attached; notebooks access data through the datalab API. User containers receive
only their tool access token, tool context, internal datalab API URL, and work
volume. They receive no Docker socket, MongoDB credentials, Flask secrets, host
bind mounts, or shared client secret.

The managed image runs user containers as `1000:100`, drops all Linux
capabilities, enables `no-new-privileges`, and applies the configured resource
and lifetime limits. The Hub alone receives the Docker socket for DockerSpawner;
that socket grants effective host-root access, so only a reviewed digest-pinned
Hub image may receive it.

The managed profile is for authenticated users in one organizational trust
domain. User servers share a bridge network and do not have per-user network
policy. It is not a hostile multi-tenant isolation boundary. Mutually untrusted
users require an external JupyterHub or orchestrator with enforceable per-user
storage quotas and NetworkPolicy or equivalent firewall controls. Production
approval must record acceptance of the remaining shared-storage,
shared-network, and Docker-socket risks.

Keep launch codes, authorization codes, and selection codes out of query
strings and logs. Keep tool access tokens out of URLs, notebooks, files,
analytics, and logs. The near-expiry confirmation is XSRF-protected and binds
the current Hub user, candidate tool access token, internal datalab API URL,
stored expiry, and authorization code for five minutes. The Hub then checks
which token it injected into the running server.

Reuse coordination is local to one Hub process. The exchange is serialized, and
each live Hub user has a separate lifecycle lock. Running-server credential
provenance is deliberately process-local, so the first launch after a Hub restart
conservatively replaces a surviving server. Idle-culler and administrator actions
remain outside these locks. Renewal extends the expiry of the reused tool
access token, including any copies. The datalab API still checks account
status, tool enablement, data permissions, revocation, and expiry. Data
already loaded into memory or saved to the persistent volume stays there.

## External JupyterHub

Use an external Hub when another platform owns the spawner, TLS, storage,
resource controls, culling, and tenant isolation.

Install `datalab-jupyter[hub]` in the Hub environment and
`datalab-jupyter[server]` in the single-user image. Configure the Hub:

```shell
pip install 'datalab-jupyter[hub]==<reviewed-version>'
# In the single-user image, install the same version:
pip install 'datalab-jupyter[server]==<reviewed-version>'
```

The `server` extra integrates with Jupyter Server but does not install the
JupyterLab user interface. The single-user image must also provide a compatible
JupyterLab installation (the managed image uses JupyterLab 4.6.2). Verify that
`/lab/workspaces/<workspace-id>/tree/<notebook>` URLs open correctly in that
image before deployment.

Then configure the Hub:

```python
from datalab_jupyter.hub import DatalabAuthenticator

c.JupyterHub.authenticator_class = DatalabAuthenticator
c.JupyterHub.public_url = "https://jupyter.example.org/"
c.DatalabAuthenticator.api_url = "https://api.example.org"
c.DatalabAuthenticator.browser_api_url = "https://api.example.org"
c.DatalabAuthenticator.client_id = "datalab-jupyter"
c.DatalabAuthenticator.client_secret = "<the-same-deployment-secret>"
c.DatalabAuthenticator.enable_auth_state = True
c.DatalabAuthenticator.allow_all = True
c.DatalabAuthenticator.auto_login = True
```

Set a persistent `JUPYTERHUB_CRYPT_KEY`, use
`datalab-jupyter-singleuser` as the spawner command, and keep user-server
lifetimes within the delegated tool session lifetime. Set the provider's
`DATALAB_JUPYTER_PUBLIC_URL` to the same JupyterHub public URL as
`JupyterHub.public_url`. Run datalab without the companion Compose file.

`DatalabAuthenticator.browser_api_url` is the required browser-facing datalab
API URL. `DatalabAuthenticator.api_url` is the internal datalab API URL. Set both
before `/v0.1`, including any proxy prefix. If the JupyterHub public URL has
a path prefix, configure the Hub and reverse proxy to serve that same prefix.
Match the Hub's client ID and client secret to the provider.

The authenticator's pre-spawn hook sets `DATALAB_API_KEY` to the tool access
token, `DATALAB_API_URL` to the internal datalab API URL, and
`DATALAB_CURRENT_USER_JSON` to the launch-time tool context. Preserve these
values in the user server. The Hub keeps a running server when it can verify
that the same tool access token and internal datalab API URL were injected
into it. Otherwise it replaces the server. Isolate user servers from the
datalab database and secrets and follow the proxy logging requirements above.
The Hub creates an account for a datalab user on their first successful launch.

## Local development and insecure HTTP

For local development, build the explicitly selected checkout and opt into its
mutable image:

```shell
cd /path/to/datalab-jupyter
docker build --tag datalab-jupyter:dev .

cd /path/to/datalab
export DATALAB_JUPYTER_UNPINNED_IMAGE='datalab-jupyter:dev'
docker compose \
  --file docker-compose.yml \
  --file ../datalab-jupyter/deployment/docker-compose.datalab.yml \
  --profile dev up --detach --build
```

`DATALAB_JUPYTER_UNPINNED_IMAGE` explicitly selects a mutable image that will
receive the Docker socket. Never set it in production. A configured production
repository and digest take precedence.

For a `datalab-jupyter` checkout inside the datalab repository's `dev-repos/`,
use an editable provider source while developing:

```toml
dependencies = ["datalab-jupyter[plugin]"]

[tool.uv.sources]
datalab-jupyter = { path = "dev-repos/datalab-jupyter", editable = true }
```

Run `uv run invoke dev.install` from `pydatalab/` after provider changes and
restart or rebuild the datalab API.

HTTPS is required except for loopback URLs. For a trusted, temporary
non-production deployment that must use another plain-HTTP address, set
`PYDATALAB_TOOLS__ALLOW_INSECURE_HTTP=true`. The core and companion Compose
files forward it to the API and Hub. Also set the browser-facing datalab API URL:

```shell
export PYDATALAB_TOOLS__ALLOW_INSECURE_HTTP=true
export DATALAB_JUPYTER_BROWSER_API_URL='http://preview.example.test/api'
```

This setting lets the datalab API accept plain-HTTP launch and callback URLs
from installed standalone tools and enables the Jupyter browser handoff over
HTTP. The usual authentication and authorization checks still apply. HTTP can
expose handoff codes, tool access tokens, and user data, so use HTTPS in
production.
