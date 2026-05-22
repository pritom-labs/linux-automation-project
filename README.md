# linux-automation-project

This project contains beginner Linux automation scripts created for learning System Administration and Cyber Security automation.

## Features

- Automatic system updates
- Cron job automation
- Bash scripting
- Linux task scheduling

## Technologies Used

- Linux (Ubuntu)
- Bash
- Cron Jobs

## Current Script

### auto_update.sh

This script automatically updates and upgrades the Linux system.

```bash
sudo apt update && sudo apt upgrade -y
```
## Cron Job Setup

Run the script automatically every day at 2 AM.

```bash
0 2 * * * /home/ubuntu/auto_update.sh
```
