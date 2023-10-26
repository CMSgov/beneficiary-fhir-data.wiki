# How to Perform a BFD Deployment

Follow this runbook to successfully build and deploy the BFD Services code to target environment(s).

1. Create a new Github release tag:

This can be done manually, or with a script. The scripted approach is recommended for now until an automated solution is in place.

### Scripted Tag Creation + Artifact Upload

Some notes before running the script:
- Save the below script to your local machine somewhere accessible
- Make sure the script is runnable (chmod 755 it)
- Ensure your local BFD repo has the latest master, and you switch to the master branch before running it
- Change directory to your BFD repo before running the script

Create tag script:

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

After following the preparation steps above, run the script with a single argument passed, the tag to create. Check the list of current github tags (or the latest master tag) to determine what the next tag should be.

Example: If you were making tag 2.50.0, and you had saved the script to `~/Documents/bfd-scripts/create-release-tag.sh`, you would run the following from your local bfd repo directory:

```
~/Documents/bfd-scripts/create-release-tag.sh 2.50.0
```

Once run, you should see github output about the new tag created and the output from the data dictionary python scripts.

<details><summary>Manual Tag Creation + Artifact Upload</summary>

This shouldnt be often needed, but these steps may help correct a half-generated tag or release that needs some manual finesse to get it across the line. It is recommended to use the automated script above.

Create the Tag:

- Go to <https://github.com/CMSgov/beneficiary-fhir-data>
- Click on "Releases" in the right sidebar
- Click on "Draft a new release" button near the top of the Releases page
- Click on "Choose a tag" and enter the next numeric release number (for example if the last released tag was 2.37, type in 2.38 into the dropdown's box and click "Create new tag". This will make a new tag once you've submitted the draft release.
- On the same page, click "Generate release notes" on the right. (This button will be intractable once the tag is entered.) After clicking you should see the release title and description automatically filled in.
- Scroll down and hit Publish Release to finalize the release. Note that this only creates a release in github for release note purposes; nothing has been set to deploy and the deployment process does not (yet) use this tagged version number.

Update the Data Dictionary and add the artifacts to your new Github release tag:

- Create/Re-create a dist directory at your local `$REPO_ROOT/dist`
- Execute dependency-free python scripts (from the repo root directory) replacing the {TAG} with the tag name (e.g. 2.49.0):

```bash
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

```bash
gh release upload {tag-version} ./dist/V1-data-dictionary-{tag-version}.csv
gh release upload {tag-version} ./dist/V2-data-dictionary-{tag-version}.csv
gh release upload {tag-version} ./dist/V1-data-dictionary-{tag-version}.json
gh release upload {tag-version} ./dist/V2-data-dictionary-{tag-version}.json
```

You'll know they were uploaded correctly by navigating to your release tag page in Github and verifying the correct items appear under "Assets" near the bottom of the release page.
</details>

---------------

2. Access WEB-based CloudBees SDA Cloud Operations Center (Jenkins) <https://jenkins-east.cloud.cms.gov/bfd> and select BFD from the Dashboard.

    - Optional: The pipeline includes a couple of fail-safes that can be optionally enabled to _lock_ environments before moving on to the next stage of the pipeline. To create an exclusive lock on one or more environments, select `Lockable Resources` from the left-side list of actions; the UI provides an interface where each environment can be locked by toggling its checkbox. Locking an environment precludes another build from deploying to the locked environment.

3. From the list of Jenkins jobs, select the `BFD Multibranch and Multistage Pipeline`.

4. Scan for the new tag you created by clicking `Scan Repository Now` on the left sidebar.
    - Beneath the `Scan Repository Now` link, select the `Scan Repository Log` if you want to view the scan log and ensure the tag was picked up

5. Ensure no other jobs are currently building or queued up to build; it's also a good practice to check if another developer is performing work in the `Test` environment. This can be done by checking the `Slack` channel `#bfd-builds`. If the `Test` environment is not clear, then one should either postpone the build, or contact the developer to see if they can relinquish their claim to the `Test` environment.

6. While not required, it is convenient to notify BFD developers of the intent to perform a deployment; this can be done by posting a message to the `#bfd-builds` Slack channel.
    - post message: `/dibs on test` to stake claim to the test environment.
    - post message: `/dibs off test` to release claim to the test environment.

7. Once the environment is clear, we can deploy from the new tag. In Jenkins, go to the "Tags" tab at the top of `BFD Multibranch and Multistage Pipeline`.

8. Find the tag in the list that corresponds to your new tag. Click into it.

9. On the left, click Build. Refresh the page until you see "Build with Parameters" appear on the left side, then cancel the current build.
    - This is due to some Jenkins quirkiness with the parameters not being initialized properly until a build is generated, and will be fixed in the future.

10. Click "Build with Parameters", which will display a set of parameters that can be applied to the pipeline build. Check the box for `deploy_prod_from_non_master` so that we deploy the tagged release, and hit "Build".

11. When build commences, the `Stage View` is displayed showing the now activated current pipeline processing stage(s). If you need to see more detail of the pipeline build, then click the current build number (under `Build History`). Some useful actions that provide more detailed information and control:
    - `Console Output` provides a detailed view of the console output log.
    - `Pipeline Steps` provides a dynamic hierarchical view of the pipeline stages.
    - `Pause/resume` allows you to stop (and restart) the pipeline processing.

12. When the build pipeline finishes the deployment to `Test`, the pipeline may pause requesting a `Manual Approval` to proceed on to `prod-sbx, prod`. Select `Proceed` to cause the pipeline to continue its processing to `PROD-SBX` and `PROD` if you determine no manual testing is needed on this release.

13. Ensure all environment steps were green (successful).
    - At the conclusion of a deployment to each of the environments (`prod`, `prod-sbx`, `test`), the pipeline performs a step that runs a regression suite vs. the `BFD API Services`; the intent is to try to proactively verify that no functional or performance regression results from the deployment. It does this by capturing results from the deployment vs. a set of baseline numbers; this has historically been a top contributor to a deployment failures, mainly failing on performance degradation. If an environment fails, more detailed information can be found in:
        - for deployments based on `master`, we visualize historical regression results in `AWS QuickSight` for `test`, `prod-sbx`, and `prod`.
        - for for **all** deployments, `Jenkins` logs point operator to the raw `AWS CloudWatch` stored regression suite results

14. When the pipeline has completed the deploy from `master`, there's a couple of minor tasks that will need to be done:
    - Release your hold on the `Test` environment in `#bfd-builds` as needed (`/dibs off test`).  
    - Notify our partners that a deployment to `Prod` has been completed; this is done by posting a message to the `#bfd-users` _Slack_ channel. While there is no prescribed content of the message, a best practice is to link to the released tag you created in github which will list out all the changes present in the release:

![image](https://github.com/CMSgov/beneficiary-fhir-data/assets/1200656/f3f8bbfb-3c93-4e29-b6b5-d107f4059cb8)

```bash
@here :wave: [BFD has deployed release 2.45.0](https://github.com/CMSgov/beneficiary-fhir-data/releases/tag/2.45.0)
```
