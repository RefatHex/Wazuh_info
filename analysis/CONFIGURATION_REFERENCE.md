# Wazuh Configuration Files - Comprehensive Documentation

This document provides complete reference documentation for all configuration files in the Wazuh repository.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Configuration File Index](#2-configuration-file-index)
3. [ossec.conf - Main Configuration](#3-ossecconf---main-configuration)
4. [internal_options.conf - Advanced Tuning](#4-internal_optionsconf---advanced-tuning)
5. [local_internal_options.conf - Local Overrides](#5-local_internal_optionsconf---local-overrides)
6. [preloaded-vars.conf - Installation Variables](#6-preloaded-varsconf---installation-variables)
7. [agent.conf - Centralized Agent Configuration](#7-agentconf---centralized-agent-configuration)
8. [api.yaml - REST API Configuration](#8-apiyaml---rest-api-configuration)
9. [Template Files](#9-template-files)
10. [Security Files](#10-security-files)
11. [Configuration Best Practices](#11-configuration-best-practices)

---

## 1. Overview

Wazuh uses a layered configuration system:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Configuration Hierarchy                       │
├─────────────────────────────────────────────────────────────────┤
│  Level 1: ossec.conf          → Main runtime configuration      │
│  Level 2: internal_options    → Performance/resource tuning     │
│  Level 3: local_internal_opts → Local overrides (survives upgd) │
│  Level 4: agent.conf          → Centralized agent policies      │
│  Level 5: api.yaml            → REST API service settings       │
│  Level 6: preloaded-vars      → Automated installation vars     │
└─────────────────────────────────────────────────────────────────┘
```

**Key Principles:**
- XML format for main configs (`ossec*.conf`)
- Key=value format for internal options
- YAML format for API configuration
- Changes require service restart unless noted

---

## 2. Configuration File Index

| File | Location | Format | Purpose | Audience |
|------|----------|--------|---------|----------|
| `ossec.conf` | `/etc/` or `/var/ossec/etc/` | XML | Main system configuration | Administrators |
| `ossec-server.conf` | `etc/` | XML | Server-specific defaults | Server admins |
| `ossec-agent.conf` | `etc/` | XML | Agent-specific defaults | Agent deployments |
| `ossec-local.conf` | `etc/` | XML | Local (standalone) defaults | Single-node setups |
| `internal_options.conf` | `etc/` | key=value | Advanced tuning knobs | Advanced users |
| `local_internal_options.conf` | `etc/` | key=value | Persistent local overrides | Developers |
| `preloaded-vars.conf` | `etc/` | key=value | Automated install variables | DevOps/Automation |
| `agent.conf` | `etc/` | XML | Centralized agent config | Managers pushing to agents |
| `api.yaml` | `api/api/configuration/` | YAML | REST API settings | API administrators |
| `wpk_root.pem` | `etc/` | PEM | WPK package verification cert | Security |

---

## 3. ossec.conf - Main Configuration

The primary configuration file controlling all Wazuh features.

### 3.1 Root Structure

```xml
<ossec_config>
  <!-- All configuration sections go here -->
</ossec_config>
```

### 3.2 Global Section

Controls system-wide settings and active response whitelists.

```xml
<global>
  <!-- Agent disconnection settings (Manager only) -->
  <agents_disconnection_time>15m</agents_disconnection_time>
  <agents_disconnection_alert_time>0</agents_disconnection_alert_time>
  
  <!-- Active response whitelist -->
  <white_list>127.0.0.1</white_list>
  <white_list>^localhost.localdomain$</white_list>
  <white_list>10.0.0.2</white_list>
</global>
```

| Option | Default | Description |
|--------|---------|-------------|
| `agents_disconnection_time` | 15m | Time before marking agent disconnected |
| `agents_disconnection_alert_time` | 0 | Delay before alerting on disconnection (0=immediate) |
| `white_list` | - | IPs/patterns excluded from active response |

### 3.3 Logging Section

```xml
<logging>
  <log_format>plain</log_format>  <!-- plain, json, or both: plain,json -->
</logging>
```

| Option | Values | Description |
|--------|--------|-------------|
| `log_format` | plain, json, plain,json | Internal log output format |

### 3.4 Remote Section (Manager Only)

Configures agent connection listener.

```xml
<remote>
  <connection>secure</connection>  <!-- secure or syslog -->
  <port>1514</port>
  <protocol>tcp</protocol>        <!-- tcp or udp -->
</remote>
```

| Option | Default | Description |
|--------|---------|-------------|
| `connection` | secure | Connection type (secure=encrypted agent, syslog=plain) |
| `port` | 1514 | Listening port |
| `protocol` | tcp | Transport protocol (tcp recommended) |

### 3.5 Client Section (Agent Only)

Agent connection to manager.

```xml
<client>
  <server>
    <address>MANAGER_IP</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
  <config-profile>debian, debian8</config-profile>
  <notify_time>60</notify_time>
  <time-reconnect>300</time-reconnect>
</client>
```

| Option | Default | Description |
|--------|---------|-------------|
| `address` | - | Manager IP or hostname (required) |
| `port` | 1514 | Manager listening port |
| `protocol` | tcp | Connection protocol |
| `config-profile` | - | Profile names for centralized config matching |
| `notify_time` | 60 | Keepalive interval (seconds) |
| `time-reconnect` | 300 | Reconnection wait after failure (seconds) |

### 3.6 Client Buffer Section (Agent Only)

Controls event buffering to prevent flooding.

```xml
<client_buffer>
  <disabled>no</disabled>
  <queue_size>5000</queue_size>
  <events_per_second>500</events_per_second>
</client_buffer>
```

| Option | Default | Description |
|--------|---------|-------------|
| `disabled` | no | Disable buffering (not recommended) |
| `queue_size` | 5000 | Maximum queued events |
| `events_per_second` | 500 | Rate limit to manager |

### 3.7 Syscheck (File Integrity Monitoring)

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>              <!-- Scan interval (seconds) -->
  <alert_new_files>yes</alert_new_files>    <!-- Alert on new files -->
  <auto_ignore>no</auto_ignore>             <!-- Auto-ignore frequent changes -->
  
  <!-- Directories to monitor -->
  <directories check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
  <directories check_all="yes">/bin,/sbin,/boot</directories>
  
  <!-- Realtime monitoring (Linux/Windows) -->
  <directories realtime="yes">/etc/passwd</directories>
  
  <!-- Who-data monitoring (requires auditd) -->
  <directories whodata="yes">/critical/path</directories>
  
  <!-- Files/directories to ignore -->
  <ignore>/etc/mtab</ignore>
  <ignore type="sregex">.log$|.swp$</ignore>
  
  <!-- Don't show diff for these (sensitive content) -->
  <nodiff>/etc/ssl/private.key</nodiff>
  
  <!-- Skip special filesystems -->
  <skip_nfs>yes</skip_nfs>
  <skip_dev>yes</skip_dev>
  <skip_proc>yes</skip_proc>
  <skip_sys>yes</skip_sys>
  
  <!-- Performance tuning -->
  <process_priority>10</process_priority>   <!-- Nice value (0-19) -->
  <max_eps>50</max_eps>                     <!-- Max events/second -->
  
  <!-- Database sync (Manager-Agent) -->
  <synchronization>
    <enabled>yes</enabled>
    <interval>5m</interval>
    <max_eps>10</max_eps>
  </synchronization>
</syscheck>
```

**Directory Attributes:**

| Attribute | Values | Description |
|-----------|--------|-------------|
| `check_all` | yes/no | Enable all integrity checks |
| `check_sum` | yes/no | MD5/SHA1/SHA256 checksums |
| `check_sha1sum` | yes/no | SHA1 only |
| `check_sha256sum` | yes/no | SHA256 only |
| `check_size` | yes/no | File size changes |
| `check_owner` | yes/no | Owner changes |
| `check_group` | yes/no | Group changes |
| `check_perm` | yes/no | Permission changes |
| `check_mtime` | yes/no | Modification time |
| `check_inode` | yes/no | Inode changes (Unix) |
| `realtime` | yes/no | Real-time monitoring via inotify |
| `whodata` | yes/no | Who-data audit (requires auditd) |
| `report_changes` | yes/no | Report file content changes |
| `restrict` | regex | Only monitor matching files |
| `recursion_level` | 0-320 | Directory depth (0=dir only) |
| `tags` | string | Custom tags for filtering |
| `follow_symbolic_link` | yes/no | Follow symlinks |

### 3.8 Rootcheck (Rootkit Detection)

```xml
<rootcheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>
  <skip_nfs>yes</skip_nfs>
  
  <!-- Detection databases -->
  <rootkit_files>/var/ossec/etc/shared/rootkit_files.txt</rootkit_files>
  <rootkit_trojans>/var/ossec/etc/shared/rootkit_trojans.txt</rootkit_trojans>
  
  <!-- System audit -->
  <system_audit>/var/ossec/etc/shared/system_audit_rcl.txt</system_audit>
</rootcheck>
```

| Option | Default | Description |
|--------|---------|-------------|
| `disabled` | no | Enable/disable module |
| `frequency` | 43200 | Scan interval (seconds) |
| `skip_nfs` | yes | Skip NFS mounted paths |
| `check_dev` | yes | Check /dev for anomalies |
| `check_files` | yes | Check for known rootkit files |
| `check_trojans` | yes | Check for trojaned binaries |
| `check_unixaudit` | yes | Unix audit checks |

### 3.9 Wodles (Wazuh Modules)

#### 3.9.1 Syscollector (System Inventory)

```xml
<wodle name="syscollector">
  <disabled>no</disabled>
  <interval>1h</interval>
  <scan_on_start>yes</scan_on_start>
  
  <!-- Data collection toggles -->
  <hardware>yes</hardware>
  <os>yes</os>
  <network>yes</network>
  <packages>yes</packages>
  <ports all="no">yes</ports>
  <processes>yes</processes>
  <hotfixes>yes</hotfixes>        <!-- Windows only -->
  
  <!-- Sync settings -->
  <synchronization>
    <enabled>yes</enabled>
    <interval>5m</interval>
    <max_eps>10</max_eps>
  </synchronization>
</wodle>
```

#### 3.9.2 Vulnerability Detection

```xml
<wodle name="vulnerability-detection">
  <enabled>yes</enabled>
  <interval>5m</interval>
  <min_full_scan_interval>6h</min_full_scan_interval>
  <run_on_start>yes</run_on_start>
  
  <!-- Feed providers -->
  <provider name="nvd">
    <enabled>yes</enabled>
    <update_interval>1h</update_interval>
  </provider>
</wodle>
```

#### 3.9.3 SCA (Security Configuration Assessment)

```xml
<wodle name="sca">
  <enabled>yes</enabled>
  <scan_on_start>yes</scan_on_start>
  <interval>12h</interval>
  <skip_nfs>yes</skip_nfs>
  
  <!-- Policy files -->
  <policies>
    <policy>cis_debian10.yml</policy>
    <policy>sca_unix_audit.yml</policy>
  </policies>
</wodle>
```

#### 3.9.4 AWS Integration

```xml
<wodle name="aws-s3">
  <disabled>no</disabled>
  <interval>10m</interval>
  <run_on_start>yes</run_on_start>
  <skip_on_error>no</skip_on_error>
  
  <bucket type="cloudtrail">
    <name>my-cloudtrail-bucket</name>
    <access_key>ACCESS_KEY</access_key>
    <secret_key>SECRET_KEY</secret_key>
    <only_logs_after>2023-01-01</only_logs_after>
    <regions>us-east-1,us-west-2</regions>
  </bucket>
</wodle>
```

#### 3.9.5 Azure Integration

```xml
<wodle name="azure-logs">
  <disabled>no</disabled>
  <interval>1h</interval>
  <run_on_start>yes</run_on_start>
  
  <log_analytics>
    <application_id>APP_ID</application_id>
    <application_key>APP_KEY</application_key>
    <tenantdomain>TENANT.onmicrosoft.com</tenantdomain>
    <request>
      <query>AzureActivity</query>
      <workspace>WORKSPACE_ID</workspace>
      <time_offset>1d</time_offset>
    </request>
  </log_analytics>
</wodle>
```

#### 3.9.6 GCP Integration

```xml
<wodle name="gcp-pubsub">
  <enabled>yes</enabled>
  <project_id>my-gcp-project</project_id>
  <subscription_name>wazuh-subscription</subscription_name>
  <credentials_file>/var/ossec/etc/gcp-credentials.json</credentials_file>
  <interval>1m</interval>
  <pull_on_start>yes</pull_on_start>
</wodle>
```

#### 3.9.7 Docker Listener

```xml
<wodle name="docker-listener">
  <disabled>no</disabled>
  <interval>1m</interval>
  <attempts>5</attempts>
  <run_on_start>yes</run_on_start>
</wodle>
```

#### 3.9.8 Command Execution

```xml
<wodle name="command">
  <disabled>no</disabled>
  <tag>security-scan</tag>
  <command>/usr/bin/custom-scanner.sh</command>
  <interval>1h</interval>
  <run_on_start>yes</run_on_start>
  <timeout>300</timeout>
  <verify_md5>abc123def456...</verify_md5>
  <verify_sha256>...</verify_sha256>
</wodle>
```

### 3.10 Localfile (Log Collection)

```xml
<!-- Syslog files -->
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/syslog</location>
</localfile>

<!-- Apache logs -->
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/apache2/access.log</location>
</localfile>

<!-- JSON format -->
<localfile>
  <log_format>json</log_format>
  <location>/var/log/app/events.json</location>
</localfile>

<!-- Multi-line logs -->
<localfile>
  <log_format>multi-line:3</log_format>
  <location>/var/log/multiline.log</location>
</localfile>

<!-- Command output -->
<localfile>
  <log_format>command</log_format>
  <command>df -P</command>
  <frequency>360</frequency>
</localfile>

<!-- Full command (preserves newlines) -->
<localfile>
  <log_format>full_command</log_format>
  <command>netstat -tulpn</command>
  <frequency>120</frequency>
  <alias>listening_ports</alias>
</localfile>

<!-- Windows Event Log -->
<localfile>
  <log_format>eventlog</log_format>
  <location>Security</location>
  <query>Event[System[EventID=4624]]</query>
</localfile>

<!-- Windows Event Channel -->
<localfile>
  <log_format>eventchannel</log_format>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <query>*</query>
</localfile>
```

**Log Formats:**

| Format | Description |
|--------|-------------|
| `syslog` | Standard syslog format |
| `apache` | Apache/NGINX access logs |
| `json` | JSON formatted logs |
| `audit` | Linux audit logs |
| `mysql_log` | MySQL logs |
| `postgresql_log` | PostgreSQL logs |
| `nmapg` | Nmap grepable output |
| `iis` | IIS web server logs |
| `command` | Single-line command output |
| `full_command` | Multi-line command output |
| `eventlog` | Windows Event Log (legacy) |
| `eventchannel` | Windows Event Channel (modern) |
| `multi-line:N` | N lines grouped together |

### 3.11 Active Response

#### Commands Definition
```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<command>
  <name>host-deny</name>
  <executable>host-deny</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<command>
  <name>restart-wazuh</name>
  <executable>restart-wazuh</executable>
</command>
```

#### Response Configuration
```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>            <!-- local, server, defined-agent, all -->
  <agent_id>002</agent_id>              <!-- If location=defined-agent -->
  <level>7</level>                      <!-- Minimum rule level -->
  <rules_group>authentication_failed</rules_group>
  <rules_id>5710,5711</rules_id>
  <timeout>600</timeout>                <!-- Block duration (seconds) -->
  <repeated_offenders>30,60,120</repeated_offenders>
</active-response>
```

### 3.12 Auth Section (Manager Only)

Agent auto-enrollment daemon configuration.

```xml
<auth>
  <disabled>no</disabled>
  <port>1515</port>
  <use_source_ip>no</use_source_ip>
  <purge>yes</purge>
  <use_password>no</use_password>
  <ssl_verify_host>no</ssl_verify_host>
  <ssl_manager_cert>/var/ossec/etc/sslmanager.cert</ssl_manager_cert>
  <ssl_manager_key>/var/ossec/etc/sslmanager.key</ssl_manager_key>
  <ssl_auto_negotiate>no</ssl_auto_negotiate>
  <ciphers>HIGH:!ADH:!EXP:!MD5:!RC4:!3DES:!CAMELLIA:@STRENGTH</ciphers>
  <agents_disconnection_time>0</agents_disconnection_time>
</auth>
```

| Option | Default | Description |
|--------|---------|-------------|
| `disabled` | no | Enable/disable authd |
| `port` | 1515 | Listening port |
| `use_source_ip` | no | Use agent IP as unique identifier |
| `purge` | yes | Auto-remove disconnected agents |
| `use_password` | no | Require password for enrollment |
| `ssl_verify_host` | no | Verify agent SSL certificate |
| `force_insert` | no | Allow re-registration |
| `force_time` | 0 | Seconds before allowing re-registration |

---

## 4. internal_options.conf - Advanced Tuning

**WARNING: Only modify if you understand the implications. Incorrect values can cause instability.**

### 4.1 Logcollector Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `logcollector.loop_timeout` | 2 | - | File check interval (seconds) |
| `logcollector.open_attempts` | 0 | 2-998, 0=∞ | File open retry attempts |
| `logcollector.remote_commands` | 0 | 0/1 | Accept remote commands from manager |
| `logcollector.vcheck_files` | 64 | 0-1024 | File integrity check interval |
| `logcollector.max_lines` | 10000 | 100-1000000 | Max lines per read cycle |
| `logcollector.max_files` | 1000 | 1-100000 | Max monitored files |
| `logcollector.sock_fail_time` | 300 | 1-3600 | Socket retry interval |
| `logcollector.input_threads` | 4 | - | Reader thread count |
| `logcollector.queue_size` | 1024 | 128-220000 | Output queue size |
| `logcollector.rlimit_nofile` | 1100 | 1024-1048576 | File descriptor limit |
| `logcollector.force_reload` | 0 | 0/1 | Force file handle reload |
| `logcollector.reload_interval` | 64 | 1-86400 | Reload interval (seconds) |
| `logcollector.state_interval` | 60 | 0-3600 | State file update interval |

### 4.2 Remoted Options (Manager)

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `remoted.recv_counter_flush` | 128 | - | I/O counter flush interval |
| `remoted.verify_msg_id` | 0 | 0/1 | Verify message sequence |
| `remoted.pass_empty_keyfile` | 1 | 0/1 | Start without agents |
| `remoted.sender_pool` | 8 | - | File sender threads |
| `remoted.request_pool` | 1024 | 1-4096 | Request dispatcher limit |
| `remoted.request_timeout` | 10 | 1-600 | New request timeout |
| `remoted.response_timeout` | 60 | 1-3600 | Response wait timeout |
| `remoted.shared_reload` | 10 | 1-18000 | Shared files reload interval |
| `remoted.rlimit_nofile` | 458752 | 1024-1048576 | File descriptor limit |
| `remoted.recv_timeout` | 1 | 1-60 | TCP client response timeout |
| `remoted.merge_shared` | 1 | 0/1 | Merge shared configuration |
| `remoted.worker_pool` | 4 | 1-16 | Worker threads |
| `remoted.state_interval` | 5 | 0-86400 | State file update interval |
| `remoted.tcp_keepidle` | 30 | 1-7200 | TCP keepalive idle time |
| `remoted.tcp_keepintvl` | 10 | 1-100 | TCP keepalive interval |
| `remoted.tcp_keepcnt` | 3 | 1-50 | TCP keepalive retry count |

### 4.3 Agent Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `agent.tolerance` | 15 | - | Seconds before flood detection |
| `agent.warn_level` | 90 | - | Buffer warning threshold (%) |
| `agent.normal_level` | 70 | - | Buffer normal threshold (%) |
| `agent.min_eps` | 50 | 1-1000 | Minimum events/second |
| `agent.state_interval` | 5 | 0-86400 | State update interval |
| `agent.recv_timeout` | 60 | 1-600 | Server response timeout |
| `agent.remote_conf` | 1 | 0/1 | Accept remote configuration |

### 4.4 Syscheck Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `syscheck.rt_delay` | 5 | 0-1000 | Realtime notification delay (ms) |
| `syscheck.max_fd_win_rt` | 256 | 1-1024 | Max Windows realtime dirs |
| `syscheck.max_audit_entries` | 256 | 1-4096 | Max Linux who-data dirs |
| `syscheck.default_max_depth` | 256 | 1-320 | Default recursion depth |
| `syscheck.symlink_scan_interval` | 600 | 1-2592000 | Symlink check interval |
| `syscheck.file_max_size` | 1024 | 0-4095 | Max file size for hashing (MB) |

### 4.5 Monitord Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `monitord.day_wait` | 10 | 0-600 | Wait before log rotation |
| `monitord.compress` | 1 | 0/1 | Compress rotated logs |
| `monitord.sign` | 1 | 0/1 | Sign rotated logs |
| `monitord.monitor_agents` | 1 | 0/1 | Monitor agent connectivity |
| `monitord.rotate_log` | 1 | 0/1 | Enable log rotation |
| `monitord.keep_log_days` | 31 | 0-500 | Days to keep logs |
| `monitord.size_rotate` | 512 | 0-4096 | Rotation size threshold (MB) |
| `monitord.daily_rotations` | 12 | 1-256 | Max rotations per day |
| `monitord.delete_old_agents` | 0 | 0-9600 | Minutes before agent deletion |

### 4.6 Wazuh DB Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `wazuh_db.worker_pool_size` | 8 | 1-32 | Worker threads |
| `wazuh_db.commit_time_min` | 10 | 1-3600 | Min commit interval |
| `wazuh_db.commit_time_max` | 60 | 1-3600 | Max commit interval |
| `wazuh_db.open_db_limit` | 64 | 1-4096 | Max open databases |
| `wazuh_db.rlimit_nofile` | 458752 | 1024-1048576 | File descriptor limit |

### 4.7 Wazuh Modules Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `wazuh_modules.task_nice` | 10 | - | Process nice value |
| `wazuh_modules.max_eps` | 100 | 1-1000 | Max events/second per module |
| `wazuh_modules.kill_timeout` | 10 | 0-3600 | Process termination timeout |
| `wazuh_modules.rlimit_nofile` | 8192 | 1024-1048576 | File descriptor limit |

### 4.8 Debug Options

All debug options follow pattern: `component.debug=N` where N is 0 (off), 1 (basic), 2 (verbose).

| Option | Description |
|--------|-------------|
| `windows.debug` | Windows agent debugging |
| `syscheck.debug` | File integrity monitoring |
| `remoted.debug` | Agent communication daemon |
| `authd.debug` | Agent enrollment daemon |
| `execd.debug` | Active response daemon |
| `monitord.debug` | Monitoring daemon |
| `logcollector.debug` | Log collection |
| `agent.debug` | Agent daemon |
| `wazuh_db.debug` | Database module |
| `wazuh_modules.debug` | Wazuh modules |
| `wazuh_clusterd.debug` | Cluster daemon |
| `analysisd.debug` | Analysis engine |

---

## 5. local_internal_options.conf - Local Overrides

This file allows overriding `internal_options.conf` values without modifying the original. **Survives upgrades.**

```properties
# Example: Enable debug logging for troubleshooting
syscheck.debug=2
remoted.debug=1
agent.debug=1

# Example: Increase file descriptor limits
logcollector.rlimit_nofile=2048
```

**Usage:**
1. Copy desired options from `internal_options.conf`
2. Modify values as needed
3. Restart Wazuh services

---

## 6. preloaded-vars.conf - Installation Variables

Enables unattended/automated installations by pre-defining installation choices.

### 6.1 Common Variables

| Variable | Values | Description |
|----------|--------|-------------|
| `USER_LANGUAGE` | en, br, tr, it, de, pl | Installation language |
| `USER_NO_STOP` | y | Skip confirmation prompts |
| `USER_INSTALL_TYPE` | local, agent, server | Installation type |
| `USER_DIR` | path | Installation directory |
| `USER_DELETE_DIR` | y | Delete existing installation |
| `USER_AUTO_START` | y/n | Auto-start service after install |
| `USER_UPDATE` | y | Update existing installation |
| `USER_BINARYINSTALL` | y | Use pre-compiled binaries |

### 6.2 Feature Toggles

| Variable | Default | Description |
|----------|---------|-------------|
| `USER_ENABLE_ACTIVE_RESPONSE` | y | Enable active response |
| `USER_ENABLE_SYSCHECK` | y | Enable file integrity monitoring |
| `USER_ENABLE_ROOTCHECK` | y | Enable rootkit detection |
| `USER_ENABLE_SYSCOLLECTOR` | y | Enable system inventory |
| `USER_ENABLE_SECURITY_CONFIGURATION_ASSESSMENT` | y | Enable SCA |
| `USER_ENABLE_AUTHD` | y | Enable enrollment daemon |
| `USER_GENERATE_AUTHD_CERT` | y | Auto-generate TLS certificates |
| `USER_CREATE_SSL_CERT` | y | Create manager certificates |

### 6.3 Agent-Specific Variables

| Variable | Description |
|----------|-------------|
| `USER_AGENT_SERVER_IP` | Manager IP address |
| `USER_AGENT_SERVER_NAME` | Manager hostname |
| `USER_AGENT_CONFIG_PROFILE` | Configuration profile name |

### 6.4 Server-Specific Variables

| Variable | Description |
|----------|-------------|
| `USER_ENABLE_EMAIL` | Enable email alerts |
| `USER_EMAIL_ADDRESS` | Alert destination email |
| `USER_EMAIL_SMTP` | SMTP server address |
| `USER_ENABLE_SYSLOG` | Enable remote syslog |
| `USER_WHITE_LIST` | Active response whitelist |
| `USER_CA_STORE` | CA certificate for WPK verification |
| `DOWNLOAD_CONTENT` | Download vulnerability DB content |

### 6.5 Example: Automated Server Install

```bash
# preloaded-vars.conf for automated server installation
USER_LANGUAGE="en"
USER_NO_STOP="y"
USER_INSTALL_TYPE="server"
USER_DIR="/var/ossec"
USER_ENABLE_EMAIL="n"
USER_ENABLE_SYSCHECK="y"
USER_ENABLE_ROOTCHECK="y"
USER_ENABLE_SYSCOLLECTOR="y"
USER_ENABLE_SECURITY_CONFIGURATION_ASSESSMENT="y"
USER_ENABLE_AUTHD="y"
USER_GENERATE_AUTHD_CERT="y"
USER_AUTO_START="y"
USER_WHITE_LIST="192.168.1.0/24"
```

---

## 7. agent.conf - Centralized Agent Configuration

Allows managers to push configuration to agents. Located in manager's `etc/shared/` directory.

### 7.1 Structure

```xml
<agent_config>
  <!-- Applies to all agents -->
</agent_config>

<agent_config name="agent_name">
  <!-- Applies to specific agent -->
</agent_config>

<agent_config os="Linux">
  <!-- Applies to Linux agents -->
</agent_config>

<agent_config profile="webserver">
  <!-- Applies to agents with this profile -->
</agent_config>
```

### 7.2 Targeting Attributes

| Attribute | Description |
|-----------|-------------|
| `name` | Exact agent name match |
| `os` | Operating system (Linux, Windows, etc.) |
| `profile` | Configuration profile from agent's `ossec.conf` |

### 7.3 Example Configuration

```xml
<agent_config profile="webserver">
  <!-- Extra directories for web servers -->
  <syscheck>
    <directories check_all="yes">/var/www</directories>
    <directories realtime="yes">/etc/nginx</directories>
  </syscheck>
  
  <!-- Web server log collection -->
  <localfile>
    <log_format>apache</log_format>
    <location>/var/log/nginx/access.log</location>
  </localfile>
</agent_config>

<agent_config os="Windows">
  <!-- Windows-specific collection -->
  <localfile>
    <log_format>eventchannel</log_format>
    <location>Microsoft-Windows-Sysmon/Operational</location>
  </localfile>
</agent_config>
```

---

## 8. api.yaml - REST API Configuration

YAML configuration for the Wazuh REST API service.

### 8.1 Network Settings

```yaml
host: ['0.0.0.0', '::']    # Listen addresses
port: 55000                 # Listen port
```

### 8.2 TLS/SSL Configuration

```yaml
https:
  enabled: yes
  key: "server.key"
  cert: "server.crt"
  use_ca: False
  ca: "ca.crt"
  ssl_protocol: "auto"      # auto, TLSv1, TLSv1.1, TLSv1.2
  ssl_ciphers: ""           # OpenSSL cipher string
```

### 8.3 Logging

```yaml
logs:
  level: "info"             # disabled, info, warning, error, debug, debug2
  format: "plain"           # plain, json
  max_size:
    enabled: False
    size: "1M"              # K (KB), M (MB)
```

### 8.4 CORS Settings

```yaml
cors:
  enabled: no
  source_route: "*"
  expose_headers: "*"
  allow_headers: "*"
  allow_credentials: no
```

### 8.5 Security & Access Control

```yaml
access:
  max_login_attempts: 50    # Before temporary block
  block_time: 300           # Block duration (seconds)
  max_request_per_minute: 300

drop_privileges: yes        # Run as wazuh user
max_upload_size: 10485760   # 10 MB
authentication_pool_size: 2 # Auth processing threads
```

### 8.6 Remote Configuration Upload

```yaml
upload_configuration:
  remote_commands:
    localfile:
      allow: yes
      exceptions: []
    wodle_command:
      allow: yes
      exceptions: []
  limits:
    eps:
      allow: yes
  agents:
    allow_higher_versions:
      allow: yes
  indexer:
    allow: yes
```

### 8.7 Intervals

```yaml
intervals:
  request_timeout: 10       # API request timeout (seconds)
```

---

## 9. Template Files

Located in `etc/templates/`, these provide localized installation messages.

### 9.1 Directory Structure

```
etc/templates/
├── br/     # Brazilian Portuguese
├── cn/     # Chinese
├── de/     # German
├── el/     # Greek
├── en/     # English
├── es/     # Spanish
├── fr/     # French
├── hu/     # Hungarian
├── it/     # Italian
├── jp/     # Japanese
├── nl/     # Dutch
├── pl/     # Polish
├── ru/     # Russian
├── sr/     # Serbian
├── tr/     # Turkish
└── config/ # Config templates
```

### 9.2 Usage

Selected via `USER_LANGUAGE` in `preloaded-vars.conf` or interactively during installation.

---

## 10. Security Files

### 10.1 wpk_root.pem

Root certificate for WPK (Wazuh Package) verification.

**Purpose:** Validates digitally signed upgrade packages when performing remote agent upgrades.

**Location:** `etc/wpk_root.pem`

**Usage:** Referenced by agent upgrade mechanisms to verify package authenticity.

### 10.2 Certificate Files (Runtime)

Generated during installation or via `wazuh-control`:

| File | Purpose |
|------|---------|
| `sslmanager.cert` | Manager TLS certificate |
| `sslmanager.key` | Manager TLS private key |
| `rootCA.pem` | Certificate Authority (if custom CA) |

---

## 11. Configuration Best Practices

### 11.1 Security Recommendations

1. **Enable TLS/SSL** for all communications
2. **Use password-based enrollment** (`use_password>yes</use_password>`)
3. **Restrict API access** with firewall rules
4. **Set appropriate file descriptor limits** for high-agent deployments
5. **Enable who-data** for audit trails on critical directories

### 11.2 Performance Tuning

1. **High agent count (>500):**
   ```properties
   # internal_options.conf
   remoted.worker_pool=8
   remoted.sender_pool=16
   remoted.rlimit_nofile=1048576
   wazuh_db.worker_pool_size=16
   ```

2. **High event volume:**
   ```xml
   <!-- ossec.conf -->
   <syscheck>
     <max_eps>100</max_eps>
   </syscheck>
   ```
   ```properties
   # internal_options.conf
   logcollector.queue_size=4096
   agent.min_eps=200
   ```

3. **Limited resources:**
   ```properties
   # internal_options.conf
   wazuh_modules.max_eps=50
   syscheck.file_max_size=50
   ```

### 11.3 Troubleshooting Configuration

1. **Enable debug logging temporarily:**
   ```properties
   # local_internal_options.conf
   syscheck.debug=2
   remoted.debug=2
   agent.debug=2
   ```

2. **Check configuration validity:**
   ```bash
   /var/ossec/bin/wazuh-analysisd -t
   /var/ossec/bin/wazuh-syscheckd -t
   /var/ossec/bin/wazuh-logcollector -t
   ```

3. **Verify API configuration:**
   ```bash
   /var/ossec/api/scripts/wazuh_apid.py -t
   ```

### 11.4 Backup Recommendations

Always backup before changes:
```bash
cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
cp /var/ossec/etc/internal_options.conf /var/ossec/etc/internal_options.conf.bak
```

---

## Appendix A: Quick Reference Card

### Common Tasks

| Task | Configuration Location |
|------|----------------------|
| Change scan frequency | `ossec.conf` → `<syscheck><frequency>` |
| Add monitored directory | `ossec.conf` → `<syscheck><directories>` |
| Add log file | `ossec.conf` → `<localfile>` |
| Enable real-time monitoring | `<directories realtime="yes">` |
| Change agent buffer size | `ossec.conf` → `<client_buffer><queue_size>` |
| Enable debug logging | `local_internal_options.conf` → `component.debug=2` |
| Increase file limit | `internal_options.conf` → `component.rlimit_nofile` |
| Configure API port | `api.yaml` → `port:` |
| Push config to agents | `etc/shared/agent.conf` |

### Service Commands

```bash
# Restart all services
systemctl restart wazuh-manager
systemctl restart wazuh-agent

# Or using wazuh-control
/var/ossec/bin/wazuh-control restart

# Test configuration
/var/ossec/bin/wazuh-control status
```

---

*Document generated from Wazuh repository analysis. Last updated: 2026.*
