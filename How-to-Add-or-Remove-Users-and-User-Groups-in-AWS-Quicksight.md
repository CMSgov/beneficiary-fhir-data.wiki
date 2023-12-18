- How to Add or Remove Users and User Groups in AWS Quicksight
  - [Prerequisites](#prerequisites)
    - [How to Make Changes to the mgmt Environment](#how-to-make-changes-to-the-mgmt-environment)
  - [Instructions](#instructions)
    - [How to Add a User to AWS Quicksight](#how-to-add-a-user-to-aws-quicksight)
    - [How to Remove a User from AWS Quicksight](#how-to-remove-a-user-from-aws-quicksight)
    - [How to Add a User Group to AWS Quicksight](#how-to-add-a-user-group-to-aws-quicksight)
    - [How to Remove a User Group from AWS Quicksight](#how-to-remove-a-user-group-from-aws-quicksight)
    - [How to Update the Default Owner for Assets Whose Owner was Deleted](#how-to-update-the-default-owner-for-assets-whose-owner-was-deleted)


<!-- ## Glossary -->

<!-- ## FAQ -->

## Prerequisites

- Access to the BFD AWS Account
- IAM permissions to decrypt sensitive SSM parameters
- An installation of the AWS CLI that is configured properly for access to the BFD/CMS AWS account
- An installation of the `terraform` CLI
  - Using a tool like `tfenv` allows for multiple installations of Terraform and automatic version
    management
- Your `EDITOR` environment variable set to a proper editor
  - You can set this variable in your `.bashrc` (if you're using `bash`) or `.zshrc` (if you're
    using `zsh`) like so: `export EDITOR=<your editor executable here>`. Other shells may have a
    different syntax for setting environment variables or a different configuration file
- This repository, `beneficiary-fhir-data`, pulled down locally

### How to Make Changes to the mgmt Environment

Adding or removing users and user groups from AWS Quicksight will require modifying the `mgmt` environment. You will need to follow the steps below prior to making any modifications.

1. In your terminal, navigate to the root of your local copy of the `beneficiary-fhir-data`
   repository using `cd`
1. In your terminal, relative to the root of this repository, `cd` to the directory associated with
   the `mgmt` Terraform module:

   ```bash
   cd ops/terraform/env/mgmt
   ```

1. Initialize the Terraform state locally:

   ```bash
   terraform init
   ```

1. Once initialized, view the Terraform plan and verify that Terraform is able to load state for all
   of the resources managed by the `mgmt` module and that no changes are necessary:

   ```bash
   terraform plan
   ```

1. Navigate into the `base_config` module's directory:

   ```bash
   cd base_config
   ```

1. Ensure you are authenticated with AWS and are able to run AWS CLI commands
1. Open the encrypted yaml `mgmt.eyaml` for editing using the `edit-eyaml.sh` script using the
   commands below. This will decrypt the encrypted `mgmt.eyaml` file and open it in your defined
   `EDITOR`. The script will wait until the file is _closed_ by your editor, at which point it will
   re-encrypt `mgmt.eyaml` with your changes and save it

   ```bash
   chmod +x scripts/edit-eyaml.sh
   scripts/edit-eyaml.sh mgmt
   ```

1. You will see the following keys grouped together in the format shown below.

   ```yml
   /bfd/mgmt/quicksight/sensitive/principal_admin_arn: str
   /bfd/mgmt/quicksight/sensitive/users: encoded JSON Array
   /bfd/mgmt/quicksight/sensitive/groups: encoded JSON Array
   ```

   1. `principal_admin_arn` is the fall-back arn of the user or group that will become the owner of assets that are solely owned by any user being deleted.
   2. `users` is an encoded JSON array of Quicksight users expected to adhere to the following format: 
   ```json
   [{"email":"some.email@email.com", "user_role":"AUTHOR|ADMIN|READER", "identity_type":"QUICKSIGHT|IAM","groups":[""]}]
   ```
   If `IAM` is specified as the `identity_type`, then `iam_arn` must be provided as an attribute.
   If `QUICKSIGHT` is specified as the `identity_type`, then `user_name` must be provided as an attribute.
   
   3. `groups` is an encoded JSON array of Quicksight groups expected to adhere to the following format: 
   ```json
   [{"group_name":"abbrv-readers"}]
   ```
   `group_name` should have a prefix describing the org or partner and a suffix describing the group's role (i.e. `-readers`, `-owners`

1. Refer to the instructions below and follow its steps to add or remove users and user groups from AWS Quicksight.

## Instructions

### How to Add a User to AWS Quicksight

> It is recommended that you read the following `README`s for more information on the SSM
> configuration scheme used by BFD before continuing:
>
> - [`mgmt`'s `base_config` `README`](https://github.com/CMSgov/beneficiary-fhir-data/blob/master/ops/terraform/env/mgmt/base_config/README.md)
>
> Additionally:
>
> - You will need to know the user's email and IAM (if the user has one). **IAM is not a requirement**.
> - You will need to know the assets that the user will need access to via their assigned group(s). E.g., `bcda`, `bfd`, etc.
> - You will need to know the user's role - `READER` or `AUTHOR` or `ADMIN`

1. After following the instructions to modify the `mgmt` environment outlined in the [prerequisites above](#how-to-make-changes-to-the-mgmt-environment), append the new user in its correct `json` format to the array defined in `/bfd/mgmt/quicksight/sensitive/users`
1. Close the file. This should immediately update the encrypted `mgmt.eyaml` with your new changes
1. Refer to [How to Apply Your Changes](#how-to-apply-your-changes) to complete the addition.
1. If the user you've added is NOT an `IAM` user, you will need to send an invitation to the user's email. The only way to do so is via the AWS Quicksight console.
    1. Sign-in to the AWS Quicksight Console
    1. In the upper-right corner, click on the user icon
    1. Select "Manage Quicksight"
    1. Find the new user and click their corresponding `Reset password` link.
The user should receive an email with the subject `Invitation to Join QuickSight`. They will have 7 days to accept the invitation.


### How to Remove a User from AWS Quicksight

> It is recommended that you read the following `README`s for more information on the SSM
> configuration scheme used by BFD before continuing:
>
> - [`mgmt`'s `base_config` `README`](https://github.com/CMSgov/beneficiary-fhir-data/blob/master/ops/terraform/env/mgmt/base_config/README.md)

1. After following the instructions to modify the `mgmt` environment outlined in the [prerequisites above](#how-to-make-changes-to-the-mgmt-environment), find the user's corresponding `json` object in `/bfd/mgmt/quicksight/sensitive/users` by their email or IAM.
1. Simply remove the user's `json` object from the `json` array.
1. Close the file. This should immediately update the encrypted `mgmt.eyaml` with your new changes
1. Refer to [How to Apply Your Changes](#how-to-apply-your-changes) to complete the removal.

### How to Add a User Group to AWS Quicksight

> It is recommended that you read the following `README`s for more information on the SSM
> configuration scheme used by BFD before continuing:
>
> - [`mgmt`'s `base_config` `README`](https://github.com/CMSgov/beneficiary-fhir-data/blob/master/ops/terraform/env/mgmt/base_config/README.md)
>

1. After following the instructions to modify the `mgmt` environment outlined in the [prerequisites above](#how-to-make-changes-to-the-mgmt-environment), append the new group in its correct `json` format to the array defined in `/bfd/mgmt/quicksight/sensitive/groups`
1. Close the file. This should immediately update the encrypted `mgmt.eyaml` with your new changes
1. Refer to [How to Apply Your Changes](#how-to-apply-your-changes) to complete the addition.

### How to Remove a User Group from AWS Quicksight

> It is recommended that you read the following `README`s for more information on the SSM
> configuration scheme used by BFD before continuing:
>
> - [`mgmt`'s `base_config` `README`](https://github.com/CMSgov/beneficiary-fhir-data/blob/master/ops/terraform/env/mgmt/base_config/README.md)

1. After following the instructions to modify the `mgmt` environment outlined in the [prerequisites above](#how-to-make-changes-to-the-mgmt-environment), find the group's corresponding `json` object in `/bfd/mgmt/quicksight/sensitive/groups`
1. Simply remove the group's `json` object from the `json` array.
1. Close the file. This should immediately update the encrypted `mgmt.eyaml` with your new changes
1. Refer to [How to Apply Your Changes](#how-to-apply-your-changes) to complete the removal.

### How to Update the Default Owner for Assets Whose Owner was Deleted
> It is recommended that you read the following `README`s for more information on the SSM
> configuration scheme used by BFD before continuing:
>
> - [`mgmt`'s `base_config` `README`](https://github.com/CMSgov/beneficiary-fhir-data/blob/master/ops/terraform/env/mgmt/base_config/README.md)
>
> Additionally:
> - The arn of the user or group that will become the owner of assets that are solely owned by any user being deleted.

1. After following the instructions to modify the `mgmt` environment outlined in the [prerequisites above](#how-to-make-changes-to-the-mgmt-environment), simply update the arn for `principal_admin_arn`.
1. Close the file. This should immediately update the encrypted `mgmt.eyaml` with your new changes
1. Refer to [How to Apply Your Changes](#how-to-apply-your-changes) to complete the update.

### How to Apply Your Changes

1. Return to the `mgmt` module:

    ```bash
    cd ..
    ```

1. Plan the changes to the Terraform state and verify that there are only _removals_ from the state
    and that these removals correspond to the changes made in step #9:

    ```bash
    terraform plan
    ```

1. Open a new Pull Request with the changes to all configuration in the associated branch
1. Once approved, the changes to `mgmt` can be applied:

    1. From the root of the repository, `cd` into the `mgmt` module:

       ```bash
       cd ops/terraform/env/mgmt
       ```

    1. Apply the changes to configuration ensuring that there are no unexpected changes:

       ```bash
       terraform apply
       ```