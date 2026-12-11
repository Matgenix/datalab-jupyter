# datalab-jupyter

`datalab-jupyter` makes JupyterLab available as a standalone tool in datalab
and configures the Jupyter user servers that JupyterHub starts.

- **Users:** follow [Using JupyterLab](#using-jupyterlab) below.
- **Deployment administrators:** follow [INSTALL.md](INSTALL.md) for the managed
  Compose path, external JupyterHub alternative, configuration, upgrades, and
  security boundaries.
- **Developers:** see [Development](#development) and datalab's generic
  [standalone tool guide](https://docs.datalab-org.io/en/latest/plugin-development/standalone-tool-plugin/).

## Using JupyterLab

### Open a working environment

Sign in to datalab, click **Tools**, and choose **JupyterLab**. The Hub starts or
reconciles your user server and opens JupyterLab. Each Python notebook and Jupyter
console preloads:

```python
datalab  # authenticated datalab_api.DatalabClient
current_user  # launch-time tool context (user ID, display name, role, groups)
```

Use `datalab` to access only the data available to your datalab account. The
delegated role is always `user`, even when a datalab administrator launches the
tool.

### Open selected items in a notebook

1. Select 1–20 rows in Samples, Inventory, Equipment, or the items in a
   collection.
2. Choose **Open in notebook** from the **Actions** menu.
3. Wait for JupyterLab to create a notebook with a dedicated kernel and run its
   visible initialization cell.

The cell defines:

```python
selected_item_refcodes  # ordered immutable refcodes from the table
selected_items  # item dictionaries accessible to the current user
selected_item_errors  # refcodes that could not be loaded
```

You can edit and rerun the cell. It does not run automatically after a kernel
restart. A normal launch from **Tools** does not create a notebook or define
these selection variables.

### Sessions and files

Launching JupyterLab again can keep your running user server when datalab
reuses its tool access token. When the stored token has one hour or less
remaining, the Hub asks whether to **Extend Datalab access and open JupyterLab**
or **Continue without extending**. Renewal can extend the delegated tool session
for up to 24 hours from the relaunch, within seven days of the session's creation.
If the confirmation expires or reports that access changed, return to datalab
and launch JupyterLab again.

**Continue without extending** reuses an eligible token with at least ten
minutes remaining. If datalab issues a new token, the Hub replaces the user
server. When the Hub can verify that the running server has the reused token,
it keeps that server, its kernels, terminals, and unsaved in-memory state.
A Hub restart can require one server replacement.

The Hub account is bound to the immutable datalab user authorized during the
launch. To switch datalab accounts in one browser profile, first sign out of
JupyterHub and then launch JupyterLab from the other datalab account. A launch
never switches an existing Hub account automatically. One browser cookie
context can have one outstanding launch; starting another makes the older
callback fail and require relaunch.

Each successful launch opens a new JupyterLab workspace with its own browser
layout. All your workspaces share one user server. **Open in notebook**
launches also create a notebook, kernel, and Jupyter session on that server.

| Object | Per launch? | Isolation model |
|---|---:|---|
| User server/container | No, one default server per datalab user | Shared process and resource boundary |
| Persistent volume/files | No | Shared |
| JupyterLab workspace | Yes | Browser layout only |
| Notebook, kernel, and Jupyter session | Yes, for **Open in notebook** launches | Separate kernel on the shared user server |

Use JupyterLab's **Running Terminals and Kernels** panel when you want to inspect
or stop accumulated kernels and terminals. Workspaces are not automatically
discovered or cleaned up by this integration, and opening the same notebook in
two workspaces does not provide kernel isolation.

The Hub performs one controlled replacement when the token is fresh, invalid,
too close to expiry for a non-renewing launch, belongs to another API, or cannot
be verified against the running server. Persistent files survive a replacement,
but running and unsaved state does not. Credential extension does not extend the
Hub login cookie or reset the server idle timeout or maximum age. A server may
keep computing after credential expiry while new datalab API calls fail. Save
important work regularly and relaunch if a datalab request reports HTTP 401.

The managed image includes SciPy, pandas, Matplotlib, seaborn, ipywidgets,
lmfit, uncertainties, Pint, openpyxl, h5py, tqdm, and a compatible NumPy.
Deployment administrators may provide a different single-user image.

Contact the deployment administrator if JupyterLab is absent from
**Tools → All tools** or the Hub fails to start.

## Integration overview

The distribution has three independently installable components:

- `datalab-jupyter[plugin]`: the concrete `jupyter` tool provider in the datalab
  API environment;
- `datalab-jupyter[hub]`: the datalab authenticator in JupyterHub; and
- `datalab-jupyter[server]`: Jupyter Server and IPython integration in each user
  environment.

The tool provider issues a **launch code**. JupyterHub sends the launch code
and PKCE `S256` challenge to datalab's browser authorization route. It keeps
the verifier in a five-minute, signed, HttpOnly callback cookie. datalab
checks the signed-in user and returns an **authorization code**. The Hub
exchanges that code with the verifier and client credentials. An existing
Hub login supplies the expected immutable datalab user ID. The Hub stores
the tool access token and expiry in encrypted authentication state and
injects the token into the matching user server.

For **Open in notebook**, the provider also returns a **selection code**,
carried in the `notebook_launch_code` field. The user server redeems it with
its tool access token to get the selected item refcodes and load the items
through the datalab API. Browser handoff pages clear codes from URL fragments
and submit them in same-origin POST requests. The Jupyter pages use XSRF
protection.

The Hub serializes authorization code exchanges to avoid persisting stale or
revoked authentication state during concurrent launches. See the queue limits
and proxy settings in [INSTALL.md](INSTALL.md#5-configure-the-reverse-proxy).

Provider, Hub, and server versions must be upgraded together. Installation does
not itself start JupyterHub; the deployment chooses either the managed companion
Compose file or a compatible external Hub. The complete operational and
security contract is in [INSTALL.md](INSTALL.md).

## Development

Install and test the provider separately when only the datalab integration is
needed:

```shell
uv sync --extra plugin --group plugin-dev --dev
```

Install the Hub and user-server integrations together when testing the full
handoff:

```shell
uv sync --extra hub --extra server --dev
```

Run the repository checks and build the distribution:

```shell
uv run pytest
uv run pre-commit run --all-files
uv build
```

The `plugin-dev` dependency group supplies the datalab core API for isolated
provider development. Do not release one component independently: browser
handoff and user-server lifecycle changes require an atomic version across the
provider, Hub, and server extras.
