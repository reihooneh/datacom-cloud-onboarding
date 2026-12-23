# Datacom cloud onboarding

A first GitHub Actions workflow, built for Task 2 of Datacom's Introduction to Cloud job simulation on Forage.

In the scenario, WCD Bank wants a "big red button" that deploys a virtual machine for a contractor. This repo practises the button part. It does not connect to Azure or create any machines.

## What the workflow does

The file is [`.github/workflows/github-actions-demo.yml`](.github/workflows/github-actions-demo.yml). It runs on every push, or when someone clicks **Run workflow** in the Actions tab.

1. Prints what started the run, the branch and the runner's operating system.
2. Checks out the repository and lists its files.
3. Prints a practice deployment message for the contractor you name.
4. Prints the job status, even if an earlier step fails.

## Variables used

| Variable | Scope | Who can read it |
|---|---|---|
| `CLIENT` | Workflow | Every job |
| `TARGET_ENVIRONMENT` | Job | Every step in that job |
| `CONTRACTOR` | Step | That step only |
| `GITHUB_REF_NAME`, `RUNNER_OS` | Default | Set by GitHub for every run |

## Run it by hand

Open **Actions**, choose **GitHub Actions Demo**, click **Run workflow**, type a contractor name and start the run.
