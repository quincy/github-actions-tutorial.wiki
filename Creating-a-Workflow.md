To create a workflow, we need to add a YAML file to the `.github/workflows` directory in our repository.

Start by [creating a fork of this repository](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo).

In your fork, create the `.github/workflows` directory, and then add a file named `first-workflow.yaml` with the following content.

```yaml
# This is a basic workflow to help you get started with Actions

name: CI

# Controls when the action will run. 
on:
  # Triggers the workflow on push or pull request events but only for the main branch
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  # This workflow contains a single job called "build"
  build:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
      # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
      - uses: actions/checkout@v2

      # Runs a single command using the runners shell
      - name: Run a one-line script
        run: echo Hello, world!

      # Runs a set of commands using the runners shell
      - name: Run a multi-line script
        run: |
          echo Add other actions to build,
          echo test, and deploy your project.
```

This is a Workflow from Github's own [starter-workflows](https://github.com/actions/starter-workflows/blob/c59b62dee0eae1f9f368b7011cf05c2fc42cf084/ci/blank.yml) repository.

Commit and push this change to Github.  Now visit the Actions tab from your main repository page on Github.  You can see the Workflow running in response to the commit you just pushed.

You've just created your first Workflow.  It doesn't do anything useful, yet, but we'll fix that shortly.

Continue learning by [Building Pull Requests on Creation](Building-Pull-Requests-on-Creation).