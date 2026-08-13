# OTEL Agent Ansible Role

## Overview

This Ansible role is used to install and prepare the OpenTelemetry (OTEL) Agent on RHEL-based virtual machines. The purpose of this role is to make the VM ready with the OTEL Agent installed and its service enabled and running. This role is intended to be executed as part of the VM/image preparation process. The role does not configure the application or application-specific OTEL telemetry settings.

## Scope

This role performs the following activities:

1. Checks that the target VM is running a supported RHEL-based operating system.
2. Checks whether the OTEL Agent package is already installed.
3. Checks whether the required OTEL installation variables are available.
4. Downloads the OTEL Agent package from the approved artifact/package source.
5. Uses authentication credentials when required by the artifact source.
6. Installs the OTEL Agent package.
7. Enables the OTEL Agent system service.
8. Starts the OTEL Agent service.
9. Validates that the OTEL Agent service is running.
10. Validates that the OTEL Agent service is enabled.

## Out of Scope

This role is only responsible for OTEL Agent installation and basic service readiness.

The following activities are outside the scope of this role:

* Application configuration
* Application instrumentation
* Application-specific telemetry configuration
* OTEL backend configuration
* Central OTEL Collector configuration
* Dashboards
* Monitoring platform configuration
* Application-specific receivers or exporters
* Kubernetes configuration
* Business/application-specific endpoints

Application-specific OTEL configuration is handled by the responsible application/configuration team.

## Role Structure

```text
roles/
└── otel_agent/
    ├── defaults/
    │   └── main.yml
    │
    ├── tasks/
    │   ├── main.yml
    │   ├── precheck.yml
    │   ├── install.yml
    │   └── validate.yml
    │
    ├── handlers/
    │   └── main.yml
    │
    ├── files/
    │
    └── templates/
```

## File Description

### defaults/main.yml

Contains the default variables used by the OTEL Agent installation role.

Examples of values expected by the role include:

* OTEL package name
* OTEL package version
* Artifact/package source URL
* Artifact authentication information
* Temporary package download location
* OTEL installation path
* OTEL service name
* Package download timeout

Production values should be supplied according to the project's approved configuration.

Sensitive credentials must not be hardcoded in the role or committed to GitHub.

### tasks/main.yml

This is the main entry point for the role.

It calls the individual task files in the required order:

```text
precheck
   ↓
install
   ↓
validate
```

Keeping these activities in separate files makes the role easier to maintain.

### tasks/precheck.yml

Performs checks before installation.

The prechecks include:

* Operating system validation
* OTEL package status check
* Required variable validation

The purpose is to identify installation problems before attempting to install the package.

### tasks/install.yml

Performs the actual OTEL Agent installation.

The installation flow is:

```text
Approved artifact/package source
            ↓
      Download package
            ↓
       Install package
            ↓
    Enable OTEL service
            ↓
     Start OTEL service
```

The artifact source may require authentication.

The following information may therefore be required:

* Artifact/package URL
* Username, if required
* Password/token, if required
* Other authentication information required by the approved artifact source

Actual credentials must be provided securely and must not be stored as plain text in the role.

### tasks/validate.yml

Validates the OTEL Agent installation after the installation tasks complete.

The validation checks include:

* OTEL service status
* Whether the service is running
* Whether the service is enabled

If the service is not running or enabled as expected, the Ansible execution should report the installation as unsuccessful.

### handlers/main.yml

Contains service handlers that can be triggered when an OTEL-related change requires a service restart.

Currently the role contains a handler for restarting the OTEL Agent service.

### files/

Reserved for static files that may need to be copied to the target VM.

The directory can remain empty when the OTEL package is downloaded directly from an approved artifact/package source.

### templates/

Reserved for dynamically generated configuration files.

No OTEL configuration template is currently required because application-specific configuration is outside the scope of this role.

## Variables

The following variables are expected by the role.

| Variable                 | Purpose                                                            |
| ------------------------ | ------------------------------------------------------------------ |
| `otel_package_name`      | Name of the OTEL Agent package                                     |
| `otel_package_version`   | Version of the OTEL Agent package                                  |
| `otel_artifact_url`      | URL of the approved artifact/package source                        |
| `otel_artifact_username` | Username required for artifact authentication, if applicable       |
| `otel_artifact_password` | Password/token required for artifact authentication, if applicable |
| `otel_download_path`     | Temporary location where the package is downloaded on the VM       |
| `otel_install_path`      | OTEL Agent installation path                                       |
| `otel_service_name`      | Name of the OTEL system service                                    |
| `otel_download_timeout`  | Timeout used while downloading the package                         |

The actual production values depend on the project's approved OTEL package, artifact source, authentication mechanism, and service details.

## Secrets

Authentication information must not be hardcoded in:

* `defaults/main.yml`
* `tasks/*.yml`
* `README.md`
* GitHub repository files

If the artifact/package source requires authentication, the required credentials should be retrieved/provided through the project's approved secret-management mechanism.

Google Secret Manager is the designated secret store for project secrets.

The role should consume the required credential values without storing the actual secret values in source control.

## Package Source

The OTEL Agent package must be obtained from an approved package/artifact source.

The final source is project-dependent and may be an enterprise artifact repository or another approved package distribution mechanism.

The following value is therefore kept configurable:

```text
otel_artifact_url
```

The role does not assume a specific artifact vendor.

## Installation Flow

The overall role execution is:

```text
Start OTEL Agent role
        |
        v
Check RHEL
        |
        v
Check existing OTEL installation
        |
        v
Check required variables
        |
        v
Download OTEL package
        |
        v
Install OTEL package
        |
        v
Enable OTEL service
        |
        v
Start OTEL service
        |
        v
Validate service
        |
        v
Installation completed
```

## Idempotency

The role is designed to avoid unnecessarily reinstalling the OTEL Agent when the package is already installed.

Before installation, the role checks the installed package information.

If the OTEL package is already present, the installation task is skipped.

The service enable/start operations ensure that the OTEL service is available in the expected state.

## Prerequisites

Before executing the role, the following information should be available:

* Supported RHEL VM
* Approved OTEL Agent package
* Approved artifact/package source
* Required artifact authentication method
* Required credentials, if authentication is needed
* OTEL package name
* OTEL service name
* Required installation path

The target VM must also be reachable by Ansible with the required privileges to install packages and manage system services.

## Expected Result

After successful execution of the role:

* OTEL Agent is installed on the VM.
* The OTEL Agent service exists.
* The OTEL Agent service is enabled.
* The OTEL Agent service is running.
* The VM is ready for the application/configuration team to apply their required application-specific configuration.

## Important Notes

This role prepares the VM with the OTEL Agent installation.

It does not define how the application will use OTEL or what application-specific telemetry configuration will be applied.

The OTEL package name, package version, artifact URL, service name, authentication method, installation path, and other environment-specific values must be confirmed with the relevant project team before production use.

No production credentials or secret values should be committed to the repository.
