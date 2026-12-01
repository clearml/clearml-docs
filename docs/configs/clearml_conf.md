---
title: Configuration File
---
This reference page provides detailed information about the configurable options for ClearML and ClearML Agent. 
ClearML and ClearML Agent use the same configuration file `clearml.conf`. 

This reference page is organized by configuration file section:

* [agent](#agent-section) - Contains ClearML Agent configuration options. If ClearML Agent was not installed, the configuration 
  file will not have an `agent` section.
* [api](#api-section) - Contains ClearML and ClearML Agent configuration options for ClearML Server.
* [sdk](#sdk-section) - Contains ClearML and ClearML Agent configuration options for ClearML Python Package and ClearML Server.
* [environment](#environment-section) - Define environment variables to apply to the OS environment  
* [files](#files-section) - Define auto-generated files to apply into local file system


See an [example configuration file](https://github.com/clearml/clearml-agent/blob/master/docs/clearml.conf)
in the ClearML Agent GitHub repository. 

:::note
The values in the ClearML configuration file can be overridden by environment variables, the [configuration vault](../webapp/settings/webapp_settings_profile.md#configuration-vault), 
and command-line arguments. 
:::

## Editing Your Configuration File

To add, change, or delete options, edit your configuration file.

**To edit your ClearML configuration file:**

1. Open the configuration file for editing, depending upon your operating system:

    * Linux - `~/clearml.conf`
    * Mac - `$HOME/clearml.conf`
    * Windows - `\User\<username>\clearml.conf`

1. In the required section (sections listed on this page), add, modify, or remove required options.
1. Save configuration file.

## Environment Variables
ClearML's configuration file uses [HOCON](https://github.com/lightbend/config/blob/main/HOCON.md) configuration format, 
which supports environment variable reference.

For example: 
```editorconfig
sdk {
   google.storage {
          # # Default project and credentials file
          # # Will be used when no bucket configuration is found
          project: "clearml"
          credentials_json: ${GOOGLE_APPLICATION_CREDENTIALS}
  }
}
```

`${GOOGLE_APPLICATION_CREDENTIALS}` will automatically be substituted by the environment variable value.

See [Note on Windows](https://github.com/lightbend/config/blob/main/HOCON.md#note-on-windows-and-case-sensitivity-of-environment-variables)
for information about using environment variables with Windows in the configuration file. 


## Configuration File Sections

### agent section

**`agent`** (*dict*)
        
* Dictionary of top-level ClearML Agent options to configure ClearML Agent for Git credentials, package managers, cache management, workers, and Docker for workers.
---

**`agent.crash_on_exception`** (*bool*)

* By default, when encountering an exception while running a task, the agent will catch the exception, log it, and 
continue running. When set to `true`, the agent crashes when encountering an exception.

---

<a id="crash_backoff"></a>

**`agent.crash_backoff`** (*bool*)

* Controls how long the agent daemon waits before restarting its task loop after an exception:
  * `false` (default) - The daemon always waits one second.
  * `true` - The wait doubles with each repeated exception, up to one minute. This prevents the agent from contacting a 
    failing server every second.
* The environment variable `CLEARML_AGENT_CRASH_BACKOFF` overrides this configuration option.

---
        
**`agent.cuda_version`** (*float*)
        
* The CUDA version to use.

    * If specified, this is the CUDA version used. 
    * If not specified, the CUDA version is automatically detected. 

    Alternatively, override this option with the environment variable `CUDA_VERSION`.
    
---
        
**`agent.cudnn_version`** (*float*)
        
* The cuDNN version to use.
    
    * If specified, this is the cuDNN version used. 
    * If not specified, the cuDNN version is automatically detected. 

    Alternatively, override this option with the environment variable `CUDNN_VERSION`.

---

**`agent.disable_ssh_mount`** (*bool*)

* Set to `true` to disable the auto `.ssh` mount into the docker. The environment variable `CLEARML_AGENT_DISABLE_SSH_MOUNT` 
  overrides this configuration option.

___

**`agent.disable_task_docker_override`** (*bool*)

* If set to `true`, agent uses the default docker image and ignores any docker image and arguments specified in the 
task's container section (if setup shell script is specified in task container section, it is used 
in either case).         

---

**`agent.docker_allow_host_environ`** (*bool*)

* Set to `true` to allow passing host environments into docker container with Task's docker container arguments. For example: `"-e HOST_NAME=$HOST_NAME"`. 

:::warning
Use with care! This might introduce security risks by allowing access to keys/secret on the host machine. 
:::

---

**`agent.docker_apt_cache`** (*string*)
        
* The apt (Linux package tool) cache folder for mapping Ubuntu package caching into Docker.
        
---

**`agent.docker_args_extra_precedes_task`** (*bool*)

*  Allow the arguments specified in `agent.extra_docker_arguments` to override task level docker arguments, in the case that
the same argument is passed in both. If set to `False`, a task's docker arguments will override the `extra_docker_arguments`.

---

**`agent.docker_args_filters`** (*list*)

* Set a whitelist of allowed Docker arguments. Only arguments matching the specified patterns can be used when running
a task. For example: `docker_args_filters: ["^--env$", "^-e$"]`.


---

**`agent.docker_container_name_format`** (*string*)

:::note[Compatibility Required]
Compatible with Docker versions 0.6.5 and above
:::

* Set a name format for Docker containers created by an agent running in [Docker mode](../clearml_agent/clearml_agent_execution_env.md#docker-mode)

* The following variables can be used:
  * `task_id`
  * `worker_id` 
  * `rand_string` - random lower-case letters string (up to 32 characters)

* The resulting name must start with an alphanumeric character, while the rest of the name may contain alphanumeric characters, 
  underscores (`_`), dots (`.`) and/or dashes (`-`)
  
* For example: `clearml-id-{task_id}-{rand_string:.8}`

---

        
**`agent.docker_force_pull`** (*bool*)
        
* Always update the Docker image by forcing a Docker `pull` before running a task

    The values are:
    
    * `true` - Always update the Docker image.
    * `false` - Do not always update.
  

---

**`agent.docker_install_opencv_libs`** (*bool*)

* Install the required packages for opencv libraries (`libsm6 libxext6 libxrender-dev libglib2.0-0`), for backwards 
  compatibility reasons. Change to `false` to skip installation and decrease docker spin-up time.

---

<a id="docker_internal_mounts"></a> 

**`agent.docker_internal_mounts`** (*dict*) 

* Set internal mount points inside the Docker. This is especially useful for non-root Docker container images.  

For example:
  
  ```
  docker_internal_mounts {
       sdk_cache: "/clearml_agent_cache"
       apt_cache: "/var/cache/apt/archives"
       ssh_folder: "/root/.ssh"
       pip_cache: "/root/.cache/pip"
       poetry_cache: "/root/.cache/pypoetry"
       vcs_cache: "/root/.clearml/vcs-cache"
       venvs_cache: "/root/.clearml/venvs-cache"
       venv_build: "/root/.clearml/venvs-builds"
       pip_download: "/root/.clearml/pip-download-cache"
  }
  ```

---
        
**`agent.docker_pip_cache`** (*string*)
        
        
* The pip (Python package tool) cache folder for mapping Python package caching into Docker.
        
---

**`agent.docker_use_activated_venv`** (*bool*)

* In [Docker mode](../clearml_agent/clearml_agent_execution_env.md#docker-mode), if the container's entrypoint automatically activates a virtual environment, the activated virtual 
environment is used and everything is installed in it. Set to `false` to disable, and always create a new venv inheriting 
from `system_site_packages`

---

**`agent.enable_git_ask_pass`** (*bool*)

:::note
`enable_git_ask_pass` is supported only on Linux systems.
:::

* If enabled, uses `GIT_ASKPASS` to pass Git user/pass when cloning/fetching repositories
* It solves passing user/token to git submodules.
* This is a safer way to ensure multiple users using the same repository will not accidentally leak credentials

---

**`agent.enable_task_env`** (*bool*)

* Set the OS environments based on the Task's Environment section before launching the Task process.

---

**`agent.extra_docker_arguments`** (*[string]*)
        
* Optional arguments to pass to the Docker image when ClearML Agent is running in [Docker mode](../clearml_agent/clearml_agent_execution_env.md#docker-mode). These are local for this agent, and will not be updated in the task's `docker_cmd` section. For example, `["--ipc=host", ]`.
        
---
        
**`agent.extra_docker_shell_script`** (*[string]*)
        
* When ClearML Agent is running in [Docker mode](../clearml_agent/clearml_agent_execution_env.md#docker-mode), this 
optional shell script executes inside the Docker on startup, before the task starts. For example, `["apt-get install -y bindfs", ]`.
        
---

**`agent.force_git_root_python_path`** (*bool*)

* Force the root folder of the git repository (instead of the working directory) into the `PYTHONPATH` environment variable.
`false` by default, so only the working directory will be added to `PYTHONPATH`

---

**`agent.force_git_ssh_protocol`** (*bool*)
        
* Force Git protocol to use SSH regardless of the Git URL. This assumes the Git user/pass are blank.

    The values are:
    
    * `true` - Force
    * `false` - Do not force
    
---

**`agent.force_git_ssh_port`** (*integer*)

* Force a specific SSH port when converting HTTP to SSH links. The domain remains unchanged.
        
---

**`agent.force_git_ssh_user`** (*string*)

* Force a specific SSH username when converting HTTP to SSH links (the default username is 'git')

---
        
**`agent.git_host`** (*string*)

* Limit Git credentials usage to this host. The environment variable `CLEARML_AGENT_GIT_HOST` overrides this configuration option.

---
        
**`agent.git_pass`** (*string*)
        
* Git repository password.

    * If using Git SSH credentials, do not specify this option.
    * If not using Git SSH credentials, use this option to specify a Git password for cloning your repositories.
        
---
        
**`agent.git_user`** (*string*)
        
* Git repository username.

    * If using Git SSH credentials, do not specify this option.
    * If not using Git SSH credentials, use this option to specify a Git password for cloning your repositories.
        
---

**`agent.git_use_ms_entra_token`** (*bool*)

* Enable authentication to Azure DevOps repositories using Microsoft Entra tokens.
  * Set to `true` to authenticate using a Microsoft Entra OAuth token.
  * `agent.git_use_ms_entra_token` and `agent.git_use_azure_pat` are mutually exclusive. Only one can be set to `true` at a time.
  * The token is retrieved from the configured Git password (set via `agent.git_pass` or the `CLEARML_AGENT_GIT_PASS` environment variable).
  * For more information, see the [Azure DevOps authentication guide](https://learn.microsoft.com/en-us/azure/devops/repos/git/auth-overview?view=azure-devops&tabs=Linux#microsoft-entra-oauth-tokens-recommended).

---

**`agent.git_use_azure_pat`** (*bool*)

* Enable authentication to Azure DevOps repositories using a Personal Access Token (PAT).
  * Set to `true` to authenticate using an Azure DevOps PAT.
  * `agent.git_use_ms_entra_token` and `agent.git_use_azure_pat` are mutually exclusive. Only one can be set to `true` at a time.
  * The PAT is retrieved from the configured Git password (set via `agent.git_pass` or the `CLEARML_AGENT_GIT_PASS` environment variable).
  * For more information, see the [Azure DevOps authentication guide](https://learn.microsoft.com/en-us/azure/devops/repos/git/auth-overview?view=azure-devops&tabs=Linux#personal-access-tokens-alternative-option).

---

<a id="hide_docker"></a> 

**`agent.hide_docker_command_env_vars`** (*dict*)

  * Hide Docker environment variables containing secrets when printing out the Docker command. When printed, the variable
   values will be replaced by `********`
   
  * Enable this feature by setting `enabled` to `true`. Doing this will hide the following environment variables values:
  
    * `CLEARML_API_SECRET_KEY`
    * `CLEARML_AGENT_GIT_PASS`
    * `AWS_SECRET_ACCESS_KEY` 
    * `AZURE_STORAGE_KEY`
  
  * To mask additional environment variables, add their keys to the `extra_keys` list. 
  For example, to hide the value of a custom environment variable named `MY_SPECIAL_PASSWORD`, set `extra_keys: ["MY_SPECIAL_PASSWORD"]`

  * By default, `parse_embedded_urls` is set to `true`, so agent will also hide passwords in URLs and handle environment variables
    containing docker commands

  ```
  hide_docker_command_env_vars {
    enabled: true 
    extra_keys: ["MY_SPECIAL_PASSWORD"]
    parse_embedded_urls: true
  }
  ```

---

**`agent.ignore_requested_python_version`** (*bool*)

  * Indicates whether to ignore any requested Python version 
  
  * The values are:
    
    * `true` - ignore any requested Python version
    * `false` - if a task was using a specific Python version, and the system supports multiple versions, the agent will 
      use the requested Python version (default)

___

**`agent.protected_docker_extra_args`** (*[string]*)   

* Prevent listed task docker arguments from being used if they are already specified in `agent.extra_docker_arguments`. 

---

**`agent.python_binary`** (*string*)
        
* Set the Python version to use when creating the virtual environment, and when launching the task. For example, `/usr/bin/python3` or `/usr/local/bin/python3.6`.
        
---
        
**`agent.reload_config`** (*bool*)
        
* Indicates whether to reload the configuration each time the worker daemon is executed.

---
        
**`agent.translate_ssh`** (*bool*)

* Translate HTTPS communication to SSH
        
---

        
**`agent.venvs_dir`** (*string*)
        
* The target folder for virtual environments builds that are created when executing a task.
        
---
        
**`agent.worker_id`** (*string*)
        
* When creating a worker, assign the worker an ID.

    * If specified, a unique name for the worker. For example, `clearml-agent-machine1:gpu0`.
    * If not specified, the following is used: `<hostname>:<process_id>`.

        For example, `MyHost:12345`.
        
        Alternatively, specify the environment variable `CLEARML_WORKER_ID` to override this worker name.
        
---
        
**`agent.worker_name`** (*string*)
            
* Use to replace the hostname when creating a worker if `agent.worker_id` is not specified. For example, if `worker_name` 
  is `MyMachine` and the `process_id` is `12345`, then the worker is named `MyMachine.12345`.

    Alternatively, specify the environment variable `CLEARML_WORKER_NAME` to override this worker name.
        
<br/>

#### agent.default_docker
        
**`agent.default_docker`** (*dict*)
        
* Dictionary containing the default options for workers running in [Docker mode](../clearml_agent/clearml_agent_execution_env.md#docker-mode).
These settings define which Docker image and arguments should be used unless [explicitly overridden through the UI or an agent](../clearml_agent/clearml_agent_execution_env.md#docker-mode). 
  * **`agent.default_docker.image`** (*str*) - Specifies the default Docker image to use.
  * **`agent.default_docker.arguments`** ([*str*]) - Specifies the list of options to pass to the Docker container. For 
  example: `arguments: ["--ipc=host", ]`.
  * **`agent.default_docker.match_rules`** (*[dict]*)

    :::important[Enterprise Feature]
    The `match_rules` configuration option is available under the ClearML Enterprise plan.
    :::
    
    * Lookup table of rules that determine the default container and arguments when running a worker in Docker mode. The 
    first matched rule will be picked, according to rule order.  
    * Each dictionary in the list lays out rules, and the container and container arguments to be used if the rules are 
    matched.  
  
    :::note[Match rule arguments]
    `default_docker.match_rules.arguments` should be formatted as a single string (for example: `"-e VALUE=1 --ipc=host"`),
    unlike  `agent.default_docker.arguments`
    :::
    
    :::note
    `match_rules` are ignore if `--docker <container>` is passed in the command line. 
    :::
    
    * The rules can be: 
      * `script.requirements` - Match all script requirements
      * `script.repostiry`, `script.branch` - Match based on Git repository or branch where the script is stored
      * `script.binary` - Match binary executable used to launch the entry point
      * `project` - Match the Task project's name
    * Matching is done via regular expression. For example `"^searchme$"` will match exactly the `"searchme"` string, and `^examples` 
    will match that starts with `examples` (e.g., `examples`, `examples/sub_project`).
    * Examples: 
      *  In the example configuration below, the rules match tasks where the Python binary is `python3.6`, `tensorflow~=2.6` 
      is required, the script's Git repository is `/my_repository/`, the branch is `main`, and the task's project is 
      `project/sub_project`. If all conditions are met, the `nvidia/cuda:10.1-cudnn7-runtime-ubuntu18.04` image is used 
      with the argument `-e define=value`.
       
         ```
         agent {
           default_docker {
             match_rules [
               {
                 image: "nvidia/cuda:10.1-cudnn7-runtime-ubuntu18.04"
                 arguments: "-e define=value"
                 match: {
                   script {
                     # Optional: must match all requirements (not partial)
                     requirements: {
                       # version selection matching PEP-440
                       pip: {
                         tensorflow: "~=2.6"
                       },
                     }
                     # Optional: matching based on regular expression, example: "^exact_match$"
                     repository: "/my_repository/"
                     branch: "main"
                     binary: "python3.6"
                   }
                   # Optional: matching based on regular expression, example: "^exact_match$"
                   project: "project/sub_project"
                 }
               }
             ]
           }
         }
         ```
                    
      * In the example configuration below, two `match_rules` are used to specify different Docker images based on 
      the Python binary version. The first rule applies the `python:3.6-bullseye` image with the `--ipc=host` argument 
      when the task requires `python3.6`. The second rule applies the `python:3.7-bullseye` image with the same argument 
      when the script requires `python3.7`. If no match is found, the default `nvidia/cuda:11.0.3-cudnn8-runtime-ubuntu20.04` 
      image is used.
        
            ```
            agent {
              default_docker: {
                image: "nvidia/cuda:11.0.3-cudnn8-runtime-ubuntu20.04",
                match_rules: [
                  {
                    image: "python:3.6-bullseye"
                    arguments": "--ipc=host"
                    match: {
                      script {
                        binary: "python3.6$"
                      },
                    }
                  },
                  {
                    image: "python:3.7-bullseye"
                    arguments: "--ipc=host"
                    match: {
                      script {
                        binary: "python3.7$"
                      },
                    }
                  },
                ]
              }
            }
            ```


<br/>

#### agent.package_manager

**`agent.package_manager`** (*dict*)
        
* Dictionary containing the options for the Python package manager. 
* The currently supported package managers are
  * pip
  * conda 
  * uv, if the root repository contains a `uv.lock` or `pyproject.toml` file
  * poetry, if the repository contains a `poetry.lock` or `pyproject.toml` file
        
---
        
**`agent.package_manager.conda_channels`** (*[string]*)
        
* If conda is used, then this is the list of conda channels to use when installing Python packages.
        
---

**`agent.package_manager.conda_full_env_update`** (*bool*)

* Enables update of conda environment (Conda environment does not update by default as it might break)

---

**`agent.package_manager.conda_env_as_base_docker`** (*bool*)

* Uses conda environment for execution (like a docker)

---

**`agent.package_manager.use_conda_base_env`** (*bool*)

* When set to `True`, installation will be performed into the base Conda environment. Use in [Docker mode](../clearml_agent/clearml_agent_execution_env.md#docker-mode). 

___

**`agent.package_manager.extra_index_url`** (*[string]*)
        
* A list of URLs for additional artifact repositories when installing Python packages.

---

**`agent.package_manager.extra_pip_install_flags`** (*[string]*)

* A list of additional flags to use when the agent install packages. For example: `["--use-deprecated=legacy-resolver", ]`

---
        
**`agent.package_manager.force_upgrade`** (*bool*)
           
        
* Indicates whether to force an upgrade of Python packages.

    The values are:
    
    * `true` - Force
    * `false` - Do not force
        
---

**`agent.package_manager.pip_version`** (*string*)

* The `pip` version to use. For example, `"<20"`, `"==19.3.1"`, `""` (empty string will install the latest version).

---

**`agent.package_manager.poetry_version`** (*string*)

* The `poetry` version to use. For example, `"<2"`, `"==1.1.1"`, `""` (empty string will install the latest version).

---

**`agent.package_manager.poetry_install_extra_args`** (*list*)

* List extra command-line arguments to pass when using `poetry` 
---

**`agent.package_manager.post_optional_packages`** (*string*)
        
* A list of optional packages that will be installed after the required packages. If the installation of an optional post 
  package fails, the package is ignored, and the virtual environment process continues.


---

**`agent.package_manager.post_packages`** (*[string]*)
        
* A list of packages that will be installed after the required packages.

___
        
**`agent.package_manager.priority_optional_packages`** (*[string]*)

* A list of optional priority packages to be installed before the rest of the required packages, but in case a 
  package installation fails, the package will be ignored, and the virtual environment process will continue.

---

**`agent.package_manager.priority_packages`** (*[string]*)

* A list of packages with priority to be installed before the rest of the required packages. For example: `["cython", "numpy", "setuptools", ]`

---

**`agent.package_manager.pytorch_resolve`** (*str*)

* Set the PyTorch resolving mode. The options are:
  * `pip` (default) - Sets extra index based on cuda and lets pip resolve
  * `none` - No resolving. Install PyTorch like any other package
  * `direct` - Resolve a direct link to the PyTorch wheel by parsing the pytorch.org pip repository and matching the 
  automatically detected cuda version with the required PyTorch wheel. If the exact cuda version is not found for the 
  required PyTorch wheel, it will try a lower cuda version until a match is found

---

<a id="system_site_packages"></a>

**`agent.package_manager.system_site_packages`** (*bool*)
        
* Indicates whether Python packages for virtual environments are inherited from the system when building a virtual environment 
  for a task.

    The values are:
    
    * `true` - Inherit
    * `false` - Do not inherit (load Python packages)
        
---

**`agent.package_manager.torch_nightly`** (*bool*)
        
* Indicates whether to support installing PyTorch Nightly builds.

    The values are:
    
    * `true` - If a stable `torch` wheel is not found, install the nightly build.
    * `false` - Do not install.

:::note
Torch Nightly builds are ephemeral and are deleted from time to time.
:::

---
        
**`agent.package_manager.type`** (*string*)
        
* Indicates the type of Python package manager to use.

    The values are:
    
    * `pip`
    * `conda`
    * `poetry`
    * `uv`
  
* If `pip` or `conda` are used, the agent installs the required packages based on the "Python Packages" section of the 
  Task. If the "Python Packages" section is empty, it will revert to using `requirements.txt` from the repository's root 
  directory. 
* If `poetry` is selected, and the root repository contains `poetry.lock` or `pyproject.toml`, the "Python 
  Packages" section is ignored, and `poetry` is used. If `poetry` is selected and no lock file is found, it reverts to 
  `pip` package manager behaviour.
* If `uv` is selected, and the root repository contains `uv.lock` or `pyproject.toml`, the "Python 
  Packages" section is ignored, and `uv` is used. If `uv` is selected and no lock file is found, it reverts to 
  `pip` package manager behaviour.

---

**`agent.package_manager.uv_files_from_repo_working_dir`** (*bool*) 

* If set to `true`, the agent will look for the `uv.lock` or `pyproject.toml` file in the provided directory path instead of 
  the repository's root directory.

---

**`agent.package_manager.uv_sync_extra_args`** (*list*)

* List extra command-line arguments to pass when using `uv`. 

---

**`agent.package_manager.uv_sync_locked_if_lock_file`** (*bool*)

* If `True` (default), passes `--locked` to `uv sync` when a lockfile exists in the repository.

---

**`agent.package_manager.uv_version`** (*string*)

* The `uv` version requirements. For example, `">0.4"`, `"==0.4"`, `""` (empty string will install the latest version).


<br/>

#### agent.pip_download_cache
        
**`agent.pip_download_cache`** (*dict*)
        
* Dictionary containing pip download cache options.
        
---
        
**`agent.pip_download_cache.enabled`** (*bool*)
        
* Indicates whether to use a specific cache folder for Python package downloads.

    The values are:
    
    * `true` - Use a specific folder which is specified in the option `agent.pip_download_cache.path`
    * `false` - Do not use a specific folder.
        
---
        
**`agent.pip_download_cache.path`** (*string*)
        
* If `agent.pip_download_cache.enabled` is `true`, then this specifies the cache folder.

<br/>

#### agent.snug

**`agent.snug`** (*dict*)

* Dictionary containing options for SNUG, the agent's opt-in LLM usage metering module. When enabled, SNUG meters the 
  token and byte usage of LLM calls made by tasks and reports it to ClearML. It does not weaken TLS (certificate 
  validation stays in the task's own TLS library), and it only meters hosts that match the [whitelist](#snug_whitelist).

---

<a id="snug_enabled"></a>

**`agent.snug.enabled`** (*bool*)

* Enables or disables SNUG. When `false` (default), SNUG is turned off and has no effect on the agent.
* The environment variable `CLEARML_AGENT_SNUG_ENABLED` overrides this configuration option.

---

<a id="snug_app_mode"></a>

**`agent.snug.app_mode`** (*string*)

* Opt-in metering for desktop and CLI AI apps that statically link their TLS stack and so cannot be metered by the default 
  mechanism. When set, the agent launches a local forward proxy and routes the app's traffic through it.
* The values are:
  * `""` (default) - Disable app mode
  * `claude_desktop` - Built-in profile for Claude Desktop
  * `cli` - Generic mode for terminal AI coding CLIs (for example, Claude Code, Codex, OpenCode). Set the binary to wrap 
    with `agent.snug.wrap_bins` and its runtime with `agent.snug.wrap_kind`
* The environment variable `CLEARML_AGENT_SNUG_APP_MODE` overrides this configuration option.

---

<a id="snug_wrap_bins"></a>

**`agent.snug.wrap_bins`** (*string*)

* For `app_mode: "cli"`: comma- or space-separated basenames of the CLI binaries to wrap on `PATH` (for example, `"claude"` 
  or `"codex"`).
* The environment variable `CLEARML_AGENT_SNUG_WRAP_BINS` overrides this configuration option.

---

<a id="snug_wrap_kind"></a>

**`agent.snug.wrap_kind`** (*string*)

* For `app_mode: "cli"`: the CA-trust and proxy recipe that matches the CLI's runtime. The values are:
  * `node_bun` (default) - Node or Bun runtimes (uses `NODE_EXTRA_CA_CERTS`)
  * `rust_ssl_cert` / `go_ssl_cert` - Rust or Go runtimes (uses `SSL_CERT_FILE` with a combined CA bundle)
* The environment variable `CLEARML_AGENT_SNUG_WRAP_KIND` overrides this configuration option.

---

<a id="snug_report_usage_events"></a>

**`agent.snug.report_usage_events`** (*bool*)

* When `true`, report metered token counts to the ClearML Server so usage appears in the AI usage dashboard. Only 
  whitelist-matched hosts are reported. Default: `false`.
* The environment variable `CLEARML_AGENT_SNUG_REPORT_USAGE_EVENTS` overrides this configuration option.

:::info Enterprise Feature
Reporting usage events requires a ClearML Enterprise server.
:::

---

<a id="snug_report_task_metrics"></a>

**`agent.snug.report_task_metrics`** (*bool*)

* When `true`, report metered per-request usage to the task's own **SCALARS** tab. Only whitelist-matched hosts are 
  reported. Select the reported signals with `agent.snug.task_metrics_fields`. Default: `false`.
* The environment variable `CLEARML_AGENT_SNUG_REPORT_TASK_METRICS` overrides this configuration option.

---

<a id="snug_task_metrics_fields"></a>

**`agent.snug.task_metrics_fields`** (*[string]*)

* The per-request signals reported to the task's **SCALARS** tab when `agent.snug.report_task_metrics` is enabled. 
  Each field is reported as its own scalar plot, with a series per provider/host. By default, all fields are reported:
  * `tokens_in` - Fresh (non-cached) prompt tokens
  * `tokens_out` - Response (completion) tokens
  * `cache_read_tokens` - Prompt tokens served from the provider cache
  * `cache_write_tokens` - Prompt tokens written into the provider cache
  * `requests` - Cumulative count of metered requests
  * `latency_ms` - Time from request start to completion
  * `bytes_tx` / `bytes_rx` - Plaintext bytes sent / received
  * `tool_calls` / `tool_call_errors` - Tool activity: a signal series, a per-tool series, and cumulative totals
* For Anthropic, OpenAI, and Gemini, token counts are the exact usage reported by the provider. For other hosts, they 
  are estimates based on the configured tokenizer.
* The environment variable `CLEARML_AGENT_SNUG_TASK_METRICS_FIELDS` (comma-separated) overrides this configuration option.

---

<a id="snug_whitelist"></a>

**`agent.snug.whitelist`** (*dict*)

* The hosts that SNUG meters. It contains:
  * `version` - Whitelist format version (`1`)
  * `default_action` - How to handle hosts that do not match any rule: `meter` (count bytes) or `ignore` (pass through untouched)
  * `rules` - List of rules, each with the following fields:
    * `host` - Case-insensitive host name. A leading and/or trailing `*` acts as a wildcard (for example, `*.anthropic.com`, 
      `api.openai.*`, `*googleapis*`, or `*` for any host)
    * `path_prefix` - Path prefix to match (default: `/`)
    * `inject_headers` - Whether to add `project:` / `session:` attribution headers to requests (default: `false`). 
      Enable only when a downstream system (such as your own LLM gateway) uses these headers to attribute requests to tasks
    * `tokenizer` - Tokenizer used for estimates: `claude`, `cl100k`, or `approx` (default)
* By default, the whitelist meters `api.openai.com`, `api.anthropic.com`, `claude.ai`, and `generativelanguage.googleapis.com` 
  without injecting headers. Set `rules: []` for an empty whitelist.
* The whitelist is merged across configuration layers: a whitelist set by an administrator in the configuration vault 
  is a protected base. A user's `clearml.conf` whitelist can add hosts on top of it, but cannot remove or override 
  administrator rules.

---

**`agent.snug.default_tokenizer`** (*string*)

* Tokenizer applied to connections without a whitelist rule, so token estimates are available for every metered request. 
  Whitelist rules can override it per host. The values are: `claude`, `cl100k`, or `approx` (default).

---

<a id="snug_call_history"></a>

**`agent.snug.call_history`** (*string*)

* Call-history capture mode: logs the most recent full request/response pairs to LLM providers, for debugging. 
  Credentials are redacted. The values are:
  * `off` (default) - Capture nothing
  * `collect` - Keep the pairs in a buffer without printing them
  * `dump` - Print the buffered pairs once, then revert to `collect`
  * `continuous` - Print each request/response pair as it completes
* The environment variable `CLEARML_AGENT_SNUG_CALL_HISTORY` overrides this configuration option.
* You can change the mode for a specific task while it is running by setting the `_snug_call_history` user property in the task's 
  **CONFIGURATION > USER PROPERTIES**.

---

**`agent.snug.call_history_buffer`** (*integer*)

* Number of most recent request/response pairs kept in the call-history buffer. Default: `50`.

---

**`agent.snug.call_history_cap_bytes`** (*integer*)

* Maximum number of bytes captured per direction (request and response each) for a call-history entry. Entries exceeding 
  this size are truncated. Set to `0` for no limit. Default: `262144`.

---

**`agent.snug.poll_interval_sec`** (*integer*)

* How often (in seconds) to check the task's user properties for SNUG setting changes. Default: `10`.

---

**`agent.snug.aggregator_url`** (*string*)

* Endpoint to forward metered request events to, for sending usage data to a system other than the ClearML Server. 
  Events are batched and sent as newline-delimited JSON (`application/json-lines`). Default: `null` (disabled).

---

<a id="snug_debug_log"></a>

**`agent.snug.debug_log`** (*bool*)

* When `true`, print verbose SNUG diagnostics for every process. Errors are always logged. Default: `false`.
* The environment variable `CLEARML_AGENT_SNUG_DEBUG_LOG` overrides this configuration option.

:::tip Per-task SNUG controls
Users can adjust SNUG for an individual task by adding the following user properties in the task's **CONFIGURATION > USER PROPERTIES** 
(before launch or while the task is running):
* `_snug_call_history` - Call-history capture mode (`off`, `collect`, `dump`, or `continuous`)
* `_snug_whitelist` - Additional hosts to meter for this task, as a comma/space/newline-separated host list or a JSON list 
  of whitelist rules (for example, `[{"host": "api.my-llm.com", "inject_headers": true}]`). Administrator rules always take precedence
* `_snug_user_properties_poll_rate` - How often (in seconds) to re-read these properties
:::

<br/>

#### agent.vcs_cache
        
**`agent.vcs_cache`** (*dict*)
        
* Dictionary containing version control system clone cache folder.
        
---
        
**`agent.vcs_cache.enabled`** (*bool*)
        
* Indicates whether the version control system cache is used. 

    The values are:

    * `true` - Use cache
    * `false` - Do not use cache
    
---
        
**`agent.vcs_cache.path`** (*string*)
        
* The version control system cache clone folder when executing tasks.

---

**`agent.vcs_cache.lock_timeout_sec`** (*integer*)

* Number of seconds to wait for another agent holding the lock of a cached repository. Default: `300`.
* On timeout, the repository is cloned directly into the task's working folder, without using the cache.

---

**`agent.vcs_cache.temp_cache_on_lock_timeout`** (*bool*)

* Set to `true` to revert to the legacy behavior on lock timeout: clone into a new temporary VCS cache folder (named 
  `<name>.<hash>_<digits>`), which is removed once the repository is copied into the task's working folder. Default: `false`.

---

**`agent.vcs_cache.cleanup_orphans`** (*bool*)

* On agent startup, remove leftover VCS cache folders created by older agent versions when the repository lock timed 
  out (folders named `<name>.<hash>_<digits>`). Default: `true`.

---

**`agent.vcs_cache.orphan_min_age_sec`** (*integer*)

* When `agent.vcs_cache.cleanup_orphans` is enabled, only remove leftover folders older than this value (in seconds). 
  Newer folders might still be in use by an older agent running alongside. Default: `432000` (5 days).
     
<br/>

#### agent.venvs_cache

**`agent.venvs_cache`** (*dict*)

* Dictionary containing virtual environment cache options.

---

**`agent.venvs_cache.free_space_threshold_gb`** (*integer*)

* Minimum required free space to allow for cache entry.
* Disable minimum by passing 0 or negative value.
---

**`agent.venvs_cache.max_entries`** (*integer*)

* Maximum number of cached virtual environments.

---

**`agent.venvs_cache.path`** (*string*)

* Folder of the virtual environment cache.
* Uncomment to enable virtual environment caching.

<br/>

#### agent.venv_update

:::note
This option is deprecated. Use `venvs_cache` and set `venvs_cache.path` instead. 
:::

**`agent.venv_update`** (*dict*)
        
* Dictionary containing virtual environment update options.
        
---
        
**`agent.venv_update.enabled`** (*bool*)
        
* Indicates whether to use accelerated Python virtual environment building (this is a beta feature).

    The values are:
    
    * `true` - Accelerate
    * `false` - Do not accelerate (default value)

<a class="tr_top_negative" name="api"></a>

### api section

**`api`** (*dict*)

Dictionary of configuration options for the ClearML Server API, web, and file servers and credentials.

---

**`api.api_server`** (*string*)
        
* The URL of your ClearML API server. For example, `https://api.MyDomain.com`.
        
---
        
**`api.web_server`** (*string*)
        
* The URL of your ClearML web server. For example, `https://app.MyDomain.com`.
        
---

**`api.files_server`** (*string*)
        
* The URL of your ClearML file server. For example, `https://files.MyDomain.com`.
        
:::warning
You must use a secure protocol with ``api.web_server``, ``api.files_server``, and ``api.api_server``. Use `https`, not `http`. 
:::

---

**`api.http.default_method`** (*string*)

* Set the request method for all API requests and auth login. This can be useful when `GET` requests with payloads are 
blocked by a server, and `POST` requests can be used instead. The request options are: "GET", "POST", "PUT".   

:::warning
This configuration option is experimental, and has not been vigorously tested, so it may have unintended consequences. 
:::
  
<br/>

#### api.credentials
        
**`api.credentials`** (*dict*)
        
* Dictionary of API credentials. 
  Alternatively, specify the environment variable `CLEARML_API_ACCESS_KEY` / `CLEARML_API_SECRET_KEY` to override these keys.

        
---
        
**`api.credentials.access_key`** (*string*)
        
* Your ClearML access key.
        
---
        
**`api.credentials.secret_key`** (*string*)
        
* Your ClearML credentials.
        
---

**`api.verify_certificate`** (*bool*)
        
* Indicates whether to verify the host SSL certificate. 

    The values are:

    * `true` - Verify   
    * `false` - Do not verify.
    * `path/to/certificate` - The certificate file to use for verification.

:::warning
Set to False only if required.
:::

<a class="tr_top_negative" name="sdk"></a>

<br/>

### sdk section

**`sdk`** (*dict*)

* Dictionary that contains configuration options for the ClearML Python Package and related options, including storage, 
metrics, network, AWS S3 buckets and credentials, Google Cloud Storage, Azure Storage, log, and development. 

<br/>

#### sdk.aws

**`sdk.aws`** (*dict*)

* Dictionary with AWS storage options. Parameters include: 
 
  * **`sdk.aws.boto3`** (*dict*) - Boto3-specific AWS storage options:

    * `max_multipart_concurrency` (*integer*) - Maximum number of threads making requests for a transfer.
    * `multipart_threshold` (*integer*) - Transfer size threshold (in bytes). For transfers above this threshold, 
    Boto3 will automatically use multipart uploads/downloads/copies.
    * `multipart_chunksize` (*integer*) - Size of each part in a multipart transfer (in bytes).
    * `pool_connections` (*integer*) - Maximum number of Boto3 pool connections.
    * `connect_timeout` (*float* or *integer*) - Time till a timeout exception is thrown when attempting to make a 
    connection (in seconds). Default is 60 seconds. 
    * `signature_version` (*string*) - AWS Signature version to use when signing requests. 
    * `read_timeout` (*float* / *integer*) - Time till a timeout exception is thrown when attempting to read from a 
    connection (in seconds). The default is 60 seconds.
    * `s3` (*dict*) - Additional S3-specific configuration passed to Boto3 client. Configuration options include:
      * `addressing_style` (*string*) - Override the S3 URL addressing style. Options are: "auto", "virtual", "path".
      * `payload_signing_enabled` (*bool*) - Specifies whether to compute and send a checksum with every request.
      * For more information and configuration options, see the [Boto3 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html).
  
  * **`sdk.aws.s3`** (*dict*) - AWS S3 options:
    * `credentials` (*[dict]*) - List of dictionaries specifying credentials for individual S3 buckets or hosts.See more information [below](#sdkawss3credentials). 
    * `key` (*string*) - Default access key for buckets not specified in `sdk.aws.s3.credentials`.
    * `secret` (*string*) - Default secret access key for buckets not specified in `sdk.aws.s3.credentials`.
    * `profile` (*string*) -  Default AWS profile for buckets not specified in `sdk.aws.s3.credentials`.
    * `region` (*string*) - Default region for buckets not specified in `sdk.aws.s3.credentials`.
    * `extra_args` (*dict*) - Additional [ExtraArgs](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-uploading-files.html#the-extraargs-parameter) 
    passed to Boto3 when uploading files. Can be set per bucket under `sdk.aws.s3.credentials`.
    * `use_credentials_chain` (*bool*) - Set to `true` to let Boto3 automatically locate credentials via environment 
    variables, credential files, or IAM role metadata instead of using explicit parameters (key and secret). See [Boto3 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html#configuring-credentials).
  
##### sdk.aws.s3.credentials

**`sdk.aws.s3.credentials`** (*[dict]*)

* List of dictionaries containing credentials for individual S3 buckets or hosts for individual buckets. Each dictionary 
  can override the default credentials for a specific bucket or host. Each dictionary can contain the following options:

  * `bucket` (*string*) - Bucket name. See the [AWS documentation](https://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html) for bucket naming restrictions.
  * `host` (*string*) - Optional host URL (and optionally port). When set, these credentials apply to any bucket on the host
  * `key` (*string*): 
    * If `bucket` is specified, the key applies only to that bucket. 
    * If `host` is specified, the key applies to all buckets on that host.
  * `secret` (*bool*):
    * If `bucket` is specified, the secret applies only to that bucket. 
    * If `host` is specified, the secret applies to all buckets on that host.
  * `multipart` (*bool*) - Whether to enable multipart uploads.
    * `true` - Enabled
    * `false` - Disabled
  * `secure` (*string*) - Whether the host is secure.
    * `true` - Secure
    * `false` - Not secure
  * `verify` (*string* / *bool*) - Whether to verify SSL certificates:
    * `true` (default) - Verify 
    * `false` - Skip SSL verification
    * Provide a path/URL to a CA bundle.

* Other keys from `sdk.aws.s3` such as `region`, `profile`, and `extra_args` are also available per bucket/host and behave 
  the same as the defaults under `sdk.aws.s3`.

<br/>

#### sdk.azure.storage

**`sdk.azure.storage.containers`** (*[dict]*)
    
* List of dictionaries, each dictionary contains credentials for an Azure Storage container.
    
---

**`sdk.azure.storage.containers.account_key`** (*string*)
    
* For Azure Storage, this is the credentials key.
    
---

**`sdk.azure.storage.containers.account_name`** (*string*)
    
* For Azure Storage, this is the account name.
    
---

**`sdk.azure.storage.containers.container_name`** (*string*)
    
* For Azure Storage, this is the container name.

<br/>

#### sdk.dataset

**`sdk.dataset.preview`** (*[dict]*)

* Set limits for the objects that are logged as dataset previews:
  * **`sdk.dataset.preview.media`** (*dict*) - Set limits for media files that are logged as dataset previews. Available 
  options:
    * **`sdk.dataset.preview.media.max_file_size`** (*int*) - Maximum file size in bytes of a preview object (e.g. image, 
    video, html, etc.). Files exceeding this size will not be reported as previews. 
    * **`sdk.dataset.preview.media.image_count`** (*int*) - The maximum number of image files reported as previews
    * **`sdk.dataset.preview.media.video_count`** (*int*) - The maximum number of video files reported as previews
    * **`sdk.dataset.preview.media.audio_count`** (*int*) - The maximum number of image files reported as previews
    * **`sdk.dataset.preview.media.html_count`** (*int*) - The maximum number of html files reported as previews
    * **`sdk.dataset.preview.media.json_count`** (*int*) - The maximum number of json files reported as previews
  * **`sdk.dataset.preview.tabular`** (*dict*) - Set limits for tabular files that are logged as dataset previews. Available 
  options:
    * **`sdk.dataset.preview.tabular.row_count`** (*int*) - The maximum number of rows for each tabular file reported as a preview. By default, it will report only the first 10 rows from a file
    * **`sdk.dataset.preview.tabular.table_count`** (*int*) - The maximum number of tables reported as preview in a dataset


#### sdk.development
    
**`sdk.development`** (*dict*)
    
* Dictionary of development mode options.
    
---

**`sdk.development.artifacts`** (*dict*)
* Control default behavior when logging task artifacts:
  * **`sdk.development.artifacts.default_pandas_dataframe_extension_name`** (*str*)
    * Set the default `extension_name` for pandas `DataFrame` objects 
    * Valid values are: `.csv.gz`, `.parquet`, `.feather`, `.pickle`
    * This value can be overridden by the `extension_name` argument supplied to `Task.upload_artifact()`
  * **`sdk.development.artifacts.auto_pickle`** (*bool*)
    * If `true` and the artifact is not of a specific type (`pathlib2.Path`, `dict`, `pandas.DataFrame`, `numpy.ndarray`, 
    `PIL.Image`, url string, `local_file` string), the artifact will be
    pickled and uploaded as a pickle file artifact (with the `.pkl` file extension).
    * If `false`, the auto-pickle behavior is disabled in the artifact upload
    * This value can be overridden by the `auto_pickle` argument supplied to `Task.upload_artifact()` 

---
    
**`sdk.development.default_output_uri`** (*string*) <a class="tr_top_negative" id="config_default_output_uri"></a> 
    
* The default output destination for model checkpoints (snapshots) and artifacts. If the `output_uri` parameter is not provided 
  when calling [`Task.init()`](../references/sdk/task.md#taskinit), then use the destination in `default_output_uri`.
    

---
 
**`sdk.development.detailed_import_report`** (*bool*)

* If `true` (default is `false`), provide a detailed report of all Python package imports as comments inside the "Python Packages" section.

---

**`sdk.development.detect_with_conda_freeze`** (*bool*)

* If `true` (default is `false`), instead of analyzing the code with Pigar, analyze with `conda freeze`

---

**`sdk.development.detect_with_pip_freeze`** (*bool*)

* If `true` (default is `false`), instead of analyzing the code with Pigar, analyze with `pip freeze`

---

**`sdk.development.default_shell_binary`** (*str*)

* Path to the executable binary [`Task.create()`](../references/sdk/task.md#taskcreate) will use as the default value 
  for the new task’s `script.binary`,

---


**`sdk.development.force_analyze_entire_repo`** (*bool*)
      
* Default auto-generated requirements optimize for smaller requirements. 
* The values are:
  * `true` - Analyze the entire repository regardless of the entry point.
  * `false`- First analyze the entry point script, if it does not contain other local files, do not analyze the entire repository.

---

<a id="log_env_var"></a>

**`sdk.development.log_os_environments`** (*[string]*)

* Log specific environment variables. OS environments are listed in the UI, under a task's  
  **CONFIGURATION > HYPERPARAMETERS > Environment** section. 
  Multiple selected variables are supported including the suffix `*`. For example: `"AWS_*"` will log any OS environment 
  variable starting with `"AWS_"`. Example: `log_os_environments: ["AWS_*", "CUDA_VERSION"]`
        
* This value can be overwritten with OS environment variable `CLEARML_LOG_ENVIRONMENT=AWS_*,CUDA_VERSION`. 

---
    
**`sdk.development.store_uncommitted_code_diff`** (*bool*)
    
* For development mode, indicates whether to store the uncommitted `git diff` or `hg diff` in the task manifest. 

    The values are:

    * `true` - Store the `diff` in the `script.requirements.diff` section
    * `false` - Do not store the diff.
    
---

**`sdk.development.suppress_update_message`** (*bool*)

* If `true` (default `false`), *clearml* update messages will not be printed to the console. 
  
* This value can be overwritten with OS environment variable `CLEARML_SUPPRESS_UPDATE_MESSAGE=1`
        
---

**`sdk.development.support_stopping`** (*bool*)
    
* For development mode, indicates whether to allow stopping a task if the task was aborted externally, its status was changed, or it was reset.

    The values are:
    
    * `true` - Allow
    * `false` - Do not allow
    
---
    
<a id="task_reuse"></a>

**`sdk.development.task_reuse_time_window_in_hours`** (*float*)
    
* For development mode, the number of hours after which a task with the same project name and task name is reused.
    
---
    
**`sdk.development.vcs_repo_detect_async`** (*bool*)
    
* For development mode, indicates whether to run version control repository detection asynchronously. 

    The values are:

    * `true` - Run asynchronously
    * `false` - Do not run asynchronously

---

**`sdk.development.vcs_detect_superproject`** (*bool*)

* For development mode, indicates whether to detect the git super-project when a script runs inside a git submodule. 
  When enabled, ClearML logs the outermost super-project (the top-level repository containing the submodule) as the 
  task's repository, with the entry point relative to the super-project root. Uncommitted changes in the submodule are 
  still captured in the super-project's diff.
  
  The values are:

    * `true` - Detect the super-project
    * `false` - Use the submodule as the repository (default)

* The `CLEARML_VCS_DETECT_SUPERPROJECT` [environment variable](env_vars.md#vcs) overrides this option.

<br/>

##### sdk.development.worker
    
**`sdk.development.worker`** (*dict*)
    
* Dictionary of development mode options for workers.
    
---
    
**`sdk.development.worker.log_stdout`** (*bool*)
    
* For development mode workers, indicates whether all stdout and stderr messages are logged.
 
    The values are:
    
    * `true` - Log all
    * `false` - Do not log all

---

**`sdk.development.worker.max_wait_for_first_iteration_to_start_sec`** (*integer*)
        
* Maximum time (in seconds) for allowing the resource monitoring to switch back to reporting iterations as the x-axis 
after initially starting to report "seconds from start." If the specified time limit is exceeded, the resource monitoring
will continue reporting using "seconds from start" as the x-axis.

---
 
**`sdk.development.worker.ping_period_sec`** (*integer*)
        
* For development mode workers, the interval in seconds for a worker to ping the server testing connectivity.
        
---

**`sdk.development.worker.report_event_flush_threshold`** (*integer*)

* The number of events that trigger a report 

---
        
**`sdk.development.worker.report_global_mem_used`** (*bool*)

* Compatibility feature to report memory usage for the entire machine
  
  The values are: 
  * `true` - Report memory usage for the entire machine
  * `false` (default) - Report memory usage only on the running process and its sub-processes

---

**`sdk.development.worker.report_period_sec`** (*integer*)
        
* For development mode workers, the interval in seconds for a development mode ClearML worker to report.
        
---

**`sdk.development.worker.report_start_sec`** (*integer*)
        
* The number of seconds after which the development mode worker starts resource reporting.    

---

**`sdk.development.worker.wait_for_first_iteration_to_start_sec`** (*integer*)
        
* Controls how long (in seconds) to wait for iteration reporting to be used as x-axis for resource monitoring. If iteration
reporting is unavailable once time is exceeded, "seconds from start" will be used for the x-axis. 

<br/>

#### sdk.google.storage

**`sdk.google.storage`** (*dict*)
        
* Dictionary of Google Cloud Storage credentials.
        
---

**`sdk.google.storage.project`** (*string*)
        
* For Google Cloud Storage, the name of project.
        
---

**`sdk.google.storage.credentials_json`** (*string*)
        
* For Google Cloud Storage, the file path for the default Google storage credentials JSON file.

<br/>

##### sdk.google.storage.credentials

**`sdk.google.storage.credentials`** (*[dict]*)

* A list of dictionaries, with specific credentials per bucket and subdirectory

---

**`sdk.google.storage.credentials.bucket`** (*string*)
        
* For Google Cloud Storage, if specifying credentials by the individual bucket, the name of the bucket.
        
---

**`sdk.google.storage.credentials.credentials_json`** (*string*)
        
* For Google Cloud Storage, if specifying credentials by the individual bucket, the file path for the default Google storage credentials JSON file.
        
---

**`sdk.google.storage.credentials.project`** (*string*)
        
* For Google Cloud Storage, if specifying credentials by the individual bucket, the name of the project.
        
---

**`sdk.google.storage.credentials.subdir`** (*string*)
        
* For Google Cloud Storage, if specifying credentials by the individual bucket, a subdirectory within the bucket.
        
<br/>

#### sdk.log
        
**`sdk.log`** (*dict*)
        
* Dictionary of log options.
        
---
        
**`sdk.log.disable_urllib3_info`** (*bool*)
        
* Indicates whether to disable `urllib3` info messages.
 
    The values are:
    
    * `true` - Disable
    * `false` - Do not disable
        
---
        
**`sdk.log.null_log_propagate`** (*bool*)
        
* As debugging feature, indicates whether to allow null log messages to propagate to the root logger (so they appear as stdout).
 
    The values are:
    
    * `true` - Allow
    * `false` - Do not allow
        
---
        
**`sdk.log.task_log_buffer_capacity`** (*integer*)
        
* The maximum capacity of the log buffer.
        
#### sdk.metrics
        
**`sdk.metrics`** (*dict*)
        
* Dictionary of metrics options.
        
---
        
**`sdk.metrics.file_history_size`** (*string*)
        
* The history size for debug files per metric / variant combination 
* Each metric / variant combination, `file_history_size` indicates the number of files stored in the upload destination
* Files are recycled so that `file_history_size` is the maximum number of files at any time.
        
---
        
**`sdk.metrics.matplotlib_untitled_history_size`** (*integer*)
        
* The maximum history size for `matplotlib` `imshow` files per plot title. 
* File names for the uploaded images are recycled so that the number of images stored in the upload destination for each matplotlib plot title 
will not exceed the value of `matplotlib_untitled_history_size`
        
---

**`sdk.metrics.plot_max_num_digits`** (*integer*)
        
* The maximum number of digits after the decimal point in plot reporting. This can reduce the report size.
        
---
        
**`sdk.metrics.plot_upload_destination`** (*str*)
        
* Upload destination for plots only (e.g. `"https://files.clearml.com"`). If set to a destination other than the ClearML 
  file server, plots will be uploaded as debug samples instead of being reported as plots.  

---
        
**`sdk.metrics.tensorboard_single_series_per_graph`** (*bool*)
    
:::note
This option is deprecated. This plot behavior is now controlled via the UI
:::

* Indicates whether plots appear using TensorBoard behavior where each series is plotted in its own graph (plot-per-graph).
 
    The values are:
    
    * `true` - Support TensorBoard behavior
    * `false` - Do not
        
<br/>

##### sdk.metrics.images
        
**`sdk.metrics.images`** (*dict*)
        
* Dictionary of metrics images options.
        
---
        
**`sdk.metrics.images.format`** (*string*)
        
* The image file format for generated debug images (such as "JPEG").
        
---
        
**`sdk.metrics.images.quality`** (*integer*)
        
* The image quality for generated debug images.

---
        
**`sdk.metrics.images.subsampling`** (*integer*)
        
* The image subsampling for generated debug images.
    
<br/>

#### sdk.network

**`sdk.network.file_upload_retries`** (*int*)
* Number of retries before failing to upload a file

---
        
**`sdk.network.iteration`** (*dict*)
        
* Dictionary of network iteration options.
        
---
        
**`sdk.network.iteration.max_retries_on_server_error`**` (*integer*)
        
* For retries when getting frames from the server, if the server returned an error (http code 500), then this is the maximum number of retries.
        
---
        
**`sdk.network.iteration.retry_backoff_factor_sec`** (*integer*)
        
* For retries when getting frames from the server, this is backoff factor for consecutive retry attempts. This is used to 
  determine the number of seconds between retries. The retry backoff factor is calculated as `{backoff factor} * (2 ^ ({number of total retries} - 1))`.
        
<br/>

##### sdk.network.metrics
        
**`sdk.network.metrics`** (*dict*)
        
* Dictionary of network metrics options.
        
---
        
**`sdk.network.metrics.file_upload_starvation_warning_sec`** (*integer*)
        
* The number of seconds before a warning is issued that file-bearing events are sent for upload, but no uploads occur.
        
---
        
**`sdk.network.metrics.file_upload_threads`** (*integer*)
        
* The number of threads allocated to uploading files when transmitting metrics for a specific iteration.
  
<br/>

#### sdk.storage

**`sdk.storage`** (*dict*)

* Dictionary of storage options.

<br/>

##### sdk.storage.cache
        
**`sdk.storage.cache`** (*dict*)
        
* Dictionary of storage cache options. The keys include:
  * `default_base_dir` (*str*) - The default base directory for caching. The default is the `<system_temp_folder>/clearml_cache`.
  * `default_cache_manager_size` (*int*) - Maximum number of files in the cache (default 100 files). This file-count-based 
  eviction strategy is used unless `disk_space_file_size_strategy.enabled` is set to `true` (see below).
  * `disk_space_file_size_strategy` (*dict*) - Options to control cache eviction based on disk space and file size, 
  instead of file count.
    * `enabled` (*bool*) - Master switch for the disk-space/file-size based cache eviction strategy. Default `false`: 
       the cache falls back to file-count-based eviction 
    * `size.max_used_bytes` (*str*) - Maximum size of the local cache directory. If set to `-1`, the directory can use 
      the available disk space. Specified in storage units (for example: `1GB`, `2TB`, `500MB`).
    * `size.min_free_bytes` (*str*) - Minimum amount of free disk space that should be left. If `size.max_used_bytes` is 
      set to `-1`, this configuration option will limit the cache directory maximum size to `free disk space - size.min_free_bytes`. 
      Specified in storage units (for example: `1GB`, `2TB`, `500MB`).
    * `size.cleanup_margin_percent` (*str*) - Percentage by which cache cleanup overshoots the target size, to avoid 
      cleanup thrashing (repeatedly cleaning up and immediately hitting the limit again). Default `5%`.
    * `zero_file_size_check` (*bool*) - If set to `True`, each cache hit will also check the cached file size, making sure 
      it is not zero (default `False`)
    * `file_entry_lookup_size` (*int*) - Size of an in-memory lookup table of URLs, used to accelerate cache-hit checks. 
      Set to `0` to disable (default).
    * `secondary` (*dict*) - Set up a secondary cache (acts as an L2 cache). When a request is made, the primary cache is 
      queried first. If the data is not in the primary cache, the secondary cache is queried. In case of a cache
      miss, the data will be pulled to the primary cache, and then copied to the secondary cache. The
      `sdk.storage.cache.disk_space_file_size_strategy.secondary` dictionary supports the same options as the primary 
      cache strategy: `default_base_dir` (required), `size.max_used_bytes`, `size.min_free_bytes`, etc. If an option is 
      unspecified, it defaults to the primary cache's value.

<br/>


##### sdk.storage.direct_access 
    
**`sdk.storage.direct_access`** (*dict*)
    
* Dictionary of storage direct access options.
    
---
    
**`sdk.storage.direct_access.url`** (*string*)
    
* Specify a list of direct access objects using glob patterns which matches sets of files using wildcards. Direct access 
  objects are not downloaded or cached, and any download request will return a direct reference.

##### sdk.storage.log

**`sdk.storage.log.report_download_chunk_size_mb`** (*int*)
* Specify how often in MB the `StorageManager` reports its download progress to the console. By default, it reports 
every 5MB

---

**`sdk.storage.log.report_upload_chunk_size_mb`** (*int*)
* Specify how often in MB the `StorageManager` reports its upload progress to the console. By default, it reports every 
5MB

##### sdk.storage.path_substitution

**`sdk.storage.path_substitution`** (*[dict]*)

* List of dictionaries, where each dictionary contains path substitution mapping. This is useful in
  cases where data was originally logged in one location and later moved, or when different workloads access the data through different mounts. 
* Each dictionary contains a `registered_prefix` and a `local_prefix`. `registered_prefix` is the URL prefix logged in ClearML. `local_prefix` is the URL prefix to be used at runtime instead of the `registered_prefix` to access the data.

  For example: 

  ```
  sdk { 
     storage {
        path_substitution = [
           {
              registered_prefix = "s3://bucket/research"
              local_prefix = "file:///mnt/shared/bucket/research"
           },
           {
              registered_prefix = "file:///mnt/shared/folder/"
              local_prefix = "file:///home/user/shared/folder"
           }
        ]
     }
  }
  ```

### environment section

**`environment`** (*dict*)

Dictionary of environment variables and values which are applied to the OS environment as `key=value` for each key-value
pair.

Enable by setting `agent.apply_environment` OR `sdk.apply_environment` to `true`.

Example:
```
environment {
   key_a: value_a
   key_b: value_b
}
```

### files section

**`files`** (*dict*)

The `files` section allows to define files which will be auto-generated at designated paths with predefined content and 
target format.

Enable by setting `agent.apply_files` OR `sdk.apply_files` to `true`.

Define each file's contents in a dictionary. Files content options include:
*  `contents` - Target file's content, typically a string (or any base type int/float/list/dict etc.)
*  `format` - Custom format for the contents. Currently supports `base64` to automatically decode a
base64-encoded contents string, otherwise ignored
*  `path` - Target file's path, may include `~` and inplace env vars
*  `target_format` - Format used to encode contents before writing into the target file. Supported values are `json`, `yaml`, 
`yml`, and `bytes` (in which case the file will be written in binary mode). Default is text mode.
* `mode` - File-system mode (permissions) to apply to the file after its creation. The mode string will be parsed into an integer (for example: `"0o777"` for `-rwxrwxrwx`)
* `overwrite` - Overwrite the target file in case it exists. Default is `true`.

Example:
```
files {
  myfile1 {
    contents: "The quick brown fox jumped over the lazy dog"
    path: "/tmp/fox.txt"
    mode: "0o777"
  }
  myjsonfile {
    contents: {
      some {
        nested {
           value: [1, 2, 3, 4]
        }
      }
    }
    path: "/tmp/test.json"
    target_format: json
  }
}

    # Apply top-level files section from configuration into local file system
sdk {
    
    apply_files: true
}
```
 

## Configuration Vault

:::important[Enterprise Feature]
Configuration vaults are available under the ClearML Enterprise plan.
:::

The ClearML Enterprise Server includes the configuration vault. Users can add configuration sections to the vault and, once 
the vault is enabled, the configurations will be merged into the ClearML and ClearML Agent configurations upon code execution and/or agent launch. 

These configurations override the configurations written in the configuration file. 

See [configuration vault](../webapp/settings/webapp_settings_profile.md#configuration-vault). 
