## [GitHub Enterprise Self Hosted Runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners):

- We currently have a VM: dev00032097.esri.com that manages the Solution Teams Self Hosted Runners. Contact Mike Tschudi or Ryan Cosby if need access to this machine
- A self hosted runner is basically a windows service that listens for jobs from GitHub Actions in Devtopia and then runs the jobs
- When you setup a self hosted runner it guides you through steps to create a directory on the VM:
![image](https://devtopia.esri.com/WebGIS/solutions-development-support/assets/1737/c73cd346-00af-42a5-b438-bdf52521b2a9)
- We currently have runners setup for the following repos: \
https://devtopia.esri.com/WebGIS/solutions-government \
https://devtopia.esri.com/WebGIS/solutions-enablement \
https://devtopia.esri.com/WebGIS/solution-deployment-apps \
https://devtopia.esri.com/WebGIS/solutions-development-support 
- You can add a self hosted runner to a repo by going to Settings > Actions > Runners > New self-hosted runner
This will give you the steps you need to perform on our VM to setup the self hosted runner
- Note: Occasionally GitHub Enterprise (Devtopia) gets updated and may cause our self hosted runners to become incompatible. I found its easiest in this case to just remove delete the current hosted runner, and just create a new one that is compatible.
- Self Hosted Runners can run multiple actions from the same repo. It doesn't necessarily need to be a 1 to 1 relationship

[GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions):
- When a runner is triggered by an event in GitHub it attempts to run the action by looking at the YAML file and any corresponding code belonging with the action. That action code can live in a few places:
1. [Directly in Repo that the actions will be based from](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-using-an-action-in-the-same-repository-as-the-workflow) - Similar to what we've done with this repo: https://devtopia.esri.com/WebGIS/solutions-development-support/tree/main/.github
2. [In another repo within your GitHub Organization](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-using-an-action-inside-a-different-private-repository-than-the-workflow)
3. At the GitHub Enterprise level - has to be managed by Enterprise Admins
4. In a GitHub.com repo - has to be allowed by enterprise admins \

As it stands right now we are only doing Option #1 on the solutions team

## YAML scripts

Example:
```yaml
name: Pull Request Testing
on: [push, pull_request]

jobs:
  testing:
    name: Test Deployment App
    runs-on: self-hosted
    defaults:
      run:
        working-directory: deploy

    steps:
    - name: Check out repository
      uses: actions/checkout@v4

    - name: Set up Node
      uses: actions/setup-node@v4
      with:
        node-version: "22"

    - name: Set up project
      run: npm install

    - name: Run tests
      run: |
        npm run lint
        npm run test:ts
```

Here are links from the script into the [YAML file syntax doc](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions):

* [name](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#name): Pull Request Testing
* [on](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#on): [push, pull_request] _runs for each push and pull request_
* [jobs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobs):
  * [testing](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_id): _job id_
    * [name](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idname): Test Deployment App
    * [runs-on](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idruns-on): self-hosted
    * [defaults](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_iddefaults):
      * [run](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_iddefaultsrun):
        * [working-directory](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_iddefaultsrunworking-directory): deploy
    * [steps](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idsteps):  
      * [- name](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsname): Check out repository
      * [uses](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsuses): actions/checkout@v4
      * [- name](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsname): Set up Node
      * [uses](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsuses): actions/setup-node@v4
      * [with](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepswith):
        * node-version: "22"
      * [- name](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsname): Set up project
      * [run](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsrun): npm install
      * [- name](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsname): Run tests
      * [run](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsrun): |
        * npm run lint
        * npm run test:ts

`steps` is an array, and each element of the array begins with a dash. E.g., above, the first element of `steps` has two items: `name` and `uses`; the second element has three items: `name`, `uses`, and `with`.

The step name is used as a heading in the Actions console output, which you can get to via the Actions tab:

> ![image](https://devtopia.esri.com/WebGIS/solutions-development-support/assets/412/e90e4d8d-1dbb-4e78-b852-993ed564dc62)

> ![image](https://devtopia.esri.com/WebGIS/solutions-development-support/assets/412/7db011d8-6524-4e00-8285-117fe96611a7)

The "|" after `run` is a [literal scalar](https://yaml.org/spec/1.2.2/#literal-style): "Inside literal scalars, all indented characters are considered to be content, including white space characters."

This example uses `working-directory` because the folder that we wish to test is one level down from the top, which is where the script normally starts.

## Debugging options

Sometimes it is difficult to determine the [GitHub context](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/accessing-contextual-information-about-workflow-runs#about-contexts) of a particular action. GitHub documentation broadly describes context properties because they can vary depending on the type of event that triggered a workflow. A shortcut for viewing the GitHub context structure is by [dumping to the log](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/accessing-contextual-information-about-workflow-runs#example-printing-context-information-to-the-log) for debugging.

Example:
```yaml
name: Context testing
on: pull_request

jobs:
  dump_contexts_to_log:
    runs-on: self-hosted
    steps:
      - name: Dump GitHub context
        env:
          GITHUB_CONTEXT: ${{ toJson(github) }}
        run: echo "$GITHUB_CONTEXT"
```
This will print a json structure to the log which can be explored. For example the above strategy was used to determine that on a `pull_request` event, the hash for the target branch can be retrieved using `${{ github.event.pull_request.base.sha }}`. Conversely the hash of the last commit on the branch to be merged can be retrieved using `${{ github.event.pull_request.head.sha }}`