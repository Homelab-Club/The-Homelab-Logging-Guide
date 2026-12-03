# The-Homelab-Logging-Guide
<img width="352" height="562" alt="The Homelab Logging Guide" src="https://github.com/user-attachments/assets/6a3a79af-5464-48f8-96fe-f0d9b5e4ffeb" />

# The Homelab Logging Guide

**Book Link:** https://a.co/d/09Lg8vsM

**By Kevin Villarreal | Homelab Club**

Welcome to the official GitHub repository for *The Homelab Logging Guide: A Practical Guide to Log Collection, Analysis and Troubleshooting*, part of the Homelab Club book series.

This repository contains the configuration files, Docker Compose files, Alloy configurations, LogQL queries, scripts, and practical examples that accompany the book. These resources help you follow the hands-on exercises without having to type lengthy configuration files from the printed or digital edition.

## About the Book

*The Homelab Logging Guide* guides you through building and managing a centralized logging platform in your own homelab. You will learn how to collect logs from different systems, centralize them with Grafana Loki and Grafana Alloy, search and filter log data using LogQL, build Grafana dashboards, and investigate problems across your infrastructure.

The book also introduces Logstash, Elasticsearch, and Kibana (ELK) as an alternative approach to log collection and analysis.

The examples are designed for a learning environment using Proxmox VE, Linux, Docker Compose, and a range of common homelab systems. You can adapt them to your own infrastructure.

## Repository Contents

Files are organized by chapter to make it easy to find the resources associated with each exercise.

- **Grafana, Loki and Alloy**: Docker Compose configuration and supporting files for deploying the centralized logging platform.
- **Linux log collection**: Alloy configuration examples for collecting Linux system and journal logs.
- **Windows log collection**: Alloy configuration examples for collecting Windows Event Logs.
- **Docker logging**: Examples for collecting and forwarding Docker container logs.
- **Proxmox and network Syslog**: Configuration examples for forwarding Proxmox and pfSense Syslog messages.
- **LogQL queries**: Practical examples for searching, filtering, and analyzing log data.
- **Grafana dashboards**: Supporting examples for building dashboards and visualizing collected logs.
- **Logstash and ELK**: Configuration examples and supporting files for the Logstash, Elasticsearch, and Kibana deployment.

Additional files may be added as the book and its examples are updated.

## How to Use This Repository

1. Browse the folders to find the chapter you are following.
2. Open a file to view its contents directly on GitHub.
3. Use the **Raw** button to view the plain-text version of a file.
4. Copy the contents or download the file to your homelab.
5. Review the configuration and customize it for your environment before running it.

You can also download the repository as a ZIP file using **Code → Download ZIP** on the repository's main page.

## Important: Customize Before Use

The examples are provided for educational purposes. Your network addresses, hostnames, Docker configuration, storage settings, and other environment details may differ from those used in the book.

Review each file before deploying it. Update example IP addresses and hostnames to match your own network. Never commit passwords, API keys, private certificates, or other sensitive information to a public repository.

Some configurations require administrative privileges and may modify system settings or expose network services. Understand what a configuration does before applying it.

## Requirements

Depending on the chapter, you may need:

- Proxmox VE or another supported virtualization platform
- A Linux virtual machine for the centralized logging server
- Ubuntu Server or another supported Linux distribution
- Docker Engine and Docker Compose
- Basic Linux command-line and SSH knowledge
- A Windows system for the Windows Event Log exercises
- A firewall or network device that supports Syslog forwarding
- Basic knowledge of IP addressing and networking

Check the relevant chapter for the specific requirements.

## About Homelab Club

Homelab Club helps IT enthusiasts, self-hosters, and aspiring IT professionals learn through practical homelab projects.

Explore more book resources and apparel at [homelab-club.com](https://homelab-club.com/).

## Feedback and Contributions

Found an issue, outdated configuration, or improvement? Please open a GitHub issue describing the problem and the chapter or file concerned.

When reporting an issue, include the relevant software version and error message where possible. Remove passwords, tokens, and other sensitive information before submitting configuration files or log output.

Thank you for learning with Homelab Club. Happy homelabbing!

**Kevin Villarreal**  
Author, *The Homelab Logging Guide*  
Homelab Club
