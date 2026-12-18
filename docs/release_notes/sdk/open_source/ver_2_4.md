---
title: Version 2.4
---

### ClearML 2.4.2

**Bug Fixes**

* Fix the local HTTP router (`HttpRouter`) answering every request with a 404 error on Python 3.14, where the default 
  multiprocessing start method on Linux is `forkserver` and the router's proxy process started without the current task. 
  On Linux, the proxy's server process is now forked. In addition, endpoint telemetry fetches the router's task by ID 
  when it is not the current task, a route's path is registered before its telemetry is set up, and telemetry failures 
  are logged instead of raised ([#1778](https://github.com/clearml/clearml/pull/1778))

### ClearML 2.4.1

**New Features and Improvements**

* Update example requirements to fix known vulnerabilities: `protobuf>=5.29.6` (PyTorch example), and 
  `sentence-transformers==5.6.0` and `transformers==5.10.0` (Hyper-Datasets example) ([#1774](https://github.com/clearml/clearml/pull/1774))

**Bug Fixes**

* Fix S3 reads failing with `'NoneType' object has no attribute 'split'` when [`sdk.aws.boto3.signature_version`](../../../configs/clearml_conf.md#sdkaws) 
  is not set (regression in 2.4.0) ([#1774](https://github.com/clearml/clearml/pull/1774))

### ClearML 2.4.0

**New Features and Improvements**

* Add WebSocket support to the router's FastAPI proxy: WebSocket connections are now relayed to the target instead of 
  being answered with a 403 error. The router extra now requires `websockets>=10.4` ([#1762](https://github.com/clearml/clearml/pull/1762))
* Add connection limit (`max_connections`, default 200 per target) and `pool_timeout` settings to the router proxy. 
  Requests that cannot get a connection in time are answered with a 503 error ([#1762](https://github.com/clearml/clearml/pull/1762))
* Add Hyper-Dataset version tags ([#1762](https://github.com/clearml/clearml/pull/1762)):
  * `HyperDataset.version_tags` property and `get_version_tags()`, `set_version_tags()`, `add_version_tags()`, and `remove_version_tags()` methods
  * `version_tags` and `include_drafts` arguments for `HyperDatasetManagement.get()` and `HyperDatasetManagement.exists()`
  * `publish_tags` and `child_tags` arguments for `create_snapshot()`
* Add name-based sub-entry lookup to `DataEntry`: `DataEntry.get(name)`, `DataEntry[name]`, `name in entry`, and 
  `DataEntry.keys()` ([#1762](https://github.com/clearml/clearml/pull/1762))
* Add Backblaze B2 configuration example, and set the S3 `user_agent_extra` to identify the ClearML SDK ([#1629](https://github.com/clearml/clearml/pull/1629))

**Bug Fixes**

* Fix `PipelineController.is_successful()` returning `False` when a step is cached ([#1502](https://github.com/clearml/clearml/pull/1502), 
  [#1501](https://github.com/clearml/clearml/issues/1501))
* Fix `flatten_dictionary` dropping the path of an empty nested dict, which could overwrite or lose values passed to 
  `Task.connect()` / `Task.connect_configuration()` ([#1745](https://github.com/clearml/clearml/pull/1745), 
  [#1744](https://github.com/clearml/clearml/issues/1744))
* Fix path traversal in `StorageManager.download_file()` / `StorageManager.download_folder()` and in the cache path of 
  the cached `StorageHelper`. Remote keys containing `..` can no longer write outside the target or cache folder ([#1762](https://github.com/clearml/clearml/pull/1762))
* Do not resolve HOCON `include` and `${ENV}` substitutions in untrusted configuration content (strings, content 
  fetched from a URL, values pasted into `clearml-init`). Local configuration files are unaffected ([#1762](https://github.com/clearml/clearml/pull/1762))
* Exclude downloads that are still running from storage cache cleanup ([#1762](https://github.com/clearml/clearml/pull/1762))
* Fix the router proxy HTTP routes: a request can no longer select another route's target through the query string, 
  and forwarded requests no longer fail with a 500 error on Python 3.8/3.9 ([#1762](https://github.com/clearml/clearml/pull/1762))
* Warn when a pandas/numpy artifact is returned as a `Path` because the library is not installed ([#1762](https://github.com/clearml/clearml/pull/1762))
