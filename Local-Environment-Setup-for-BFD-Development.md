# BFD Development Setup Guide

In order to develop and run BFD locally, there are a number of required pieces of software that will need to be installed. This guide intends to walk through the installation steps for that software in order to quickly get you up to speed on contributing to BFD.

## macOS Instructions

Contributors to BFD primarily use macOS.
Naturally, this document focuses on configuration for the macOS platform, darwin/arm64.

### Homebrew

Homebrew is a command line tool for easily downloading and installing scripts, software, and artifacts.

Install it by running the following in your terminal:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Homebrew allows very easy installation of things with simple commands like `brew install X` where X is the name of the software/package/installation you want to download. Homebrew will be used for many of the installation instructions in this guide, since it simplifies the installation process.

### Java

BFD is deployed on [Amazon Corretto](https://aws.amazon.com/corretto/).
While corretto is _just_ another distribution of the OpenJDK, it makes sense that contributors also use the same OpenJDK distribution in their local as BFD does in production.
There are a number of ways to install this on your machine.
Here are two options:

- [Install from the official user guide](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/macos-install.html#macos-install-instruct)
- Use [the `corretto` homebrew cask](https://formulae.brew.sh/cask/corretto): `brew install --cask corretto`

#### Setting JAVA_HOME

After installing Java 25, set your JAVA_HOME environment variable in the terminal:

```sh
# If Amazon Corretto 25 is installed via the macOS JDK installer
export JAVA_HOME=$(/usr/libexec/java_home -v 25)
export PATH="$JAVA_HOME/bin:$PATH"

# Verify the installation
java -version
mvn -v
```

If you installed Corretto using a package that created a JVM under `/Library/Java/JavaVirtualMachines/`, you can set `JAVA_HOME` directly:

```sh
export JAVA_HOME=/Library/Java/JavaVirtualMachines/amazon-corretto-25.jdk/Contents/Home
export PATH="$JAVA_HOME/bin:$PATH"
```

**Tip:** Add these export commands to your `~/.zshrc` or `~/.bash_profile` to make them permanent.

### Maven

Maven is used to manage building the application and artifacts/dependencies. Installing it is easy:

`brew install maven`

Once installed you can test it with `mvn -version` which should look something like this:

![image](https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/1af1b89a-476e-4044-bdc4-24dab1bc0a86)

#### Maven Toolchains Configuration

You'll need to configure your maven toolchain to point to your recently installed **Java 25 SDK**. Configure your `~/.m2/toolchains.xml` file to look like the following:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<toolchains>
  <!-- JDK toolchains -->
  <toolchain>
    <type>jdk</type>
    <provides>
      <version>25</version>
    </provides>
    <configuration>
      <jdkHome>/Library/Java/JavaVirtualMachines/amazon-corretto-25.jdk/Contents/Home</jdkHome>
    </configuration>
  </toolchain>
</toolchains>
```

**Note:** Update the `<jdkHome>` path to match your actual Java 25 installation location. You can find this by running:

```sh
/usr/libexec/java_home -v 25
```

### Python

Python is a programming language used in ancillary BFD scripting and tool installations.

Your mac may come installed with python 3, but if not we will need the ability to run with python 3. Another easy brew install:

`brew install python`

## 🔧 Git/Github

You’ll need to grab git locally as well to start downloading/working on any code.

`brew install git`

After installing this, you’ll need to locate your github account (or create one if you don’t have one.) It would be a good idea at this point to adjust your github account to have your real name in your profile if it’s not set up.

### BFD Repo

You'll need to download the bfd repository once you have Git installed.

First, create a directory to store your Git projects:

`mkdir -p ~/git/`

Once you have this directory, clone the BFD repository into it:

`git clone git@github.com:CMSgov/beneficiary-fhir-data.git ~/git/beneficiary-fhir-data.git`

Once cloned, install pre-commit and pre-push hooks by running Maven from the apps/ folder. These ensure clean, valid commits before pushing:

Once you've cloned the repo, you'll need to do a few important setup steps:

* Install pre-commit and pre-push hooks by building the repo from the apps folder (we can skip tests for now):

```
cd beneficiary-fhir-data/apps
mvn clean install -DskipITs -DskipTests=true -Dmaven.build.cache.enabled=false
```

> **Note:** if you ever delete and re-clone the repo, this step will need to be run again, as these hooks are dropped in the repo as a local file.

* Change to the `apps/` directory and `mvn clean install` to run all the tests and ensure your docker environment is set up correctly and everything is good from maven. 
    * If tests fail (particularly E2E tests) ensure you have docker open and no running containers. The tests will create their own containers when needed, and clean them up after. Having running containers can create port conflicts sometimes. Not having docker open will cause the test to fail as we use containers to run the servers in the end-to-end tests.

* It may also be wise to run an E2E test in your IDE and ensure that everything works from within the IDE too

Although rarely needed, you may wish to test that you can start up a local server/db; see [[Testing Your Local Environment Setup]] for instructions on how to do so.

### 👥 Contributing to the Repo

You’ll need to set up a few things to connect your environment to the CMS repository in github:

☑ **SSH** — This key is used to encrypt the data between your computer and github. [Adding a new SSH key to your GitHub account](https://docs.github.com/en/enterprise-server@3.0/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

☑ **GPG** - This is a key that tells github you are who you say you are when you make a commit. See GPG below for installing GPG and generating
a key. [Adding a new GPG key to your GitHub account](https://docs.github.com/en/authentication/managing-commit-signature-verification/adding-a-new-gpg-key-to-your-github-account)

☑ **PAT (Personal Access Token)** - This must be used in place of a password when authenticating your push actions in the CMS repo. [Creating a personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

☑ **2-factor authentication** is required by the CMS organization for access. You can/should use Google Authenticator (phone app) for this and any other 2FA you can use it for at Ad Hoc. [Configuring two-factor authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)

### ✅ Committing

Committing to the repository requires the following tools:

```
brew install gitleaks
brew install shellcheck
```

These will be used by the pre-commit hooks to catch secret leaks and shell script issues.

### 🔐 GPG

You’ll need GPG to generate a key to sign commits with.

```
brew install gpg
gpg --full-generate-key
```

Hit return/enter to accept default values. When prompted for an email, **use the email associated with your GitHub account**.

### 🔐 Accesses

To get access to push to the CMS GitHub repo:
* Open a JIRA ticket to be added to the CMS GitHub organization.
    - Example ticket: [WHSD-39857](<https://jira.cms.gov/browse/WHSD-39857>)
* You will also need to be added to the <https://github.com/orgs/CMSgov/teams/beneficiary-fhir-data-staff/members> team

Once added to the organization, navigate to the team link above and click the “Request Team Access” button located at the upper right corner of the roster.

Once you have the organization added to your account, are included in the above group, and have github set up with the appropriate keys, you should be able to push to the main repo.

### KION Programmatic & AWS Access (Vault-Alternative and mandatory for greenfield)

#### Programmatic Access
> **Note**: Your cloud access role must have access to generate API keys. This is granted by the KION Support team and you can request this via Jira ticket using similar steps found later in this document. 

[CMS Kion Documentation](https://cloud.cms.gov/kion-api-cli-and-programmatic-access) - Programmatic Access Setup

Programmatic access for KION has a few distinct steps. In order for programmatic access to work, you must already have a Cloud access role, the process for receiving one of these is found above. 

## Install kion-cli

```sh
brew install kionsoftware/tap/kion-cli
```

## Configure Kion-CLI at `~/.kion.yml`

Configure `kion` in the file located in your home directory, `~/.kion.yml` as below:

```yaml
---
kion:
  url: https://cloudtamer.cms.gov
  username: ABCD # <- Your EUA
  idms_id: 2 # `idms_id` maps to "CMS Cloud Services" in the cloudtamer.cms.gov for EUA authentication. I think.

# Set the following to use firefox (because you really want to use multi-account containers)
browser:
  firefox_containers: true

# Favorites for use in e.g. a notional `foo-bar` favorite accessible on the command line with `kion f foo-bar`
favorites:
  - name: foo-bar # Just a friendly name for your own use
    account: <account id> # Use `kion stak` if you're unclear which account number you'd like
    region: us-east-1
    cloud_access_role: <Cloud Access role name> # Again, use interactive `kion stak` command to find the name of the access role,
                                                # e.g. for "Blue Button Application Admin (1005)", use "Blue Button Application Admin" sans "(1005)".
    browser: firefox # Use firefox
```

Once this is in place, try running `kion s` (or `kion stak`) and you will be prompted for your EUA password.
After authenticating, follow the tui/cli prompts to select your Kion Project, Account, and the Cloud Access Role.

## Configure your aws cli at `~/.aws/config`?
- This isn't strictly necessary if you wrap your aws commands in a `kion stak` or `kion fav foo-bar` session...
- This is just an example for your `foo-bar` favorite
```ini
[profile foo-bar]
region=us-east-1
cli_pager=
credential_process=/opt/homebrew/bin/kion favorite --credential-process foo-bar
```

**Do familiarize yourself with e.g. `--credential-process` to produce a json object for use in various applications outside of the `aws` cli.**

## Multi-Account Containers in Firefox
If you choose to use Firefox multi-account containers...

### Install Firefox
```sh
brew install --cask firefox
```

### Install Necessary Firefox Extensions
- [Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/)
- [Open URL in Container](https://addons.mozilla.org/en-US/firefox/addon/open-url-in-container/)

3. Run AWS Commands!


Example Kion Commands:


```sh
# open the sandbox AWS console favorited in the config above
kion fav sandbox
 
# generate and print keys for an AWS account
kion stak --print --account 121212121212 --car Admin
 
# start a sub-shell authenticated into an account
kion stak --account 121212121212 --car Admin
 
# start a sub-shell authenticated into an account via an account alias
# NOTE: that account alias only supports Kion versions 3.9.9 and 3.10.2 and up
kion stak --alias Prod --car Admin
 
# start a sub-shell using a wizard to select a target account and Cloud Rule
kion stak
 
# federate into a web console using a wizard to select a target account and Cloud Rule
# NOTE: that Firefox users will have to approve pop-ups on the first run
kion console
 
# federate into a web console using an alias
# NOTE: that Firefox users will have to approve pop-ups on the first run
# NOTE: that account alias only supports Kion versions 3.9.9 and 3.10.2 and up
kion console --alias Prod --car Admin
 
# federate into a web console using an account number
kion console --account 111122223333 --car Admin
```

### Postgres

Postgres is a database tool used for creating/managing the database flavor we use in BFD. We can easily install this with homebrew:

`brew install postgresql`

### Podman

Podman is used to create containers that run applications in sandboxes. This can be used initially to run your code locally by emulating some of the AWS pieces, and is used by the end-to-end tests to spin up mock servers.

You can alternatively use some other container runtime if you'd prefer. But **do not install Docker Desktop as we do not have a license for it.**

#### Installation

[Install Podman](https://podman-desktop.io/docs/installation/macos-install) using the instructions provided.
We recommend installing from homebrew as that will ensure the package will be kept up-to-date. Installing Podman Desktop is optional if you prefer to use GUI tools.

#### Setup

##### `podman` Runtime
There is no docker-compatible native container runtime for macOS as of this writing.
Instead, users must host a container runtime in a virtual machine, which `podman machine` handles on your behalf.

By default, Podman will run in rootless mode. Unfortunately, this doesn't seem to be compatible with our setup.

Disable rootless mode by running `podman machine set --rootful`.
A more complete, example setup follows:

```sh
# The default size should be plenty, but your mileage may vary
podman machine init --cpus 4 --memory 5120 --rootful --now

# Explicitly Set Time Zone
podman machine ssh -- 'timedatectl set-timezone UTC'

# Enable the cloudflare ntp pool to help avoid drift between your host and VM
podman machine ssh -- sed -i 's/^pool.*/server time.cloudflare.com iburst/' /etc/chrony.conf

# Enable systemd-timesyncd
podman machine ssh -- 'systemctl enable systemd-timesyncd'

# Restart your podman machine
podman machine stop && podman machine start
```

##### Docker Compatibility

You will also need to enable Docker compatibility mode. Install [`podman-mac-helper`](https://podman-desktop.io/docs/migrating-from-docker/using-podman-mac-helper) and follow the instructions listed.

You also need to create a script so that `docker` commands will be correctly routed to `podman`. Create a script called `docker` with the following contents and make sure it's on your `PATH`:

```bash
#!/usr/bin/env bash

podman "$@"
```

Let's setup the docker database container which will be helpful in local development.

Postgres is the database variety used in BFD.

We can set up a Postgres database with the create-bfd-db script located in the bfd repo under apps/utils/scripts to create the db. Apply the latest schema to the db with the run-db-migrator script afterwards. This is not needed to run tests or do local development, only if you need to set up a local server for specific manual testing. Our end-to-end tests will automatically create their own DB container when they run.

### localstack

You will need to have [localstack](https://www.localstack.cloud) running if you wish to run the application completely locally with no connections into AWS. See [installation instructions](https://docs.localstack.cloud/getting-started/installation).

If you're using Podman, the normal `localstack start` command won't quite work properly. Create a script with the following contents and save it somewhere on your `PATH`

```sh
#!/usr/bin/env bash

podman run --rm --name localstack_main -p 4566:4566 -p 4571:4571 \
        -e DEBUG=1 \
        -e TEST_AWS_ACCOUNT_ID=000000000000 \
        -e DOCKER_HOST=unix:///var/run/docker.sock \
        -v /var/run/docker.sock:/var/run/docker.sock \
        --privileged \
        localstack/localstack
```

If you want to easily use the AWS CLI with localstack, you may want to install [awslocal](https://formulae.brew.sh/formula/awscli-local).
This is a simple wrapper around the AWS CLI that will route requests to localstack. Instead of `aws <command>`, just run `awslocal <command>`.

### Ansible

This tool is used for encrypting/decrypting sensitive files. First let’s install it.

`brew install ansible`

Once installed, you can use ansible to decrypt files as such:
`ansible-vault decrypt --ask-vault-pass ~/path/to/file/to/decrypt.ex`

And encrypt files similarly:

`ansible-vault encrypt --ask-vault-pass ~/path/to/file/to/encrypt.ex`

Running these commands will ask for a password to use. This password can be found in Box and is rotated on a schedule. This password should be used when encrypting and decrypting files.

### Terraform

Terraform is used to automate the creation of cloud resources like provisioning infrastructure. This is used in many of our deployment flows and automates the creation of many permissions and AWS resources so they are easily recreated if needed.

While we can install terraform directly, there is a helpful tool `tfenv` to help with using various versions of terraform, which may be needed.

`brew install tfenv`

Once this is installed, you can install the latest terraform with

`tfenv install latest`

or if you need a specific version:

`tfenv install <version>`

Further information can be found at the tfenv docs: <https://spacelift.io/blog/tfenv>

### SSH Access

You will need to generate an SSH key to SSH into running server instances. These keys are stored in AWS

First, generate a new RSA key locally (we'll need this later):

`ssh-keygen -t rsa -b 4096 -C <emailaddress> -f ~/.ssh/bfd_aws_id_rsa`

Follow the steps in [How To Setup User SSH Key](https://github.com/CMSgov/beneficiary-fhir-data/wiki/How-to-Add-or-Remove-User-SSH-Access) to add your SSH key to the appropriate location. (If you don't have permissions/access, ask for help on this step.)

### SonarQube

SonarQube is our static analysis tool for the bfd project. See [SonarQube Setup](https://github.com/CMSgov/beneficiary-fhir-data/wiki/SonarQube-Setup-and-Upload-Results) wiki page for setup instructions.

You only really need to initially worry about getting an ITOPs ticket created for you to be added as an admin to the project so you can see the project at the hosted sonarQube instance at <https://sonarqube.cloud.cms.gov/>.

## Other Useful Resources

Here are some other links/resources you can check out that will help understand the system.

FHIR Specification - FHIR is an industry standard format for medical data that is used as the return format of the data from BFD. The return is in JSON and the spec of which can be found here:

* V4 (newer revision which the newer BFD API uses): <https://www.hl7.org/fhir/explanationofbenefit.html>
* STU3 (older revision which the order BFD API uses):
<http://hl7.org/fhir/stu3/explanationofbenefit.html>

Note that only some fields in the spec are used in BFD, as many are optional and/or conditional.

### Useful Tools/Installs

#### Oh-my-zsh

Adds functionality/customization to the default zsh terminal. Includes current directory and git branch (if the current path is a git repo) in its default plugins:

<img width="584" alt="image" src="https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/074792dd-3dde-421a-9ae7-bc597bc93986">

#### Iterm2

A great functional terminal replacement that adds some nice features like split-screen and better tabs

#### IntelliJ

Modern IDE for Java development; most of the team uses this IDE

#### Run Scripts

The `apps/utils/scripts` directory contains bash scripts that simplify running the various components of BFD on a UNIX-like system.
Refer to the README files in that directory for detailed information about the scripts.

#### IntelliJ Tips

**Project Setup** -

It's recommended to import the bfd project as a maven project, and import from the "apps" directory to make sure all the projects link their classes correctly.

#### Checkstyle Plugin

BFD uses checkstyle to keep documentation consistent and does automatic checks on build that documentation is valid. To see checkstyle violations in IDE instead of having to wait to build, you can install the checkstyle plugin:

![image](https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/7f1ad8b1-469e-4590-9855-22afef093bfb)

Once installed, point it at the BFD checkstyle file which can be found at the root level of the apps folder. The checkstyle plugin settings can be found in Settings > Tools > Checkstyle. Add the file with the + under configuration file.

Note that you must change your Checkstyle version to an older version - most of the team uses 10.17.0. Using the latest version will *not work*.

![image](https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/73daf568-1679-4c3d-8722-57ef771a1e8a)

#### google-java-format Plugin

BFD uses google-java-format for formatting Java code properly. Install the google-java-format plugin in the IntelliJ plugin marketplace. It will require a restart of the IDE, and then will require some additional steps in order to add the additional classes for formatting. To do that, go to `Help→Edit Custom VM Options...` and paste in these lines:

```
--add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED
```

Restart your IDE again, and it should be working properly.

#### Java Formatting

The main IntelliJ styling matches the codebase pretty well, but a couple adjustments will help avoid some common pitfalls:

Ensure tabs and indents are set to NOT use tabs, with a tab size/indent of 4:

![image](https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/69892177-7638-4532-a3c4-1b00f028cacf)

Set imports such that the IDE does not automatically use *imports; this can be basically disabled by setting "Class count to use import with '*'" to 99.

![image](https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/eabe4800-3003-48d5-bf8c-356e929001ac)

The rest of the standard Code Style default in IntelliJ should be ok.
