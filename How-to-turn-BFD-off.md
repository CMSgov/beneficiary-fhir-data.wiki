# How to turn BFD off

**Note: To re-enable everything, we will need to re-`apply` our IaC.**

## Disable Cloudwatch alarms

- On the alarms page, check the box on the top left to select all
- On the top right, select **actions** -> **alarm actions** -> **disable**
- Repeat for each page

## Remove load balancers from ASGs and scale in

### Disabling Load Balancer Listeners

This will stop traffic from reaching running ECS Services.

- Navigate to `Load balancers` via the Search in the Console (type "Load balancers" into the search and select the `Load balancers` option with `EC2 feature` under it)
- For each `bfd-prod-server-*` (where `*` is a wildcard) Load Balancer:
  - Click on the Load Balancer to open its settings
  - Make sure the `Listeners` tab is selected. Select it if it's not
  - Select all of the available `Listeners` using the checkboxes
  - Click on the `Actions` button/dropdown on the right
  - Click `Delete listeners` and confirm that you want to delete them

### Scaling-in ECS Services

This will ensure no BFD Server is running, even if they can't be reached due to the above.

- Navigate to `Elastic Container Service` via the Search in the Console (search "ecs")
- Click on the `bfd-prod-cluster` Cluster
- For each `server*` (where `*` is a wildcard) Service listed under `Services`:
  - Click on the Service to navigate to its settings
  - Open the `Service auto scaling` tab
  - Click the `Suspend/Unsuspend scaling` button
  - Check **all of the options** for suspending scaling and click `Save`
  - On the main screen, click on the `Edit` button
  - On the `Set the number of tasks` page, set the minimum **and** maximum `Task count` to **0**
  - Click `Save`
