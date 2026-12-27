# Infrastructure Portfolio

Tools for running Linux and Windows servers, watching networks and automating fixes with Ansible. I'm Tennyson, an infrastructure engineer in Atlanta.

I used Claude Code to build administrative tools that make life easier.

All hosts, names and emails in the pictures are invented.

Click a picture or a project name to jump to its description.

<table>
<tr>
<td width="50%" valign="top"><a href="#cve-command-center"><img src="images/cve-dashboard.png" alt="Screenshot of CVE Command Center"><br><b>CVE Command Center</b></a></td>
<td width="50%" valign="top"><a href="#network-map"><img src="images/network-map.png" alt="Screenshot of Network Map"><br><b>Network Map</b></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="#ansible-gui"><img src="images/ansible-gui.png" alt="Screenshot of Ansible GUI"><br><b>Ansible GUI</b></a></td>
<td width="50%" valign="top"><a href="#salt-gui"><img src="images/salt-gui.png" alt="Screenshot of Salt GUI"><br><b>Salt GUI</b></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="#email-authenticity-verifier"><img src="images/email-verifier.png" alt="Screenshot of Email Authenticity Verifier"><br><b>Email Authenticity Verifier</b></a></td>
<td width="50%" valign="top"><a href="#eml2pdf"><img src="images/eml2pdf-preview.png" alt="Screenshot of EML2PDF"><br><b>EML2PDF</b></a></td>
</tr>
</table>

| Area | Projects |
| --- | --- |
| Linux | [Linux admin tools](#linux-admin-tools), [Task manager](#task-manager), [CVE Command Center](#cve-command-center) |
| Networking | [Network Map](#network-map), [Firewall manager](#firewall-manager) |
| Ansible and automation | [Ansible GUI](#ansible-gui), [Ansible playbooks](#ansible-playbooks), [Salt GUI](#salt-gui) |
| Security | [CVE Command Center](#cve-command-center), [Email Authenticity Verifier](#email-authenticity-verifier) |
| Everyday tools | [EML2PDF](#eml2pdf) |

I'm happy to walk through the code of any project.

## CVE Command Center

Finds which servers are exposed to known security flaws, puts the most urgent first, and writes the Ansible playbook that fixes them. It checks installed packages against Red Hat, Oracle Linux and Microsoft advisories, and marks flaws that CISA lists as already used in attacks.

![The dashboard, with counts at the top and a list of security flaws sorted by urgency](images/cve-dashboard.png)

![The Ansible playbook that the tool wrote for an Apache flaw on two web servers](images/cve-playbook.png)

**Built with:** Python, FastAPI, PostgreSQL, Docker, Ansible

## Network Map

Draws live network traffic as a map, and warns about port scans, password guessing and lost packets. Every packet can be opened to see its addresses, VLAN and contents. It opens and saves Wireshark capture files.

![Devices connected through a router to websites, with the packets of a database server listed below](images/network-map.png)

There is a Windows version too:

![The Windows version in dark mode, explaining a port scan](images/network-map-windows.png)

**Built with:** Python, C#, WinUI 3

## Ansible GUI

A web page for running Ansible. It manages the server list, edits playbooks and roles, shows output live and keeps a history of past runs.

![A finished health check on three servers, with disk, memory and load for each](images/ansible-gui.png)

**Built with:** Python, Flask, ansible-runner, SQLite

## Ansible playbooks

Playbooks for Oracle Linux and Red Hat Enterprise Linux servers:

- **Update servers:** installs updates one server at a time, and restarts a server only if it needs it.
- **Patch a kernel flaw (CVE-2026-98432):** brings Oracle Linux 8 to 8.10, then confirms that each server runs a patched kernel.
- **Scan for Java4Shell (CVE-2026-114938):** checks every Java on every server and collects a report from each.
- **Health check and weekly SSD trim** across all servers.

## Linux admin tools

Small tools for Oracle Linux and Red Hat Enterprise Linux.

### Task manager

Shows CPU, memory, disk and network use as it changes, and can stop processes:

![The task manager, with CPU and memory graphs above a list of processes](images/task-manager.png)

### Firewall manager

Changes `firewalld` rules, and warns before a change that could cut off SSH:

![The firewall manager, with the rules of the public zone and a form to add one](images/firewall.png)

### Other tools

There are also tools for SSD trim, health checks, user audits, backups and failed SSH logins, and troubleshooting notes on joining Linux servers to Active Directory.

**Built with:** Python, Tk, Bash

## Salt GUI

Edits Salt states, pillars and top files kept on GitHub, and has a form for every Salt command. It shows the differences and looks for mistakes before anything is sent.

![The top file page, where servers are matched to states](images/salt-gui.png)

**Built with:** Python, JavaScript, Git

## Email Authenticity Verifier

An Outlook add-in that says whether an email looks legitimate, like phishing or malicious, and why. The check runs on the device, so nothing about the email is sent anywhere.

![Three example results: legitimate, phishing and malicious, each with its reasons](images/email-verifier.png)

**Built with:** JavaScript, Office add-in tools

## EML2PDF

A Windows app that turns saved emails, including Outlook ones, into PDF files. Everything happens on the computer, and it blocks scripts and tracking images. It can also save the attachments.

![The app after converting four emails](images/eml2pdf.png)

The finished PDF can be checked inside the app:

![The preview window, showing an email about a patch window as a PDF](images/eml2pdf-preview.png)

**Built with:** C#, WinUI 3, Python

## Copyright

© 2026 Tennyson. All rights reserved. This work is here to view, not to reuse.
