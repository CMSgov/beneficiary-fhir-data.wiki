# Change Management

## Release Management

Historically, there hasn't been a need for defining a distinction between releases and deployment for BFD. 
Generally, what exists in the trunk or `master` branch should remain in a deployable state as feasible.
Additional investment in the BFD Data Dictionary and the publication thereof obviated the need for additional consideration to a release process.

### Manual Release Creation Process

1. Identify the following:
    1. targeted SHA256 commit hash on `master` as `$BFD_RELEASE`
    1. fully qualified path to local working copy as `$REPO_ROOT`
2. Create and push the `$BFD_RELEASE` tag
3. Create/Re-create a dist directory at `$REPO_ROOT/dist`
4. Execute dependency-free python scripts to generate versioned release (`dist`) artifacts
5. Create the GitHub Release with release artifacts, automatic notes
6. Review, adjust change log as necessary, e.g. update JIRA ids as hyperlinks
7. Identify issues in JIRA to reflect inclusion in this `$BFD_RELEASE`
8. Upon successful deployment:
    1. promote the GitHub Release from pre-release to latest version
    1. announce latest release and deployment to partners in the [CMS Slack #bfd-users channel](https://cmsgov.slack.com/archives/CMT1YS2KY)
    1. transition the JIRA issues in _this_ release version to `Done` as appropriate
    1. promote the JIRA version from **UNRELEASED** to **RELEASED**

<details><summary>Partial Scripted and Annotated Manual Process for creating GitHub Releases</summary>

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
