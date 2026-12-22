---
title: Configuring ClearML Server
---

:::important
This documentation page applies to deploying your own open source ClearML Server. It does not apply to ClearML Hosted Service users.
:::

This page describes the ClearML Server [deployment](#clearml-server-deployment-configuration) and [feature](#clearml-server-feature-configurations) configurations. Namely, it contains instructions on how to configure ClearML Server for:

* [Subdomains and load balancers](#subdomains-and-load-balancers) - An AWS load balancing example
* [Opening Elasticsearch, MongoDB, and Redis for External Access](#opening-elasticsearch-mongodb-and-redis-for-external-access)
* [Web login authentication](#web-login-authentication) - Create and manage users and passwords
* [Using hashed passwords](#using-hashed-passwords) - Option to use hashed passwords instead of plain-text passwords
* [Non-responsive Task watchdog](#non-responsive-task-watchdog) - For inactive tasks
* [Custom UI context menu actions](#custom-ui-context-menu-actions)
* [Default Task Clone Name](#default-task-clone-name)
* [Third-Party Script Execution](#third-party-script-execution-web-ui) -  Control whether user-provided and third-party scripts are allowed to run in the ClearML Web UI

For all configuration options, see the [ClearML Configuration Reference](../configs/clearml_conf.md) page.

:::important 
Using the latest version of ClearML Server is recommended.
:::

## ClearML Server Deployment Configuration

ClearML Server supports two deployment configurations: single IP (domain) and subdomains.
    
### Single IP (Domain) Configuration

Single IP (domain) with the following open ports:

* Web application on port `8080`
* API service on port `8008`
* File storage service on port `8081`

### Subdomain Configuration
    
Subdomain configuration with default HTTP/S ports (`80` or `443`):

* Web application on subdomain: `app.*.*`
* API service on subdomain: `api.*.*`
* File storage service on subdomain: `files.*.*`

When [configuring subdomains](#subdomains-and-load-balancers) for ClearML Server, they will map to the ClearML Server's 
internally configured ports for the Dockers. As a result, ClearML Server Dockers remain accessible if, for example, 
some type of port forwarding is implemented.   

:::important 
``app``, ``api``, and ``files`` as the subdomain labels must be used.
:::

For example, a domain is called `mydomain.com`, and a subdomain named `clearml.mydomain.com` is created, use the following:

* `app.clearml.mydomain.com` (web server)
* `api.clearml.mydomain.com` (API server)
* `files.clearml.mydomain.com` (file server)

Accessing the [ClearML Web UI](../webapp/webapp_overview.md) with `app.clearml.mydomain.com` will automatically send API requests to `api.clearml.mydomain.com`.

:::important[Image Plot Display]
The ClearML web UI uses [plotly](https://github.com/plotly/plotly.js) to display plots. Image plots are stored on 
network storage (e.g. the ClearML file server).

Starting from v1.16.0, the ClearML file server uses token authentication (see [File Server Security](clearml_server_security.md#file-server-security)). 
If the file server is configured to a different domain than the web server (e.g. the web server is on `https://app.<domain_1>` 
and the file server is on `https://files.<domain_2>`), image plots stored on the file server can fail to load, as the 
WebApp will be unable to make use of the required authentication cookies. 

To mitigate, configure the WebApp to use a proxy when accessing the file server, so that requests will stay within the same domain:
1. Specify the file server's base URL with `WEBSERVER__fileBaseUrl` under the `environment` section of `webserver` 
service in the `docker-compose` file. This defines the target URL for the web server to use when proxying the file server
1. Set `WEBSERVER__useFilesProxy` to `True` in the `environment` section of `webserver` service in the `docker-compose` 
file. This makes the web server use `<web_server_url>/files` as a same domain proxy to your file server, allowing the 
authentication cookie to be used for accessing files.

```
services:
    webserver:
        environment:
	        WEBSERVER__fileBaseUrl: "https://files.<my_domain>/"
	        WEBSERVER__useFilesProxy: true
```
:::

:::note[Cloudflare Tunnels]
If using Cloudflare Tunnels as a reverse proxy, create three tunnels, one for each respective service. Importantly, the SSL certs (in the free tier) will only be valid for one level of subdomain, so instead use `app.mydomain.com`, `api.mydomain.com`, and `files.mydomain.com` in order to avoid [version-cipher-mismatch errors](https://developers.cloudflare.com/ssl/troubleshooting/version-cipher-mismatch/#multi-level-subdomains).
:::

## ClearML Server Feature Configurations

ClearML Server features can be configured using either configuration files or environment variables.

### Configuration Files

The ClearML Server uses the following configuration files:

* `apiserver.conf`
* `hosts.conf`
* `logging.conf`
* `secure.conf`
* `services.conf`

When starting up, the ClearML Server will look for these configuration files, in the `/opt/clearml/config` directory
(this path can be modified using the `CLEARML_CONFIG_DIR` environment variable). The default configuration files are in the [clearml-server](https://github.com/clearml/clearml-server/tree/master/apiserver/config/default) repository.

If you want to modify server configuration, and the relevant configuration file doesn't exist, you can create the file, 
and input the relevant modified configuration. 

:::note
 Within the default structure, the `services.conf` file is represented by a subdirectory with service-specific `.conf` files.
If `services.conf` is used to configure the server, any setting related to a file under the `services` subdirectory can
simply be represented by a key within the `services.conf` file.
For example, to override `multi_task_histogram_limit` that appears in the `default/services/tasks.conf`, the `services.conf` file should contain:

```
tasks {
   "multi_task_histogram_limit": <new-value>
}
```
:::


### Environment Variables

The ClearML Server supports several fixed environment variables that affect its behavior,
as well as dynamic environment variables that can be used to override any configuration file setting.

#### Fixed Environment Variables

General

* `CLEARML_CONFIG_DIR` allows overriding the default directory where the server looks for configuration files. Multiple directories can be specified (in the same format used for specifying the system's `PATH` env var)

Database service overrides:  

* `CLEARML_MONGODB_SERVICE_HOST` allows overriding the hostname for the MongoDB service
* `CLEARML_MONGODB_SERVICE_PORT` allows overriding the port for the MongoDB service
* `CLEARML_ELASTIC_SERVICE_HOST` allows overriding the hostname for the ElasticSearch service
* `CLEARML_ELASTIC_SERVICE_PORT` allows overriding the port for the ElasticSearch service
* `CLEARML_REDIS_SERVICE_HOST` allows overriding the hostname for the Redis service
* `CLEARML_REDIS_SERVICE_PORT` allows overriding the port for the Redis service


#### Dynamic Environment Variables

Dynamic environment variables can be used to override any configuration setting that appears in the configuration files.

The environment variable's name should be `CLEARML__<configuration-path>`, where `<configuration-path>` represents the full path 
to the configuration field being set, including the configuration file name. Elements of the configuration path 
should be separated by `__` (double underscore). 

For example, given the default `secure.conf` file contents:
```
    ...
    
    credentials {
        apiserver {
            role: "system"
            user_key: "default-key"
            user_secret: "default-secret"
        }
        
        ...
        
    }
```

:::tip
If the `secure.conf` file does not exist, create your own in ClearML Server's `/opt/clearml/config` directory (or
an alternate folder you configured), and input the modified configuration.
:::

You can override the default secret for the system's `apiserver` component by setting the following environment variable: 
`CLEARML__SECURE__CREDENTIALS__APISERVER__USER_SECRET="my-new-secret"`

:::note
* Since configuration fields may contain JSON-parsable values, make sure to always quote strings (otherwise the server 
  might fail to parse them)
* In order to comply with environment variables standards, it is also recommended to use only upper-case characters in 
  environment variable keys. For this reason, ClearML Server will always convert the configuration path specified in the 
  dynamic environment variable's key to lower-case before overriding configuration values with the environment variable value.
:::

## Configuration Procedures



### Subdomains and Load Balancers

The following example, which is based on AWS load balancing, demonstrates the configuration: 

1. In the ClearML Server `/opt/clearml/config/apiserver.conf` file, add the following `auth.cookies` section:

   ```        
   auth {
       cookies {
       httponly: true
       secure: true
       domain: ".clearml.mydomain.com"
       max_age: 99999999999
     }
   }
   ```
   
   :::tip
   If the `apiserver.conf` file does not exist, create your own in ClearML Server's `/opt/clearml/config` directory (or
   an alternate folder you configured), and input the modified configuration
   :::

1. Use the following load balancer configuration:

    * Listeners:
    
        * Optional: HTTP listener, that redirects all traffic to HTTPS.
        * HTTPS listener for `app.` forwarded to `AppTargetGroup`
        * HTTPS listener for `api.` forwarded to `ApiTargetGroup`
        * HTTPS listener for `files.` forwarded to `FilesTargetGroup`

    * Target groups:
    
        * `AppTargetGroup`: HTTP based target group, port `8080`
        * `ApiTargetGroup`: HTTP based target group, port `8008`
        * `FilesTargetGroup`: HTTP based target group, port `8081`

    * Security and routing:
    
        * Load balancer: make sure the load balancers are able to receive traffic from the relevant IP addresses (Security 
          groups and Subnets definitions).
        * Instances: make sure the load balancers are able to access the instances, using the relevant ports (Security 
          groups definitions).

1. Restart ClearML Server.


### Elasticsearch Index Configuration
By default, ClearML Server creates all Elasticsearch indices with:
* 1 shard
* 0 replicas

If you are running a multinode Elasticsearch setup, you may want to adjust these values.

Increasing the number of shards can improve performance in a multinode setup, but reduces the total number of indices 
the cluster can host.

* An Elasticsearch cluster can host up to `number of nodes × 1,000` shards 
* Each index consumes `number_of_replicas × number_of_shards` shards

Plan your shard and replica counts carefully before your first deployment, since shard counts cannot be changed on 
existing indices.

Configure shard and replica counts using environment variables in the ClearML Server `apiserver` service configuration:
```
CLEARML__services___elastic__mappings__events__number_of_replicas=1   # replicas for task events indices
CLEARML__services___elastic__mappings__workers__number_of_replicas=1  # replicas for workers and queue statistics indices
CLEARML__SERVICES___elastic__mappings__events__number_of_shards=3     # shards for task events indices
CLEARML__SERVICES___elastic__mappings__workers__number_of_shards=3    # shards for workers and queue statistics indices
```

These settings apply only to newly created indices and do not affect existing indices. 

If your deployment runs both `apiserver` and `apiserver-es` services, set these variables identically on both.

#### Updating Existing Indices
* Replica counts can be updated at any time using the Elasticsearch API.
* Shard counts cannot be changed after index creation. To use a different shard count, you must recreate the index


### Opening Elasticsearch, MongoDB, and Redis for External Access

For improved security, the ports for ClearML Server Elasticsearch, MongoDB, and Redis servers are not exposed by default; 
they are only open internally in the docker network. If external access is needed, open these ports (but make sure to 
understand the security risks involved with doing so).

:::warning 
Opening the ports for Elasticsearch, MongoDB, and Redis for external access may pose a security concern and is not recommended 
unless you know what you're doing. Network security measures, such as firewall configuration, should be considered when 
opening ports for external access.
:::

To open external access to the Elasticsearch, MongoDB, and Redis ports:
    
1. Shutdown ClearML Server. Execute the following command (which assumes the configuration file is in the environment path). 

   ```
   docker-compose down
   ```

1. Edit the `docker-compose.yml` file as follows:

    * In the `elasticsearch` section, add the two lines:

       ```
       ports:
       - "9200:9200"
       ```
      
    * In the `mongo` section, add the two lines:
    
       ```
       ports:
       - "27017:27017"
       ```            

    * In the `redis` section, add the two lines:
    
       ```
       ports:
       - "6379:6379"
       ```
      
1. Startup ClearML Server.

    ```
    docker-compose -f docker-compose.yml pull
    docker-compose -f docker-compose.yml up -d
    ```


### Web Login Authentication

Web login authentication can be configured in the ClearML Server in order to permit only users provided 
with credentials to access the ClearML system. Those credentials are a username and password. 

Without web login authentication, ClearML Server does not restrict access (by default).

**To add web login authentication to the ClearML Server:**

1. In ClearML Server `/opt/clearml/config/apiserver.conf`, add the `auth.fixed_users` section and specify the users.

   :::tip
   If the `apiserver.conf` file does not exist, create your own in ClearML Server's `/opt/clearml/config` directory (or 
   an alternate folder you configured), and input the modified configuration
   :::

    For example:

    ```
    auth {
        # Fixed users login credentials
        # No other user will be able to login
        fixed_users {
            enabled: true
            pass_hashed: false
            users: [
                {
                    username: "jane"
                    password: "12345678"
                    name: "Jane Doe"
                },
                {
                    username: "john"
                    password: "12345678"
                    name: "John Doe"
                },
            ]
        }
    }
    ```
   
    :::important[Enterprise Feature]
    Under the Enterprise plan, you can grant admin privileges by adding `admin: true` to the relevant user entry. 
    For example:

    ```
    {
        username: "jane"
        password: "12345678"
        name: "Jane Doe"
        admin: true
    }
    ```
    :::

1. Restart ClearML Server.

### Using Hashed Passwords
You can also use hashed passwords instead of plain-text passwords. To do that:
 - Set `pass_hashed: true`
 - Use a base64-encoded hashed password in the `password` field instead of a plain-text password. Assuming Jane's plain-text password is `123456`, use the following bash command to generate the base64-encoded hashed password: 
   ```bash
   > python3 -c 'import bcrypt,base64; print(base64.b64encode(bcrypt.hashpw("123456".encode(), bcrypt.gensalt())))'
   b'JDJiJDEyJDk3OHBFcHFlNEsxTkFoZDlPcGZsbC5sU1pmM3huZ1RpeHc0ay5WUjlzTzN5WE1WRXJrUmhp'
   ```
 - Use the command's output as the user's password. Resulting `apiserver.conf` file should look as follows:
   ```
   auth {
        # Fixed users login credentials
        # No other user will be able to login
        fixed_users {
            enabled: true
            pass_hashed: true
            users: [
                {
                    username: "jane"
                    password: "JDJiJDEyJDk3OHBFcHFlNEsxTkFoZDlPcGZsbC5sU1pmM3huZ1RpeHc0ay5WUjlzTzN5WE1WRXJrUmhp"
                    name: "Jane Doe"
                }
            ]
        }
    }
   ```
   
   :::tip
   If the `apiserver.conf` file does not exist, create your own in ClearML Server's `/opt/clearml/config` directory (or 
   an alternate folder you configured), and input the modified configuration
   :::

### Non-responsive Task Watchdog

The non-responsive task watchdog monitors for running tasks that have stopped communicating with the ClearML Server for a specified 
time interval. If a task remains unresponsive beyond the set threshold, the watchdog marks it as `aborted`. 

A task is considered non-responsive if the time since its last communication with the ClearML Server exceeds the 
configured threshold. The watchdog starts counting after each successful communication with the server. If no further 
updates are received within the specified time, the task is considered non-responsive. This typically happens if:
* The task's main process is stuck but has not exited.
* There is a network issue preventing the task from communicating with the server.

You can configure the following watchdog settings:

* Watchdog status - enabled / disabled
* The time threshold (in seconds) of experiment inactivity (default value is 7200 seconds (2 hours)).
* The time interval (in seconds) between watchdog cycles.
 
**To configure the non-responsive watchdog for the ClearML Server:**

1. Open the ClearML Server `/opt/clearml/config/services.conf` file.
   
   :::tip
   If the `services.conf` file does not exist, create your own in ClearML Server's `/opt/clearml/config` directory (or 
   an alternate folder you configured).
   :::

1. Add or edit the `tasks.non_responsive_tasks_watchdog` section and specify the watchdog settings. For example:

    ```
    tasks {
        non_responsive_tasks_watchdog {
            enabled: true

            # In-progress tasks that haven't been updated for at least 'value' seconds will be stopped by the watchdog
            threshold_sec: 7200
        
            # Watchdog will sleep for this number of seconds after each cycle
            watch_interval_sec: 900
        }
    }
   ```
        
1. Restart ClearML Server.

### CORS Configuration

To enable CORS on your ClearML File Server, edit the ClearML Server's `/opt/clearml/config/apiserver.conf` file's `cors` 
section. For example:

```
cors {
   origins: "*"

   # Not supported when origins is "*"
   supports_credentials: true
}
```    

:::tip
If the `apiserver.conf` file does not exist, create your own in ClearML Server's `/opt/clearml/config` directory (or
an alternate folder you configured), and input the modified configuration.
:::

See the [Flask-Cors documentation](https://flask-cors.readthedocs.io/en/latest/api.html) for detailed initialization 
options.


### Removing Fileserver Artifacts for Deleted Tasks
When a task is deleted from ClearML, any associated artifacts stored on the fileserver can also be automatically deleted. 
This clean-up is performed by the `async_delete` service. ClearML Server determines whether artifacts are stored
on the fileserver based on their URLs.

To enable automatic artifact deletion, set the `CLEARML_FILES_HOST` environment variable to 
the URL of your fileserver. 

For example:
```
CLEARML_FILES_HOST="http://localhost:8081"
```


### API Request Size Limit

Starting with v2.6.0, the API server rejects requests with a body larger than 256 MiB. 

To change the limit, set `request.max_size_mb` in the `apiserver.conf` file, or use the 
`CLEARML__APISERVER__REQUEST__MAX_SIZE_MB=512` environment variable. Set to `0` for no limit.


### Tag Limit

By default, the API server returns all available tags when listing the tags used in a workspace or project (for example, to 
populate tag menus in the UI). In workspaces with a very large number of tags, you can limit how many are returned (available 
from v2.6.0). 

To set a limit, set `organization.tags.max_returned` in the `services.conf` file, or use `CLEARML__SERVICES__ORGANIZATION__TAGS__MAX_RETURNED=1000`
environment variable. Set to `0` (default) for no limit.

Tags are sorted, and the first ones up to the limit are returned. 


### Custom UI Context Menu Actions

:::important[Enterprise Feature]
Custom UI context menu actions are available under the ClearML Enterprise plan.
:::

Create custom UI context menu actions to be performed on ClearML objects (projects, tasks, models, dataviews, or queues) 
by defining an HTTP request to issue when clicking on the action from an object’s context menu.

To create a custom action, add the action definitions to the ClearML Server `/opt/clearml/config/services.conf` 
file, using the following format:

```conf
organization.ui_actions: {
  # key is the object type: project / task / model / dataview / queue
  project: [ 
    {
        # name of action which will appear in the context menu
        name: "Action Item Name"
        tooltip: "Custom action 1"
        # action specifies the HTTP request performed by the browser when clicking the action
        action {  
           # request method, options are GET / POST / DELETE
           method: GET  
           # request URL, may contain ${id} which will be replaced by the object's ID
           url: "http://example.com/${id}"
           # Request payload (any string)  
           payload: "{'foo': 'bar'}"
           # Request headers, custom key/value header values  
           headers {  
              # example: specify to the request target that the payload is in JSON format  
              "Content-Type": "application/json"  
           }
        }
     }
  ]
}
```

:::tip
If the `services.conf` file does not exist, create your own in ClearML Server's `/opt/clearml/config` directory (or 
an alternate folder you configured), and input the modified configuration.
:::

The action will appear in the context menu for the object type in which it was specified:
* Task, model, dataview - Right-click an object in the [task](../webapp/webapp_exp_table.md), [model](../webapp/webapp_model_table.md), 
  and [dataview](../hyperdatasets/webapp/webapp_dataviews.md) tables respectively. Alternatively, click the object to 
  open its info tab, then click the menu button <img src="/docs/latest/icons/ico-bars-menu.svg" className="icon size-md space-sm" /> 
  to access the context menu. 
* Project - In the project page > click the menu button <img src="/docs/latest/icons/ico-bars-menu.svg" className="icon size-md space-sm" /> 
  on a specific project card to access its context menu
* Queue - In the [Orchestration](../webapp/webapp_workers_queues.md) page > **QUEUES** tab, right-click the queue 
  to access its context menu

The custom action is always performed from a context-menu opened from a specific selected item.

When clicking the custom action, the UI sends the target endpoint (`url`) the appropriate request, injecting the template 
with the object's ID.

The UI will display a toast message conveying action success or failure.

### Default Task Clone Name

You can customize the template used for the default name of newly cloned tasks, e.g. `"Clone Of <Original_task_name>"`.

To set a custom template, set the `WEBSERVER__interfaceCustomization` environment variable in the `webserver` service in 
your `docker-compose.yml` file.

For example:

```yaml
services:
  webserver:
    environment:
      WEBSERVER__interfaceCustomization: {"clonePrefix": "New ${name} clone on ${date}"}
```

The following dynamic variables can be used within the `clonePrefix` string:
* `${name}` - The original task’s name
* `${date}` – The time the new task was created (e.g. `21/3/2025 12:45:15`)

### Third-Party Script Execution (Web UI)

You can control whether user-provided and third-party scripts are allowed to run in the ClearML Web UI. 
Note that when script execution is blocked, the WebApp will not display debug samples and embedded resources in [reports](../webapp/webapp_reports.md).

The behavior is configured using the `blockUserScript` setting in the `webserver` service:
* `true`: The Web UI blocks execution of all user and embedded scripts. This behavior is enforced globally and overrides 
  the user-level **Block running user's scripts in the browser** toggle
  in the UI **User Settings**. 
* `false`: Users can enable/disable script execution using the **Block running user's scripts in the browser** toggle 
  in **User Settings**.

For Docker Compose, add the following environment variable to the `webserver` service:

```yaml
services:
  webserver:
    environment:
      WEBSERVER__blockUserScript: true|false
```

For Helm, set the `blockUserScript` value in your Helm values file:

```yaml
webserver:
  blockUserScript: true|false
```
