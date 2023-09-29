# How to Perform a BFD Deployment

Follow this runbook to successfully build and deploy the BFD Services code to target environment(s).

1. Access WEB-based CloudBees SDA Cloud Operations Center (Jenkins) https://jenkins-east.cloud.cms.gov/bfd and select BFD from the Dashboard. 

    - Optional: The pipeline includes a couple of fail-safes that can be optionally enabled to _lock_ environments before moving on to the next stage of the pipeline. To create an exclusive lock on one or more environments, select `Lockable Resources` from the left-side list of actions; the UI provides an interface where each environment can be locked by toggling its checkbox. Locking an environment precludes another build from deploying to the locked environment. 

2. From the list of Jenkins jobs, select the `BFD Multibranch and Multistage Pipeline`. Here you can see a BFD build runs a series of `Jenkins CI/CD` pipeline steps, deploying to three environments: `PROD`, `PROD-SBX` and `TEST`.
    - Note: If there are pending deployments or db migrations visible here, make sure those finish before running the next steps.

3. Prior to initiating a build, one should confirm that the build environment has the most recent changes/updates to the codebase; on the left-side list of actions, select the `Scan Repository Now` to ensure latest changes are part of a build. After the `Scan Repository Now` has completed, verify that it matches up with Git's notion of `master`. 

    - Beneath the `Scan Repository Now` link, select the `Scan Repository Log` link to view the pipeline's notion of what will be built. 
    - Look for `changes detected master`, and find the `git` hash for the latest `master` commit (example: `Changes detected: master (null → 34a328cf9082bb7ab7bf640a632124ef59516f94)`).
    - Compare that `git hash` with the `git hash` found in the git repository for `master`; if the hash values match, you know that the pipeline will be building the latest `master`.

4. Create a new tag in Github for the release:

This can be done manually, or with a script:

<details><summary>Scripted Tag Creation + Artifact Upload</summary>

Use the below script:

```sh
# Identify the root of the repository as `REPO_ROOT`
REPO_ROOT="$(git rev-parse --show-toplevel)"

BFD_RELEASE="${BFD_TAG:-$1}"

if [[ -z "$BFD_RELEASE" ]]; then
  echo "Required parameter for version (fmt: n.n.n, example: 2.38.0)"
  exit ;
fi

# Create, push tag reference
git tag -a "$BFD_RELEASE" -m "v${BFD_RELEASE}"
git push origin "$BFD_RELEASE"

# Create/Re-create the typical, temporary `dist` directory
rm -rf "${REPO_ROOT}/dist" && mkdir -p "${REPO_ROOT}/dist"

# Generate Versioned CSV and JSON Data Dictionaries
for version in V1 V2; do
    python3 "${REPO_ROOT}/apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/dd_to_csv.py" \
        --template "${REPO_ROOT}/apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/template/${version}-to-csv.json" \
        --source "${REPO_ROOT}/apps/bfd-server/dev/bfd-data-dictionary/data/${version}/" \
        --target "${REPO_ROOT}/dist/${version}-data-dictionary-${BFD_RELEASE}.csv"
    python3 "${REPO_ROOT}/apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/dd_to_json.py" \
        --source "${REPO_ROOT}/apps/bfd-server/dev/bfd-data-dictionary/data/${version}/" \
        --target "${REPO_ROOT}/dist/${version}-data-dictionary-${BFD_RELEASE}.json"
done

gh release create "$BFD_RELEASE" "${REPO_ROOT}/dist/"* \
    --title "v${BFD_RELEASE}" \
    --generate-notes \
    --prerelease
```

</details>

**Manual Tag Creation + Artifact Upload**

Create the Tag:
- Go to https://github.com/CMSgov/beneficiary-fhir-data
- Click on "Releases" in the right sidebar
- Click on "Draft a new release" button near the top of the Releases page
- Click on "Choose a tag" and enter the next numeric release number (for example if the last released tag was 2.37, type in 2.38 into the dropdown's box and click "Create new tag". This will make a new tag once you've submitted the draft release.
- On the same page, click "Generate release notes" on the right. (This button will be intractable once the tag is entered.) After clicking you should see the release title and description automatically filled in.
- Scroll down and hit Publish Release to finalize the release. Note that this only creates a release in github for release note purposes; nothing has been set to deploy and the deployment process does not (yet) use this tagged version number.

Update the Data Dictionary and add the artifacts to your new Github release tag:
- Create/Re-create a dist directory at your local `$REPO_ROOT/dist`
- Execute dependency-free python scripts (from the repo root directory) replacing the {TAG} with the tag name (e.g. 2.49.0):
```
python3 "./apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/dd_to_csv.py" \
    --template "./apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/template/V1-to-csv.json" \
    --source "./apps/bfd-server/dev/bfd-data-dictionary/data/V1/" \
    --target "./dist/V1-data-dictionary-{TAG}.csv"
python3 "./apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/dd_to_csv.py" \
    --template "./apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/template/V2-to-csv.json" \
    --source "./apps/bfd-server/dev/bfd-data-dictionary/data/V2/" \
    --target "./dist/V2-data-dictionary-{TAG}.csv"
python3 "./apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/dd_to_json.py" \
    --source "./apps/bfd-server/dev/bfd-data-dictionary/data/V1/" \
    --target "./dist/V1-data-dictionary-{TAG}.json"
python3 "./apps/bfd-server/dev/bfd-data-dictionary/app/dd-transformer/dd_to_json.py" \
    --source "./apps/bfd-server/dev/bfd-data-dictionary/data/V2/" \
    --target "./dist/V2-data-dictionary-{TAG}.json"
```
- Upload the created artifacts for these data dictionary artifacts as resources of your created release by running commands:

```
gh release upload {tag-version} ./dist/V1-data-dictionary-{tag-version}.csv
gh release upload {tag-version} ./dist/V2-data-dictionary-{tag-version}.csv
gh release upload {tag-version} ./dist/V1-data-dictionary-{tag-version}.json
gh release upload {tag-version} ./dist/V2-data-dictionary-{tag-version}.json
```

You'll know they were uploaded correctly by navigating to your release tag page in Github and verifying the correct items appear under "Assets" near the bottom of the release page.

5. Back in Jenkins, from either the `Branches` or the `Pull Requests` view (toggled via the selector at top of page), select the code branch to be built. For this exercise, we'll be building the latest changes to `master` so selecting `master` from within the `branches` page, displays a `Stage View` showing the last 10 builds of the selected branch.

6. Ensure no other jobs are currently building or queued up to build; it's also a good practice to check if another developer is performing work in the `Test` environment. This can be done by checking the `Slack` channel `#bfd-builds`. If the `Test` environment is not clear, then one should either postpone the build, or contact the developer to see if they can relinquish their claim to the `Test` environment.

7. While not required, it is convenient to notify BFD developers of the intent to perform a deployment; this can be done by posting a message to the `#bfd-builds` Slack channel.
    - post message: `/dibs on test` to stake claim to the test environment.
    - post message: `/dibs off test` to release claim to the test environment.

8. From the `Stage View` for `branch master`, select the `Build with Parameters` link on left-side. This will display a set of parameters that can be applied to the pipeline build:
    - `deploy_prod_from_non_master` : if enabled, deploy to prod-like envs for builds of this project's non-master branches.
    - `deploy_prod_skip_confirm` : if enabled, skips prompting for confirmation before deploying to most prod-like envs.
    - `use_latest_images` : if enabled, defer to latest available AMIs; skips `App` and `App Image` Stages.
    - `verbose_mvn_logging` : if enabled, `mvn` will produce verbose logs.
    - `skip_migrator_deployment` : if enabled, AND building a non-trunk or non-master branch, then do not deploy the migrator to the `test` environment.
    - `server_regression_image_override` : text input that can be used to identify/override the `Docker` image tag used when deploying the server-regression lambda.

Generally, you can deploy without adjusting any of the default settings here.

9. Activate the pipeline processing using the `Build` button, which will include any parameters selected above.

10. When build commences, the `Stage View` is displayed showing the now activated current pipeline processing stage(s). If you need to see more detail of the pipeline build, then click the current build number (under `Build History`). Some useful actions that provide more detailed information and control:
    - `Console Output` provides a detailed view of the console output log.
    - `Pipeline Steps` provides a dynamic hierarchial view of the pipeline stages.
    - `Pause/resume` allows you to stop (and restart) the pipeline processing.

11. When the build pipeline finishes the deployment to `Test`, the pipeline may pause requesting a `Manual Approval` to proceed on to `prod-sbx, prod`. This gives the operator a chance to abort further processing if needed.

12. Selecting `Proceed` causes the pipeline to continue its processing:
    - deploys to `PROD-SBX` 
    - deploys to `PROD`

13. At the conclusion of a deployment to each of the environments (`prod`, `prod-sbx`, `test`), the pipeline performs a step that runs a regression suite vs. the `BFD API Services`; the intent is to try to proactively verify that no functional or performance regression results from the deployment. It does this by capturing results from the deployment vs. a set of baseline numbers; this has historically been a top contributor to a deployment failures, mainly failing on performance degradation. If an environment fails, more detailed information can be found in:
    - for deployments based on `master`, we visualize historical regression results in `AWS QuickSight` for `test`, `prod-sbx`, and `prod`.
    - for for **all** deployments, `Jenkins` logs point operator to the raw `AWS CloudWatch` stored regression suite results 

14. When the pipeline has completed the deploy from `master`, there's a couple of minor tasks that will need to be done:
    - Promote the GitHub Release from pre-release to latest version (if you set the initial tagged release as pre-release)
    - Transition the JIRA issues in _this_ release version to `Done` as appropriate, with appropriate release tag added
    - Promote the release in JIRA from **UNRELEASED** to **RELEASED** here: [JIRA release dashboard](https://jira.cms.gov/projects/BFD?selectedItem=com.atlassian.jira.jira-projects-plugin:release-page&status=released-unreleased)
        - You may not have access to transition these; may need to ping a JIRA admin for this
    - Notify `#bfd-builds` channel that you are releasing your hold on the `Test` environment as needed (`/dibs off test`).  
    - Notify folks that a deployment to `Prod` has been completed; this is done by posting a message to the `#bfd-users` _Slack_ channel. While there is no prescribed content of the message, a best practice is to link to the released tag you created in github which will list out all the changes present in the release:

![image](https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/f3f8bbfb-3c93-4e29-b6b5-d107f4059cb8)

```
@here :wave: [BFD has deployed release 2.45.0](https://github.com/CMSgov/beneficiary-fhir-data/releases/tag/2.45.0)
```