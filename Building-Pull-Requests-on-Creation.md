Next, we'll setup a Workflow to build the project whenever a Pull Request is created.  Create a new local branch named `build-on-pr`.

```bash
git checkout -b build-on-pr
```

Create a new workflow file named `build-new-pr-with-maven.yaml` with the following content.

```yaml
name: Build new PR with Maven

on:

  pull_request:
    branches: [ main ]

jobs:
  build_pr:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2
    - name: Set up JDK 1.8
      uses: actions/setup-java@v1
      with:
        java-version: 1.8
    - name: Build with Maven
      run: mvn -B package --file pom.xml
```

In our new Workflow we start with the `actions/checkout@v2` Action.  Actions that start with `actions/` are from the [Github Actions](https://github.com/actions) repository.  Since these are provided by Github, it's pretty safe to assume tags aren't going to be changed, so it's okay to depend on a `tag` version.  For Actions provided by the community, however, you should always depend directly and a `SHA` in order to prevent having the Action changed to do something malicious.

Next, we make sure that the Java SDK is available, since we're targeting the JVM with this project, using the [`actions/setup-java@v1`](https://github.com/actions/setup-java) Action.

Finally we're ready to build the project by defining an Action directly in the Workflow with the `run` keyword.  We can use `run` to run any arbitrary commands in a Workflow step.  If you find you're repeating the same `run` Actions over and over again in your repositories, you should really consider defining them in a reusable Action instead.

Commit this change and push the branch to Github.

```
git commit -am 'Create workflow to build Pull Requests'
git push -u origin HEAD
```

Visit your Github forked repository and create the Pull Request with the `main` branch as the merge target.  Now, if you visit the Actions tab in the repository you will see that your new Workflow is being run.

Continue learning by [Uploading an Artifact to Github Packages](Upload-an-Artifact-to-Gtihub-Packages).