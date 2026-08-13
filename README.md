# OpenTelemetry Agent Ansible Role

This role installs, configures, starts, and validates the OpenTelemetry Agent on RHEL-based Linux servers using the shared GitOps Ansible repository model.

The role is designed to be reusable across multiple servers and environments.

The role currently focuses on VM-level Linux log collection and forwarding logs to the configured OpenTelemetry Collector.

Application-specific instrumentation is intentionally outside the scope of this role.

---

## this role is placed : 

Copy this folder into:

```text
ansible-infra-automation/
└── roles/
    └── otel_agent/
```

The role structure is :

```text
roles/
└── otel_agent/
    ├── defaults/
    │   └── main.yml
    ├── tasks/
    │   ├── main.yml
    │   ├── precheck.yml
    │   ├── prerequisites.yml
    │   ├── install.yml
    │   ├── configure.yml
    │   ├── service.yml
    │   └── validate.yml
    ├── templates/
    └── README.md
```

The `templates/` directory is intentionally empty.

No `files/`, `handlers/`, or `vars/` directories are required for the current implementation.

---

The role is intended to be applied to multiple Linux servers through the shared inventory.

The role itself does not contain environment-specific server names or IP addresses.

---

## Required environment variables: 

The main variables required by the role are:

```text
otel_package_url
collector_host
collector_port
otel_service_name
otel_install_dir
otel_config_dir
otel_log_dir
otel_config_file
otel_binary_path
```

### `otel_package_url`

Location of the OpenTelemetry Agent RPM in the organization's internal Artifactory.

The role does not download the package from a public internet source.

### `collector_host`

Hostname or IP address of the OpenTelemetry Collector endpoint.

### `collector_port`

Port used for OTLP communication.

The current default is:

```text
4317
```

### `otel_service_name`

Logical OpenTelemetry service/resource name used by the Agent.

### `otel_install_dir`

Directory used for OpenTelemetry installation-related files.

### `otel_config_dir`

Directory containing the OpenTelemetry Agent configuration.

### `otel_log_dir`

Directory reserved for OpenTelemetry Agent-related logs.

### `otel_config_file`

Full path of the OpenTelemetry Agent configuration file.

### `otel_binary_path`

Path of the OpenTelemetry executable installed by the RPM.

This value must match the actual binary provided by the internal RPM.

---

## Role execution order

The role executes the following task files in order:

```text
main.yml
 ├── precheck.yml
 ├── prerequisites.yml
 ├── install.yml
 ├── configure.yml
 ├── service.yml
 └── validate.yml
```

Each file has a specific responsibility.

---

## `tasks/main.yml`

This is the main entry point for the role.

It controls the execution order of the other task files.

It does not contain the installation or configuration logic itself.

It ensures that the role follows the defined lifecycle:

```text
Precheck
   ↓
Prerequisites
   ↓
Install
   ↓
Configure
   ↓
Service
   ↓
Validate
```

---

## `tasks/precheck.yml`

This file performs checks before making installation changes.

It:

* Verifies that the target server is RHEL-based.
* Collects basic operating-system information.
* Checks basic system resources such as memory and disk space.
* Checks whether the required Linux log files are available.
* Checks connectivity to the configured OpenTelemetry Collector endpoint.

---

## `tasks/prerequisites.yml`

This file installs only the operating-system packages required by the OpenTelemetry Agent role.

The current prerequisites are limited to packages required for:

* RPM download/connectivity.
* Certificate handling.
* Collector connectivity testing.
* Linux file permission management.

No application runtime such as Java, Python, Node.js, or .NET is installed.

---

## `tasks/install.yml`

This file performs the OpenTelemetry Agent installation.

It is responsible for:

* Creating the OpenTelemetry service user.
* Creating the OpenTelemetry service group.
* Creating required directories.
* Downloading the Agent RPM from internal Artifactory.
* Installing the RPM.
* Verifying that the RPM installation completed successfully.

The RPM source is controlled through `otel_package_url`.

The role does not contain a public OpenTelemetry download URL.

---

## `tasks/configure.yml`

This file creates the OpenTelemetry Agent configuration.

The configuration is created directly using the Ansible `copy` module.

The configuration currently:

* Enables the health check extension.
* Uses the `filelog` receiver.
* Collects `/var/log/messages`.
* Collects `/var/log/secure`.
* Uses the batch processor.
* Exports logs using OTLP.
* Sends logs to `collector_host:collector_port`.

The Agent configuration is therefore focused only on VM-level Linux log collection.

No application-specific log paths or instrumentation are included.

This file also handles the required permissions so that the dedicated OpenTelemetry service user can read the configured Linux log files.

---

## `tasks/service.yml`

This file manages the OpenTelemetry Agent systemd service.

It is responsible for:

* Creating the systemd service definition.
* Configuring the Agent to run using the dedicated OpenTelemetry service account.
* Referencing the configured Agent binary.
* Referencing the configured Agent configuration file.
* Reloading systemd.
* Enabling the service.
* Starting the service.
* Configuring basic restart behavior if the Agent exits unexpectedly.

The systemd service allows the Agent to start automatically when the server starts.

---

## `tasks/validate.yml`

This file performs post-installation validation.

It validates:

* OpenTelemetry Agent service status.
* OpenTelemetry Agent process status.
* Local Agent health endpoint.
* Connectivity to the configured Collector endpoint.
* Test log generation.
* Recent Agent service logs.

The validation is intended to confirm that the Agent is installed, running, and able to perform the basic log-forwarding function.

---

## Linux logs collected

The current role collects:

```text
/var/log/messages
/var/log/secure
```

These are treated as VM-level operating-system logs.

Application logs are not included because the application architecture is currently unknown.

Additional log files can be added later when requirements are confirmed.

---

## OpenTelemetry Collector configuration

The Collector is treated as an external dependency.

This role does not:

* Install the Collector.
* Configure the Collector.
* Modify Collector pipelines.
* Configure Collector exporters.

The Agent only requires the Collector endpoint:

```text
collector_host
collector_port
```

The current default port is:

```text
4317
```

---

## Application instrumentation

Application instrumentation is intentionally not included.

The role does not assume that the servers run:

* Java
* Python
* Node.js
* .NET
* Tomcat
* JBoss
* WebLogic
* Any other specific application

If application telemetry is required later, it should be designed and added based on the actual application architecture.

---

## Security considerations

The OpenTelemetry Agent runs using a dedicated service account rather than unnecessarily running the entire process as root.

The Agent requires read access to the Linux log files it collects.

Sensitive credentials, certificates, or authentication information should not be hardcoded in the role or committed to Git.

If the internal Artifactory requires authentication, the approved enterprise authentication mechanism should be used.

If the Collector requires TLS or authentication, those requirements should be added once the approved security configuration is available.

The current basic configuration should therefore be treated as the initial implementation rather than the final production security configuration.

---

## Validation checklist

The role validates:

* RHEL-based operating system
* Basic system information
* Disk availability
* Required Linux log files
* Collector connectivity
* Required OS packages
* OpenTelemetry user and group
* OpenTelemetry RPM installation
* Agent configuration
* Linux log file permissions
* systemd service
* Agent process
* Agent health endpoint
* Test log generation
* Recent Agent logs

---

## Important notes

* This role is designed to be reusable across multiple RHEL-based servers.
* No environment-specific server name or IP address is hardcoded inside the role.
* Collector information is controlled through variables.
* The OpenTelemetry RPM is sourced from internal Artifactory.
* No public download source is used.
* No passwords, certificates, or other sensitive values should be stored directly in Git.
* The role does not install or configure an OpenTelemetry Collector.
* The role does not perform application-specific instrumentation.
* Java, Python, Node.js, .NET, or any other application runtime is not installed.
* The `templates` directory is intentionally empty.
* The role is intentionally kept simple and can be extended when additional requirements are confirmed.
