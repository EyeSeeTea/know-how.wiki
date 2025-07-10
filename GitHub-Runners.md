To perform actions (unit-tests, building, etc) GitHub offers free tier runners, but they are quite slow.

To get better performance we have a self-hosted one.

[Differences between GitHub-hosted and self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners#differences-between-github-hosted-and-self-hosted-runners)

## Self-hosted Install
**Warning: Keep in mind that a runner installed in a system will execute different commands, sometimes as sudo when setting up an apt package, node, etc.**

The runner can be created for a specific repository or for a organization.

[Adding a self-hosted runner to an organization](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners#adding-a-self-hosted-runner-to-an-organization)

[Adding a self-hosted runner to a repository](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners#adding-a-self-hosted-runner-to-a-repository)

Following the instructions of the link for a repository, for linux we get:
```
# Use the commands from https://github.com/[ORG]/[REPO]/settings/actions/runners/new to get the latest version of the runner package
# Create a folder
$ mkdir actions-runner && cd actions-runner

# Download the latest runner package
$ curl -o actions-runner-linux-x64-[VERSION].tar.gz -L https://github.com/actions/runner/releases/download/v[VERSION]/actions-runner-linux-x64-[VERSION].tar.gz

# Optional: Validate the hash
$ echo "[HASH]  actions-runner-linux-x64-[VERSION].tar.gz" | shasum -a 256 -c

# Extract the installer
$ tar xzf ./actions-runner-linux-x64-[VERSION].tar.gz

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

## Deploy Runner in a docker

Its possible to use a docker to host the runner, that way we keep the workflows separated from the underlying system.

Docekrfile for the docker image:
```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y zip curl vim git sudo jq unzip iputils-ping \
    libkrb5-3 zlib1g libssl3 libicu74 liblttng-ust1 && \
    apt-get clean

RUN curl -fsSL https://deb.nodesource.com/setup_18.x | bash - && \
    apt-get install -y nodejs && \
    npm install -g yarn@1.22.19

RUN useradd -m runner && \
    usermod -aG sudo runner && \
    echo "runner ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/runner && \
    chmod 0440 /etc/sudoers.d/runner

WORKDIR /home/runner

ENV RUNNER_VERSION=2.325.0
RUN curl -O -L https://github.com/actions/runner/releases/download/v${RUNNER_VERSION}/actions-runner-linux-x64-${RUNNER_VERSION}.tar.gz && \
    tar xzf actions-runner-linux-x64-${RUNNER_VERSION}.tar.gz && \
    rm actions-runner-linux-x64-${RUNNER_VERSION}.tar.gz

RUN chown -R runner:runner /home/runner
USER runner

ARG GITHUB_URL=https://github.com/EyeSeeTea
ARG GITHUB_TOKEN=PLACEHOLDER
ARG RUNNER_NAME="test-runner"
ARG RUNNER_LABELS="docker,ubuntu24"

RUN ./config.sh \
    --url $GITHUB_URL \
    --token $GITHUB_TOKEN \
    --name $RUNNER_NAME \
    --unattended \
    --replace \
    --labels $RUNNER_LABELS

ENTRYPOINT ["./run.sh"]
```

The `ARG`s can be replaced at build time:
```bash
docker build -t [IMAGE-NAME] --build-arg GITHUB_URL=https://github.com/EyeSeeTea --build-arg GITHUB_TOKEN=[TOKEN] --build-arg RUNNER_NAME=[SOME-NAME] --build-arg RUNNER_LABELS=["label1,label2"] .
```

This will create an image that is already registered, meaning you don't need a new token each time you restart it.
If its needed the image can be rebuild with a new token to "reinstall" and expired runner keeping the same name and labels.

Once the docker is running check the logs with:
```bash
 docker logs [IMAGE-NAME] -f
```
It should show a connection confirmation and a list of jobs received.

## Related GitHub docs

For more info about defining workflows:

[About workflows](https://docs.github.com/en/actions/using-workflows/about-workflows)

[Using self-hosted runners in a workflow](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/using-self-hosted-runners-in-a-workflow)

[Monitoring and troubleshooting self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/monitoring-and-troubleshooting-self-hosted-runners)

After confirming that the runner works we can "persist" it as a service:

[Configuring the self-hosted runner application as a service](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/configuring-the-self-hosted-runner-application-as-a-service?platform=linux)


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