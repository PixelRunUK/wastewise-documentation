# CI/CD & Deployment

## Overview

The deployment is automated through a single GitHub Actions workflow,
`deploy-prod.yml`, triggered on every push to the `prod` branch.

It builds whichever of the frontend and backend changed since the last
successful deployment, and deploys each directly onto the same
IIS-hosted Azure VM described in the [Application
Overview](backend/Overview.md), using a **self-hosted GitHub Actions
runner** installed on that VM.

The Backend deployment goes through `dotnet publish` and IIS, not
through the `Dockerfile`/`docker-compose.yml` present in the
repository.



```mermaid
flowchart TD
    Push["push to prod branch"]
    Changes["changes job<br/>diff against last-deployed-prod tag<br/>(or force all, on first run)"]

    Push --> Changes

    Changes -->|frontend changed| BuildFE["build-frontend<br/>npm ci && npm run build"]
    Changes -->|backend changed| BuildBE["build-backend<br/>dotnet publish win-x64"]

    BuildFE --> ArtifactFE["artifact: react-build"]
    BuildBE --> ArtifactBE["artifact: backend-publish"]

    ArtifactFE --> DeployFE["deploy-frontend (self-hosted)<br/>copy to C:\\inetpub\\wwwroot\\wastewise\\frontend\\"]
    ArtifactBE --> DeployBE["deploy-backend (self-hosted)<br/>stop wastewise app pool →<br/>copy to C:\\inetpub\\wwwroot\\wastewise\\api\\ →<br/>start wastewise app pool"]

    DeployFE --> Tag["tag-deployment<br/>move last-deployed-prod tag to this commit"]
    DeployBE --> Tag

    style DeployFE fill:#e8f4fd,stroke:#4a90c4
    style DeployBE fill:#e8f4fd,stroke:#4a90c4
```


## Trigger & Concurrency

The workflow runs on `push` to `prod`.

A `concurrency` group (`deploy-prod`, `cancel-in-progress: false`)
ensures that if a new push arrives while a deployment is already
running, the new run waits its turn rather than cancelling the one in
progress.

## Change Detection

The `changes` job decides which parts of the repository need to be
rebuilt. It compares the current commit against a Git tag,
`last-deployed-prod`, using `dorny/paths-filter` to check whether
anything under `frontend/**` or `backend/**` changed since that
tag.

If the tag does not exist yet (the very first run of this pipeline),
both frontend and backend are force-built regardless of changed
paths.

In summary: a change touching only the backend does not trigger a
frontend rebuild/redeploy, and vice versa.

## Deploy Jobs

Both deploy jobs run on `self-hosted`, meaning they execute directly
on the production VM itself rather than on a GitHub-hosted runner, and
they manipulate the local filesystem and local IIS configuration
directly.

No manual login to the VM is required.

**`deploy-frontend`**:
- downloads the `react-build` artifact.
- It clears `C:\inetpub\wwwroot\wastewise\frontend\*`
- It copies the new build into its place.
- It finally removes the temporary download folder.

**`deploy-backend`**:
- downloads the `backend-publish` artifact.
- It stops the IIS application pool named `wastewise` (polling its
 state via the `WebAdministration` PowerShell module, up to a
 60-second timeout).
- It copies the new backend build into
 `C:\inetpub\wwwroot\wastewise\api\`.
- It restarts the same application pool (again polling up to
  60 seconds).
- Finally, itcleans up the temporary download folder.

These paths make it apparent the site layout on the VM: the frontend
and backend are deployed as two separate folders under a shared
`wastewise` site (`...\wastewise\frontend\` and `...\wastewise\api\`),
backed by a single IIS application pool, `wastewise`.

Only the backend deployment step needs to stop and restart.

## Deployment Tagging

The final job, `tag-deployment`, force-moves the `last-deployed-prod`
tag to the current commit and pushes it, but only if the deployment
actually succeeded: it requires that `deploy-frontend` and
`deploy-backend` each either succeeded or were skipped, and that at
least one of them actually succeeded (guarding against a run where
change detection skipped both, which should not normally happen given
the first-run force-deploy behavior).

This tag is what the next run's `changes` job diffs against, making
each deployment's set of changed paths relative to the last one that
actually completed, not just the last one that ran.

