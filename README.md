# sim — Slurm interactive macros

`sim` is a Slurm counterpart to PBS Workbench. It submits a single-node,
single-task allocation that stays alive for interactive work, tracks it
separately from PBS, and provides a monitor, profiles, a JSON API, and optional
Apptainer/VS Code SSH.

## Requirements

On the cluster, you need Python 3.10 or newer, the Slurm client commands
(`sbatch`, `squeue`, `scontrol`, `scancel`, and optionally `sinfo` and `sstat`),
and a shared writable home directory on login and compute nodes.

For SSH and VS Code connections, you also need SSH access from your computer
through the cluster login node to the allocated compute node. VS Code
connections require the Remote - SSH extension.

## 1. Install sim

On a cluster login node, install the latest version directly from GitHub with
[uv](https://docs.astral.sh/uv/):

```sh
uv tool install git+https://github.com/sherntee-detsi/slurm-sim.git
```

Alternatively, install from a local checkout with `uv tool install .` or
`pipx install .`. Ensure the `sim` command is on your `PATH`. To update an
existing uv installation, run:

```sh
uv tool upgrade slurm-interactive-macros
```

For development, run from a checkout with:

```sh
PYTHONPATH=src python -m sim.cli
```

## 2. Configure a profile

Run `sim profile` (or `sim profile NAME`) on the login node to create or edit a
profile. Enter the partition and account required by your site; leaving them
empty uses Slurm's defaults. CPU, memory, walltime, GPU request, Apptainer
image, flags, module, and SSH mode are configurable. Press Enter to retain a value or
`-` to clear it. Profiles are JSON files in `~/.sim/profiles/` and can also be
edited directly.

An Apptainer module is loaded only if specified; otherwise, `apptainer` must
already be available on the compute node. The image must be accessible there.
GPU syntax is passed to Slurm's `--gpus`; site-specific resource settings may
require an alternative configuration not currently exposed by sim. Profile
flags use shell-style quoting, not shell expansion.

## 3. Start and manage an allocation

Start the default profile, or provide a profile name:

```sh
sim start
sim start NAME
```

The monitor shows the job state and, once running, commands for a Slurm shell,
SSH, a tunnel, VS Code, and the container shell. The Slurm shell uses
`srun --overlap`, which requires site and Slurm-version support. Press Enter or
Ctrl+C to leave the allocation running; reopen the monitor with `sim monitor`.

Run `sim list` to show the active job. Run `sim end` or `sim stop` to cancel
it. Only one sim allocation is tracked at a time.

CPU and memory figures are best-effort `sstat` batch-step average CPU and
maximum RSS, not necessarily whole-job usage; they are unavailable when site
accounting does not report them. No site-specific service-unit estimate is
made.

## 4. Connect with SSH or VS Code

Choose `off`, `simple`, or `secure` for SSH mode in the profile. Existing
profiles with `container_ssh: true` continue to use Secure SSH. When editing
JSON directly, set `ssh_mode`; it takes precedence over the legacy
`container_ssh` field.

### Simple SSH (compute node)

Simple SSH follows the [VS-Code-on-SLURM-cluster tunnel script](https://github.com/GabrielTellez/VS-Code-on-SLURM-cluster/blob/main/tunnel_nodex_12.sh):
the job starts `/usr/sbin/sshd -D` on an ephemeral port with `/dev/null` as its
configuration and `~/.ssh/id_rsa` as its host key, and records the port in
the Slurm job comment. An image is not required; if present, SSH still connects
to the compute node, not the container.

On the cluster, create the RSA host key with `ssh-keygen -t rsa -f ~/.ssh/id_rsa`
if it does not already exist. Install your local public key in the cluster
account's `~/.ssh/authorized_keys` using your site's approved procedure. The
login node needs `nc` and `sim` on the PATH for non-interactive SSH commands;
compute nodes need Python 3 and `/usr/sbin/sshd`.
Set up a local SSH login host alias, enable `simple` in the profile, start the
job, and run:

```sh
sim ssh-config --login YOUR_LOGIN_ALIAS
```

Copy the printed `Host sim` block into your **local** SSH configuration before
any general `Host *` rule. The proxy finds the running job by profile name and
its port from Slurm, so the block can be reused for subsequent jobs using that
profile. It refuses to connect if multiple matching jobs exist. Verify the host
key on first connection against `ssh-keygen -lf ~/.ssh/id_rsa.pub` on the
cluster. Connect to `sim` with SSH or VS Code Remote-SSH.
Check the login-node PATH from your computer with
`ssh YOUR_LOGIN_ALIAS sim --version`; if it fails, configure your login shell
to put the sim executable on PATH for non-interactive SSH commands too.
The monitor's `Direct-node VS Code` command instead uses the compute-node
hostname as an SSH target and requires separate direct-node SSH configuration.

**Simple SSH listens on all compute-node interfaces and uses sshd's default
settings**, not sim's restricted Secure SSH configuration. Authentication,
PAM, forwarding, and other policies depend on those defaults; the port is
reachable by others who can reach the node. Confirm this method is permitted
and works with your site's SSH and Slurm policies before enabling it. The
port selection has a small race between finding and binding the port.

### Secure SSH (container)

For Secure SSH, configure local SSH access to the compute node through your
cluster login node, typically using `ProxyJump`. Enable `secure` in a profile
with an image, start the job, and wait for it to become ready.

On the login node, run:

```sh
sim ssh-config
```

Copy the printed `Host sim` block into your **local** SSH configuration, before
any general `Host *` rule. In VS Code, use Remote-SSH to connect to `sim`.
Verify the displayed host-key fingerprint on first connection, and regenerate
the SSH configuration block after starting another job.

The container uses your cluster account's `~/.ssh/authorized_keys`. Install
your public key using your site's approved procedure and ensure SSH permissions
are correct. Never copy a private key to the cluster.

## 5. Finish or troubleshoot

Follow your site's rules about SSH sessions and verify that interactive
processes remain in the allocation's Slurm cgroup. Container and registry
failures are reported in the job log.

If `sbatch` times out or returns an unexpected response, the submission may
have succeeded. sim keeps `current.json` marked as unresolved and refuses to
submit or cancel another job. Inspect your Slurm queue and the file under
`SIM_HOME`, resolve any submitted job, and only then remove the unresolved
`current.json` manually. Scheduler errors never cause sim to forget a tracked
job.

The default state directory is `~/.sim`, separate from PBS Workbench and the
source checkout. Set `SIM_HOME` to an absolute, private, shared directory to
change it. The directory must be owned by you and inaccessible to other users.
Job logs are in `$SIM_HOME/logs` (or `~/.sim/logs`).

## Apptainer and VS Code container requirements

The included `containers/vscode.def` can be built with a site-supported
Apptainer build method. A custom image needs Python 3 at `/usr/bin/python3`,
`/usr/sbin/sshd`, `ssh-keygen`, `/run/sshd`, Bash, tar, curl or wget, compatible
system libraries, and the user's account and login shell. `$HOME` is bound into
the instance. If `SIM_HOME` is outside `$HOME`, it must also be bind-mounted
into the image.

The unprivileged listener binds to compute-node loopback, but other users on
the node can reach it. It uses public-key authentication and **`UsePAM no`**:
it does not enforce host PAM/MFA or session policies. Confirm this is allowed
by your administrators, that SSH forwarding is enabled, and that container
SSH sessions remain in the Slurm cgroup.

## JSON API

`sim api info`, `sim api start [PROFILE]`, `sim api end`,
`sim api list-profiles`, and `sim api version` emit `{"output": ...}`.
Errors return `{"error": "...", "output": []}` and a nonzero exit status. Use
`sim api --timeout SECONDS ...` to adjust the scheduler command timeout. API
start does not open the monitor. Usage fields may be `null`.

This implementation has not been validated against every Slurm site or a live
container-enabled cluster; partitions, accounting, SSH, and cgroup policies
vary by site.
