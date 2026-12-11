# actions

This repository contains the resources related to GitHub Actions.

## Actions

### delete-ghcr-image

Deletes the image that one tag of a ghcr.io package of the `scalar-labs` organization points to, including the platform and attestation manifests of a multi-platform image.

Pushing a tag that already exists, such as `-SNAPSHOT`, moves the tag and leaves the previous image behind untagged. Call this action right before the push to delete the previous image instead.

```yaml
jobs:
  version:
    outputs:
      version: ${{ steps.version.outputs.version }}
    steps:
      # ...set the output `version`, for example to 4.0.0-SNAPSHOT...
  push:
    needs: version
    permissions:
      contents: read
      packages: write
    concurrency:
      group: push-snapshot-scalardl-ledger-${{ needs.version.outputs.version }}
    steps:
      # ...log in to ghcr.io and build the image...
      - uses: scalar-labs/actions/delete-ghcr-image@main
        with:
          package: scalardl-ledger
          tag: ${{ needs.version.outputs.version }}
      # ...push the image...
```

| Input | Description |
|---|---|
| `package` | Name of the ghcr.io package (container image), for example `scalardl-ledger`. |
| `tag` | Tag of the image to delete, for example `4.0.0-SNAPSHOT`. It must end with `-SNAPSHOT`; any other tag fails the step, so that the tag of a release is not deleted by mistake. |

The action uses `GITHUB_TOKEN`: the calling job must have `packages: write`, and the calling repository must have the Admin role in the settings of the package (Manage Actions access). The job must be logged in to ghcr.io before this step.

The step succeeds only if everything goes as expected. Anything else fails the step, so the push after it does not run, and a person takes it from there; the action does not try to recover by itself. If a deletion fails halfway, the tag exists but cannot be pulled until the job is run again or the next commit is pushed.

The action can be used once the package exists and has at least one tag other than the one to delete. The step fails if the package does not exist yet, and GitHub refuses to delete the last tagged version of a package, which leaves the tag in a state where it cannot be pulled. So push to a new package without this action until the package has another tag, such as the tag of a release, and grant the calling repository the Admin role in the settings of the package.

The action has not been tested in a job that runs in a container (`jobs.<job_id>.container`). The path of its script may not resolve inside the container.

Runs that push the same tag must not overlap. If another run pushes the tag while this action runs, this action can delete manifests that the new image shares with the previous one. The tag then exists but cannot be pulled, and no step fails. The action cannot prevent this by itself, so set a concurrency group on the calling job as in the example:

- Make the group name out of the package and the tag, for example `push-snapshot-<package>-<tag>`, or `push-snapshot-<tag>` for a job that pushes the tag to several packages. Two runs that push the same tag then always share a group, whatever ref they run on. A name that contains `github.ref` or another value of the run instead of the tag does not keep apart two runs that push the same tag from different refs.
- Compute the tag in an earlier job and pass it with `needs`, as in the example. The `concurrency` of a job can use the `needs` context; the `concurrency` of a workflow cannot.
- Every job of the repository that pushes the tag must use the same group name.
- Do not use one group for different tags, for example one group per package. GitHub keeps only one pending job per group and cancels the pending job that is already there when another one arrives. When the pushes of three branches come close together, one of them is cancelled, a cancelled job is not shown as a failure, and the snapshot of that branch stays old until its next push.
- Runs that push different tags to the same package can overlap with this. A run can then miss a version in the list of versions while another run deletes versions; the previous image stays behind without a tag, and `check-ghcr-untagged-images` counts it.
- A concurrency group only covers the runs of one repository. A tag must not be pushed from more than one repository.

See the comments in [delete-ghcr-image/action.yml](delete-ghcr-image/action.yml) for the behavior and the limits.

### check-ghcr-untagged-images

Counts the leftover versions of a ghcr.io package of the `scalar-labs` organization and fails if there are `threshold` or more of them. A leftover version is a package version that has no tag and that no tagged version references. The action only reads and deletes nothing.

```yaml
jobs:
  check:
    permissions:
      contents: read
      packages: read
    steps:
      # ...log in to ghcr.io...
      - uses: scalar-labs/actions/check-ghcr-untagged-images@main
        with:
          package: scalardl-ledger
          threshold: 50
```

| Input | Description |
|---|---|
| `package` | Name of the ghcr.io package (container image), for example `scalardl-ledger`. |
| `threshold` | The step fails if the number of leftover versions is equal to or greater than this value. A positive integer of at most 9 digits. |

| Output | Description |
|---|---|
| `count` | Number of leftover versions. |

The step also fails, without a count, if the list of versions or the manifest of a tagged version cannot be read. Run the check again then.

See the comments in [check-ghcr-untagged-images/action.yml](check-ghcr-untagged-images/action.yml) for the details.
