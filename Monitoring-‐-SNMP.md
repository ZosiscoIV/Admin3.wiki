# Installation and Configuration of LibreNMS

This guide explains how to install LibreNMS in a Proxmox LXC container, configure Proxmox nodes for SNMP monitoring, and set up the pfSense.

---

## 1. Installing LibreNMS in a Proxmox LXC Container

We will use the **Proxmox VE Helper-Scripts** community script to simplify the installation.

### Steps:

  - Open a terminal on your Proxmox node.
  - Run this command:

    ```bash
    bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/ct/librenms.sh)"
    ```

  - Follow the wizard.

When it's done, a LibreNMS access URL will be displayed.  
The script automatically installs:

- NGINX
- PHP
- MariaDB
- SNMP library
- Dispatcher for automatic polling

---

## 2. Configuring SNMP on Proxmox Nodes

You must install and configure the SNMP service on each Proxmox node you wish to monitor.

### Installing the SNMP Service

On each Proxmox node:

```bash
apt update && apt install snmpd -y
```

### Editing the Configuration File

Edit:

```bash
nano /etc/snmp/snmpd.conf
```

Make the following changes:

#### Allow Network Listening

```diff
- # agentAddress udp:127.0.0.1:161
+ agentAddress udp:161
```

#### Set the Read-Only Community

Add the following line (replace `<IP_LibreNMS>` with the LibreNMS container IP):

```conf
rocommunity public <IP_LibreNMS>
```

Save the file and restart the service:

```bash
systemctl restart snmpd
```

---

## 3. pfSense Firewall Configuration

Since LibreNMS is behind pfSense, you must allow monitoring traffic to the Proxmox nodes.

### Network Traffic to Allow

| Type | Protocol | Port |
|-------|-----------|------|
| SNMP Polling | UDP | 161 |
| Ping | ICMP | — |

### Creating the Rules

Go to **Firewall > Rules** on the interface used by LibreNMS and add:

| Action | Protocol | Source | Port | Destination | Port | Description |
|--------|-----------|--------|------|-------------|------|-------------|
| Pass | UDP | IP/Alias LibreNMS | * | IP/Alias Proxmox Nodes | 161 | SNMP Monitoring |
| Pass | ICMP | IP/Alias LibreNMS | * | IP/Alias Proxmox Nodes | * | Ping Monitoring |

You can create an alias containing the IPs of your nodes to simplify the rules.

---

## 4. Adding a Host in LibreNMS

1. Connect to the web interface of LibreNMS.
2. Go to "Devices" → "Add Device"
3. Enter:

- Hostname: IP of the Proxmox node

4. Click "Add Device".

If configured correctly, LibreNMS will automatically detect the proxmox and begin displaying:

- CPU
- RAM
- Disks
- Network traffic
- SNMP graphs

---

### Conclusion

LibreNMS is now operational, and Proxmox nodes are monitored via SNMP.
