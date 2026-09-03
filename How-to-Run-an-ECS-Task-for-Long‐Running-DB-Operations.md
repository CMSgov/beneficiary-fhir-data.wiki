<!-- markdownlint-disable-file MD013 -->

# Running ECS Tasks for Long-Running Database Tasks

<!--toc:start-->
- [Running ECS Tasks for Long-Running Database Tasks](#running-ecs-tasks-for-long-running-database-tasks)
  - [Prerequisites](#prerequisites)
  - [Running the Task](#running-the-task)
    - [Checkout the Branch](#checkout-the-branch)
    - [Starting a New ECS Task](#starting-a-new-ecs-task)
    - [ECS Exec'ing onto the Task](#ecs-execing-onto-the-task)
    - [Install Utilities using `dnf`](#install-utilities-using-dnf)
    - [Run `psql` Interactively in `screen` Sessions](#run-psql-interactively-in-screen-sessions)
<!--toc:end-->

> [!WARNING]
> Be aware that this is a _temporary hack_ and we should not rely on this process for very long. We have no better alternatives at the moment.

This guide documents how to run a temporary, single Task utilizing the `migrator-ng` Tofuservice as a bespoke ECS Task runner with appropriate IAM privileges to run database operations.

## Prerequisites

- `kion` and `tofu` helpers configured according to the `ops/LOCAL_SETUP.md` guide
- `aws` CLI installed
- `session-manager-plugin` installed (`brew install session-manager-plugin`)

## Running the Task

### Checkout the Branch

The `migrator-ng` Tofuservice is purpose-built to define the v3 Migrator Task and run it. A few changes to the Tofu code are necessary to make it possible to use it to launch an ECS Task that can be ECS Exec'd onto (think SSH'd onto) for manual, long-running database operations. These changes are currently available on a branch in our repository: `temp-migrator-ng-run-task`.

Checkout the branch:

```sh
git checkout origin/temp-migrator-ng-run-task
```

### Starting a New ECS Task

Now that the `migrator-ng` Tofuservice is prepared, we want to start the `manual-db-ops` ECS Task:

1. `cd` to the Tofuservice from the repository root:

    ```sh
    cd ops/services/03-migrator-ng
    ```

1. Switch to the appropriate Tofu workspace/environment (assuming `prod`):

   ```sh
   tfw prod
   ```

1. `apply` the Tofuservice:

    ```sh
    tf apply
    ```

Ensure the `null_resource.start_migrator` Resource is `apply`'d and it logs that the `manual-db-ops` Task is started.

### ECS Exec'ing onto the Task

You will need to actually connect to the Task in an interactive shell (again, think "SSH onto the Task"). This is done via ECS Exec. You will need the ARN of the `manual-db-ops` Task from the previous step.

1. Open a Terminal (ideally, something other than the default like iTerm, Kitty, etc.)
1. Run `kp` if the Task is on `prod` or `sandbox` or `kn` if the Task is on `test`
1. Run `export BFD_ENV=<env>`, replacing `<env>` with the name of the BFD Environment you are running the Task on, e.g. `export BFD_ENV=prod`
1. Next, run the following command to ECS Exec onto the Task (you may need to retry this command if the Task is not yet ready):

   ```sh
    aws ecs execute-command --region us-east-1 --cluster "bfd-$BFD_ENV-cluster" --task "$(
      aws ecs describe-tasks --tasks $(
        aws ecs list-tasks \
          --cluster "bfd-$BFD_ENV-cluster" \
          --family "bfd-$BFD_ENV-migrator-ng" \
          --query "taskArns" \
          --output text
      ) --cluster "bfd-$BFD_ENV-cluster" |
      jq -rc '.tasks | map(select(.group == "manual-db-ops"))[0].taskArn'
    )" --container migrator-ng --interactive --command '/bin/bash'
    ```

Once ECS Exec'd onto the container on the Task (yes, named `migrator-ng`; this is a hack) you should see that your shell prompt has changed.

### Install Utilities using `dnf`

Once on the container, you will need to install a few packages using `dnf`; namely, the `postgres16` package including `psql` and `screen`

1. Run the following command to list all `postgresql16` packages available from the Amazon Linux repository:

   ```sh
   dnf repoquery | grep postgresql16
   ```

1. Look through the list of packages for the _latest minor version_ of the `postgres16` package. Package names will contain architecture and other metadata appended to the end of its name. Ignore anything that isn't just `postgresql16` without the extra stuff
1. Run the following, replacing the placeholder with the _full package name_ collected in the previous step:

   ```sh
   dnf install <postgresql16-package>
   ```

1. Next, install `screen`:

   ```sh
   dnf install screen
   ```

After this, confirm you have installed the appropriate packages by running `screen -h` and `psql -h`. Verify that both commands print help information to stdout.

### Run `psql` Interactively in `screen` Sessions

Now that you have the prerequisites installed, you can start running SQL operations in `psql` within `screen` sessions.

1. Get the database host path. One option is to extract it from the `FLYWAY_URL` environment variable:
   1. First, `echo` the variable's value:

        ```sh
        echo "$FLYWAY_URL"
        ```

   1. This will emit a string in the form: `jdbc:postgresql://<HOSTNAME_HERE>/fhirdb?logServerErrorDetail=false`, where `<HOSTNAME_HERE>` is the database host we need for `psql`. **Copy that value**
1. Start a new `screen` session:

   ```sh
   screen
   ```

   1. Bonus points if you want to name the session according to the operation:

      ```sh
      screen -S <name>
      ```

1. Substituting `<host>` for the hostname gathered in step 1, run the following command to connect to the database:

    ```sh
    PGPASSWORD="$FLYWAY_PASSWORD" PGUSER="$FLYWAY_USER" psql -h <host> -d fhirdb
    ```

At this point, you should be connected to the database and able to run SQL commands interactively.

Repeat the above steps for each operation you want to run in parallel.

> [!IMPORTANT]
> To **detach** from the running `screen` session, even while SQL commands are running or you are in an interactive `psql` session, type the following chord _in sequence_:
>
> 1. `CTRL+a`
> 2. `d`
>
> The above means hit `CTRL+a`, _then_ `d`, not at all once. **Be careful not to hit `CTRL+d` as that will _delete_ the current `screen` session.**

> [!IMPORTANT]
> To return to a running `screen` session, e.g. after you disconnected from the ECS Exec, or detached from another `screen`:
>
> 1. Run `screen -list` to list the running screen sessions in the form `<id>.<name-and-other-stuff>`. **Take note of the `<id>`** for the session you want to return to.
> 2. Run `screen -r <id>` to return to the target `screen` session
>
> If you just have one `screen` running, you can just use `screen -r` to return to it directly.
