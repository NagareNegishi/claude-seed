# Host setup history

The seed and every project built from it first ran with the repo on Windows
(`C:\`) and Docker Desktop. From 2026-12-18 the repos move to the WSL filesystem,
then to Docker Engine in WSL. This file records both setups so the old one can
be rebuilt and the new one checked against it.

Why: with the repo on `C:\`, the container sees it through a 9p bind mount. In
Cove, a test run spent about 65 s transforming files on 9p against 11 s on
ext4. Docker: "Performance is much higher when files are bind-mounted from the
Linux filesystem, rather than accessed from the Windows host filesystem"
(https://docs.docker.com/desktop/features/wsl/best-practices/).

The full move plan and step-by-step instructions live in Cove:
`Nagi-docs/plans/wsl-repo-move/` (`plan.md`, `other-repos.md`,
`other-repos-after-desktop.md`).

## Windows side (until 2026-12-18)

- Repo on `C:\`, opened in VS Code on Windows, container run by Docker Desktop.
- The workspace reaches the container as a 9p bind mount (`df -T /workspaces`
  shows `9p`).
- Compose workspace mounts carry `:cached`.
- Stacks with a Node frontend put `node_modules` on named volumes to keep it off
  9p, with a `chown` or a setup script because new volumes start root-owned.
- Claude login lives in the `claude-credentials` volume, filled from PowerShell
  (`docs/reference/new-machine-setup.md`).
- Windows git needs `core.autocrlf input` so `.sh` files keep LF
  (`docs/reference/new-machine-setup.md`).
- `docs/reference/Dev Containers.md` assumes Docker Desktop is running.

Snapshot:

- `examples/stack/docker-desktop/`: the stack setups as they ran.
- Commit `c733bb7`: the seed's own `.devcontainer/` before the move.

## WSL side (from 2026-12-18)

- Repo at `~/REPOS/<repo>` in the Ubuntu distro, same folder name as before
  (the workspace path is `/workspaces/${localWorkspaceFolderBasename}`).
  Opened with `code .` from Ubuntu, then Rebuild Container.
- Git, npm and tests run only in WSL or the container. Windows only browses
  through `\\wsl.localhost\Ubuntu\home\<user>\REPOS\`.
- No `:cached` on workspace mounts.
- No `node_modules` named volumes or the scripts that set them up.
- Stage 1: still Docker Desktop, with its WSL integration.
- Stage 2: Docker Engine installed in the distro, Docker Desktop removed.
  Desktop's volumes don't carry over, so `claude-credentials` is rebuilt by
  signing in again. Docker Desktop's interface is replaced by the VS Code
  Container Tools extension (`ms-azuretools.vscode-containers`) in a WSL window.

Snapshot:

- `examples/stack/wsl/`: the stacks edited for this side. Reference only,
  never tested.

Still Windows-side, to update once stage 2 is done on this repo:
`docs/reference/new-machine-setup.md`, `docs/reference/Dev Containers.md`.
