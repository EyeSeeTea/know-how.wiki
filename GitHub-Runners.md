To perform actions (unit-tests, building, etc) GitHub offers free tier runners, but they are quite slow.

To get better performance we have a self-hosted one.

[Differences between GitHub-hosted and self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners#differences-between-github-hosted-and-self-hosted-runners)

## Self-hosted Install
The runner can be created for a specific repository or for a organization.

[Adding a self-hosted runner to an organization](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners#adding-a-self-hosted-runner-to-an-organization)

[Adding a self-hosted runner to a repository](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners#adding-a-self-hosted-runner-to-a-repository)

Following the instructions of the link for a repository, for linux we get:
```
# Use the commands from https://github.com/[ORG]/[REPO]/settings/actions/runners/new to get the latest version of the runner package
# Create a folder
$ mkdir actions-runner && cd actions-runner

# Download the latest runner package
$ curl -o actions-runner-linux-x64-2.312.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.312.0/actions-runner-linux-x64-2.312.0.tar.gz

# Optional: Validate the hash
$ echo "85c1bbd104d539f666a89edef70a18db2596df374a1b51670f2af1578ecbe031  actions-runner-linux-x64-2.312.0.tar.gz" | shasum -a 256 -c

# Extract the installer
$ tar xzf ./actions-runner-linux-x64-2.312.0.tar.gz

# To get a overview of the runner package commands use
$ ./config.sh --help
$ sudo ./svc.sh --help

# Create the runner and start the configuration
$ ./config.sh --url https://github.com/[ORG]/[REPO] --token [TOKEN]

# config.sh will ask us to name and tag the runner

# run it
$ ./run.sh
```

If we already have a workflow defined we can check if it works by running a action.
For more info about defining workflows:

[About workflows](https://docs.github.com/en/actions/using-workflows/about-workflows)

[Using self-hosted runners in a workflow](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/using-self-hosted-runners-in-a-workflow)

After confirming that the runner works we can "persist" it as a service:

[Configuring the self-hosted runner application as a service](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/configuring-the-self-hosted-runner-application-as-a-service?platform=linux)

## Monitoring

[Monitoring and troubleshooting self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/monitoring-and-troubleshooting-self-hosted-runners)

## Troubleshoot

If a runner is kept offline for a while we will need to reinstall it.
To perform this we need to know the token of the runner, which can be found by visiting the repository or organization `settings/actions/runners/new` page.

Once we have the token we need to remove the previous configuration:
```
# if runner was set up as a service
$ sudo ./svc.sh uninstall

# remove runner
$ ./config.sh remove

# config.sh will ask for the runner token
```

After that we can install the runner as described above.