SentinelOps
===========

### Secure AI-Driven DevOps Orchestration Framework

<img width="2048" height="1686" alt="image" src="https://github.com/user-attachments/assets/31aa15c6-bb05-4554-845e-f70a7f74265d" />


Overview
--------

SentinelOps is a secure, containerized AI-powered DevOps orchestration framework designed to manage virtualized Linux infrastructure using hardened SSH access and Docker isolation.

It demonstrates enterprise-grade security principles including:

-   Least privilege access

-   Key-based SSH authentication

-   Container hardening

-   Read-only secret mounting

-   Root login restriction

-   Privilege escalation prevention

This project simulates a real-world AI-enabled DevOps automation agent operating in a controlled VMware lab environment.

⚠️ Important Notice
-------------------

> [!IMPORTANT]Experimental Status: This framework is currently in an active testing phase.
>
> Validated Stack: This project has been specifically tested and verified only using:
>
> -   OpenCode AI
>
>
> -   VMware Workstation / ESXi
>
>
> -   RHEL 9 (Red Hat Enterprise Linux)
>
>
>
> Ongoing Development: Further testing is underway to expand compatibility to Ubuntu, Debian, and cloud-native environments.
>
> Use in production environments at your own risk.

🏗 Architecture
---------------

```
+--------------------------------------------------+
|                Docker Host (WSL)                 |
|                                                  |
|   +------------------------------------------+   |
|   |        OpenCode Container                |   |
|   |------------------------------------------|   |
|   | - Node Runtime                           |   |
|   | - OpenCode CLI                           |   |
|   | - Non-root user (opencode)               |   |
|   | - Read-only SSH volume mounted           |   |
|   +-------------------|----------------------+   |
|                       |                          |
|             Read-only SSH Volume                 |
|         (/opt/opencode-ssh)                      |
+-----------------------|--------------------------+
                        |
                        |  SSH (Key-based auth)
                        v
        +----------------+----------------+
        |                                 |
+---------------+                 +---------------+
|   VM1         |                 |   VM2         |
|---------------|                 |---------------|
| RHEL 9        |                 | RHEL 9        |
| User: devops  |                 | User: devops  |
| Root login OFF|                 | Root login OFF|
| Password OFF  |                 | Password OFF  |
+---------------+                 +---------------+

```

* * * * *

🔐 Security Design
------------------

### Least Privilege Model

-   Root SSH login disabled
-   Password authentication disabled
-   Dedicated `devops` user
-   `sudo` used only when required

### Example `/etc/ssh/sshd_config`

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes

```

🔑 Secure SSH Key Handling

SSH keys are NOT embedded in the Docker image.

Stored securely on host:

```
/opt/opencode-ssh/

```

Mounted as read-only:

```
-v /opt/opencode-ssh:/home/opencode/.ssh:ro

```

This prevents:

Secret leakage in image layers

Key modification from container

Credential persistence inside image

🛡 Container Hardening

Run container with:

```
docker run -it\
  --name sentinelops\
  -v /opt/opencode-ssh:/home/opencode/.ssh:ro\
  --network host\
  --read-only\
  --cap-drop ALL\
  --security-opt no-new-privileges:true\
  sentinelops

```

Security Controls Applied:

```
Control                                   Purpose
--read-only                               Prevent filesystem tampering
--cap-drop ALL                            Remove Linux capabilities
--security-opt no-new-privileges:true     Block privilege escalation
Non-root container                        user  Reduce attack surface
No Docker socket                          mount Prevent host compromise

```

🐳 Docker Image

Dockerfile

```
FROM node:20-slim

RUN npm install -g opencode-ai@latest
RUN useradd -m opencode

USER opencode
WORKDIR /home/opencode
ENV HOME=/home/opencode

ENTRYPOINT ["/usr/local/bin/opencode"]

```

Design Goals:

-   Single minimal image

-   No embedded secrets

-   Secure runtime execution

-   Portable & reproducible

🛠 Tools & Technologies Used
----------------------------

-   OpenCode AI

-   Docker

-   WSL (Windows Subsystem for Linux)

-   SSH (OpenSSH)

-   VMware Workstation / ESXi

-   RHEL 9 (Red Hat Enterprise Linux)

-   Linux Security Hardening Practices

-   Container Runtime Security Controls

Use Cases
---------

-   VM health monitoring

-   Service management

-   Log collection

-   Infrastructure automation testing

-   Secure DevOps lab simulation

-   AI-assisted infrastructure operations

🛡 Threat Mitigation Summary
----------------------------

```
Threat                  Mitigation
Container compromise    Read-only filesystem + dropped capabilities
SSH key theft           Keys not embedded + read-only mount
Root login abuse        Disabled
Password brute force    Disabled
Privilege escalation    Blocked
Host takeover           No Docker socket mount

```

Special Thanks
--------------

Special thanks to OpenCode AI for enabling AI-assisted DevOps workflows and making secure automation experimentation possible.

This project was inspired and powered by OpenCode's CLI capabilities.

Future Enhancements
-------------------

-   SSH Certificate Authority (CA-based authentication)

-   Bastion host architecture

-   Rootless Docker deployment

-   Kubernetes-based orchestration

-   Zero-trust network segmentation

-   Centralized logging & monitoring

📜 License
----------

This project is licensed under the MIT License.

Author
------

Santhosh Kumar Y\
DevOps Engineer\
Bengaluru, India
