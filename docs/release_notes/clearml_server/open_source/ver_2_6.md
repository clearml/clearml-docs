---
title: Version 2.6
description: ClearML Server 2.6 release notes on new pipelines from existing runs, dataset publishing, a logarithmic X axis for scalars, token signing keys, and fixes.
---

## ClearML Server 2.6.0

ClearML Server 2.6.0 lets you create pipelines from existing runs and publish dataset versions in the UI, adds new
controls to scalar and comparison plots, gives new installations their own token signing key, and speeds up project pages
and the deletion of large tasks.

### Highlights

- **Pipelines from existing runs.** Create a new pipeline from an existing pipeline run.
- **Publish dataset versions.** Dataset versions can be published directly from the UI.
- **Random token signing key.** New installations generate their own key for signing authentication tokens.
- **More plot controls.** Scalar plots can show the X axis in logarithmic scale, and scalar comparison plots have a line width control.
- **"Aborting" status.** The UI shows when a task or pipeline run is in the process of stopping.
- **Request size limit.** The API server limits the size of a request, 256 MiB by default.
- **Faster lists and deletions.** Projects, tasks, and models load faster, and deleting large tasks no longer blocks the API server.

### Upgrade Notes

- **Token signing key.** Existing installations keep their current key when upgraded, so users stay logged in. To set a new key, see [Token Signing Key](../../../deploying_clearml/clearml_server_security.md#token-signing-key).
- **Large API requests are rejected.** Requests with a body larger than 256 MiB return a `413` error. To change the limit, see [API Request Size Limit](../../../deploying_clearml/clearml_server_config.md#api-request-size-limit).
- **JavaScript operators are blocked in API queries.** API calls that use operators such as `$where` or `$function` in their queries are rejected.
- **New default container for ClearML Agent Services.** Tasks run by the Agent Services without a specified container now use `ubuntu:22.04` instead of `ubuntu:18.04`.

### Experiments & Models

#### New

- **[Logarithmic X axis](../../../webapp/webapp_exp_track_visual.md#plot-controls).** Scalar plots have separate linear/logarithmic controls for the X and Y axes.
- **["Aborting" status](../../../fundamentals/task.md#task-states).** Tasks and pipeline runs that are in the process of stopping show an "Aborting" status in the UI.
- **Line width control.** Set the line width in UI scalar comparison plots ([ClearML Web #122](https://github.com/clearml/clearml-web/issues/122)).
- **[Task actions in comparisons](../../../webapp/webapp_exp_comparing.md#task-actions).** View a task in a new tab, rename it, or archive it from the UI task comparison ([ClearML Web #122](https://github.com/clearml/clearml-web/issues/122)).
- **[Export run details](../../../webapp/webapp_exp_table.md#task-actions).** The UI "Export" action downloads the details of a task or pipeline run as a JSON file.
- **Clear filters.** Global search and the model **Lineage** tab show a "Clear filters" option when no results match the applied filters.

#### Fixes

- Scalar plots of long tasks are no longer shifted to the left ([ClearML Server #322](https://github.com/clearml/clearml-server/pull/322)).
- Min/max metrics can be deselected in the hyperparameter parallel coordinates graph in the UI task comparison.
- The hyperparameter parallel coordinates graph in the UI task comparison is no longer distorted when maximized.
- Scatter plots in the UI task comparison show the correct X axis values for numerical hyperparameters ([ClearML #1574](https://github.com/clearml/clearml/issues/1574)).
- Plotly-based charts show the correct legend symbols.
- The UI task hyperparameter editor no longer overflows when editing long parameter lists ([ClearML Web #206](https://github.com/clearml/clearml-web/issues/206)).
- Runtime fields with dictionary values are displayed correctly in the UI task **Info** tab.
- The UI task tag list loads all tags when scrolling.
- UI model metadata table headers no longer disappear when editing metadata.

### Pipelines, Datasets & Reports

#### New

- **[New pipeline from an existing run](../../../webapp/pipelines/webapp_pipeline_table.md#create-new-pipeline).** Create a new pipeline based on an existing pipeline run.
- **[Publish dataset versions](../../../webapp/datasets/webapp_dataset_viewing.md#dataset-actions).** Dataset versions have a "Publish" action in the UI ([ClearML #1472](https://github.com/clearml/clearml/issues/1472)).
- **[Report status filter](../../../webapp/webapp_reports.md#reports-page).** Filter the UI Reports page by status.

#### Fixes

- The "Run" option in the UI pipeline runs context menu is no longer enabled when multiple runs are selected.
- The "Delete Dataset" confirmation message no longer shows garbled text.
- Scalar charts embedded in UI Reports no longer show all series lines in the same color.
- The UI breadcrumb no longer shows the "Archive" tag for newly created reports.

### Projects & Navigation

#### Fixes

- Tasks in hidden projects no longer appear in the UI Dashboard when "Show hidden projects" is disabled.
- Sub-project cards no longer appear on the same UI project page as their parent project card.
- The tag list in the UI global search opens without a delay.
- UI user filters list the selected users in a consistent order.

### Orchestration

#### Fixes

- Queue metrics in the UI **Orchestration** page no longer sometimes fail to load for week and month periods.

### Administration & Security

#### New

- **[Token signing key](../../../deploying_clearml/clearml_server_security.md#token-signing-key).** New installations generate a random key the first time the API server starts.
- **[API request size limit](../../../deploying_clearml/clearml_server_config.md#api-request-size-limit).** Configure the maximum size of an API request.
- **[Tag limit](../../../deploying_clearml/clearml_server_config.md#tag-limit).** Limit the number of tags returned by the API, for workspaces with a very large number of tags.
- **[File server token cache](../../../deploying_clearml/clearml_server_security.md#file-server-security).** The file server caches validated tokens for 5 minutes by default, instead of 12 hours.
- **Task iteration endpoint.** A new API endpoint updates a task's last iteration.
- General security improvements.

#### Fixes

- The file server no longer accepts tokens after they expire.
- Canceled changes in **UI Settings > Configuration > Hide specific container arguments** are no longer retained.

### Performance

#### New

- The UI Projects page loads faster on servers with many tasks.
- Task, model, and project list queries are faster.
- Deleting large numbers of tasks and events puts less load on Elasticsearch.

#### Fixes

- Deleting, resetting, or clearing the logs of large tasks no longer blocks the API server or times out in the UI.
