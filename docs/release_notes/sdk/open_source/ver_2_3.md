---
title: Version 2.3
---

### ClearML 2.3.0

**New Features and Improvements**

* Add opt-in git super-project detection for scripts running inside a git submodule, using the [`sdk.development.vcs_detect_superproject`](../../../configs/clearml_conf.md#sdkdevelopment) 
  configuration option or the [`CLEARML_VCS_DETECT_SUPERPROJECT`](../../../configs/env_vars.md#vcs) environment variable (disabled by default) ([#1747](https://github.com/clearml/clearml/pull/1747))
* Add [serving option methods](../../../clearml_sdk/model_sdk.md#storing-serving-options) `set_serving_engine()`, `set_serving_endpoint()`, `set_serving_io()`, `set_serving_aux_config()`, `set_serving_input_example()`, 
  `set_serving_preprocess()`, and `set_serving_requirements()` to the model classes, and `get_serving_options()` to read 
  them back. The options that `clearml-serving model add` takes are stored with the model, so they do not need to be 
  repeated at deployment ([#1748](https://github.com/clearml/clearml/pull/1748))
* Speed up the verification of locally cached datasets in `Dataset.get_local_copy()` by checking cached files in batches 
  and skipping the thread pool when a single worker is used ([#1746](https://github.com/clearml/clearml/pull/1746), 
  fixes [#1677](https://github.com/clearml/clearml/issues/1677), thanks [@gezerui888](https://github.com/gezerui888))
* Add examples for storing serving options with PyTorch and scikit-learn models ([#1748](https://github.com/clearml/clearml/pull/1748))

**Bug Fixes**

* Fix `IndexError` in package version parsing for PEP 440 local version segments (e.g. `2.1.0+cu121`), which could also 
  break `import clearml` when an installed dependency carries a local suffix ([#1698](https://github.com/clearml/clearml/pull/1698), 
  fixes [#1697](https://github.com/clearml/clearml/issues/1697) and [#1469](https://github.com/clearml/clearml/issues/1469), 
  thanks [@jaideeppyne](https://github.com/jaideeppyne))
* Fix models not being registered automatically when saved with `torch.jit` (`ScriptModule.save`), TensorFlow/Keras 
  `tf.saved_model.save` / `model.export`, or `joblib.dump` with joblib >= 1.5 ([#1748](https://github.com/clearml/clearml/pull/1748))
