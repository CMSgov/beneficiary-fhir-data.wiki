# How to Resolve "EC2 Failing Instances" Alerts

- [How to Resolve "EC2 Failing Instances" Alerts](#how-to-resolve-ec2-failing-instances-alerts)
  - [Glossary](#glossary)
  - [Prerequisites](#prerequisites)
  - [Instructions](#instructions)
    - [Determine which Instances are Failing](#determine-which-instances-are-failing)
    - [Resolve Failing `bfd-*-pipeline` Instances](#resolve-failing-bfd--pipeline-instances)
      - [Resolve Failing `pipeline` Instances by Redeploying](#resolve-failing-pipeline-instances-by-redeploying)

## Glossary

|       Term        |                                                        Definition                                                         |
| :---------------: | :-----------------------------------------------------------------------------------------------------------------------: |
| EC2 Status Checks | See [AWS documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) |

<!-- ## FAQ -->

## Prerequisites

- Access to the CMS VPN
- Access to AWS
- An installation of the AWS CLI that is configured properly for access to the BFD/CMS AWS account
- An installation of [`jq`](https://stedolan.github.io/jq/)

## Instructions

### Determine which Instances are Failing

1. Run the following command in `bash` or `zsh`:

   ```bash
    failed_instances="$(aws ec2 describe-instance-status --query 'InstanceStatuses[?SystemStatus.Status==`impaired` || InstanceStatus.Status==`impaired`]')"; [[ -n "${failed_instances#\[\]}" ]] && echo $failed_instances && aws ec2 describe-instances --no-cli-pager --query 'Reservations[].Instances[].[InstanceId,Tags[?Key==`Name`]| [0].Value]' --output table --instance-ids $(jq -n -r '$in.[].InstanceId' --argjson in "$failed_instances")
   ```

   This command will output a list, in JSON, of all of the EC2 instances that have failed their EC2 Status Checks. Additionally, a table of Instance IDs to friendly names will be printed at the end.
   _In all likelihood, the failing instances reported by the CLI command above will be some variant of `pipeline`._

### Resolve the Failing Instances

One-or-more of the following cases will apply to the failing instances, so resolving this Alarm may require following multiple steps:

- If _any_ of the failing instances are a variant of `pipeline`, `server`, and/or `migrator`, **and those instances exist in our established environments**:
  - The latest release _must_ be re-deployed using the BFD Deployment Pipeline specifying **AMIs to be built again**
- `server` instances that have been detached from their ASG in an established environment:
  - Should be destroyed, and a new instance detached
- Instances of any variety deployed within an ephemeral environment:
  - The corresponding AMIs must be re-built and the ephemeral environment re-deployed
- Other instances that do not use our typical AMIs or use the Platinum AMI:
  - Should be first restarted to see if that resolves it
  - _Or_, the corresponding AMI re-built and the instance re-deployed
