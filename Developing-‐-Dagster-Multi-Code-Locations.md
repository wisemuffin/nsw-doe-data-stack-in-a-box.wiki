## Multiple Code Locations

Currently i have setup two code locations for dagster:
- `orchestration/pipeline_nsw_doe` - contains all the data orchestration and processing steps for NSW DOE Public Schools data sets.
- `orchestration/pipeline_nsw_doe_requires_secrets`- contains orchestration that has secrets such as API keys that i dont want to share with the public. This is used for google analytics, github stats, and SAS vendor that compliment this project but are not needed for our **main quests**!


## Multi Code Locations Setup

As we are using Dagster Open Source and Dagster+ for this project we need to update two config files:

- [dagster_cloud.yaml file](https://docs.dagster.io/dagster-plus/managing-deployments/dagster-cloud-yaml)
- [workspace files documentation](https://docs.dagster.io/concepts/code-locations/workspace-files)

More info over in: https://docs.dagster.io/guides/dagster/recommended-project-structure#for-multiple-code-locations

## Note on dependencies between Code Locations

If you're using IO managers, you need to have a SourceAsset in the downstream location that corresponds to the asset in the upstream location. The SourceAsset contains the metadata that tells Dagster how to load the assets that are downstream of it.

Example: https://github.com/dagster-io/dagster/discussions/11520

> [!INFO] Dagster [External Assets](https://docs.dagster.io/concepts/assets/external-assets) can do everything that Source Assets can and more.
