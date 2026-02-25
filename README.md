Projects
 1- Server Monitoring with Datadog
Scenario
In a production environment, servers must be continuously monitored to detect performance issues, outages, and resource exhaustion.
 Your company uses Datadog as the monitoring tool.
With what you know using Ansible, you are required to onboard new servers into Datadog using automation, below are the manual steps to install it on a server.
DD_API_KEY=a051942312cda8191df62a021c111ca5 \
DD_SITE="datadoghq.com" \
DD_ENV=dev \
bash -c "$(curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh)"
DD_HOSTNAME="student-server"
export DD_API_KEY
export DD_SITE
export DD_HOSTNAME
curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh | bash


systemctl enable datadog-agent
systemctl start datadog-agent
systemctl status datadog-agent


Task
 Go ahead and write an Ansible playbook that will accomplish that.


2- Server Backups Automation
Scenario
At work, servers must be backed up regularly to prevent data loss caused by accidental deletion, system failures, or security incidents.
 Your company requires that critical system and application data be backed up on a scheduled basis.
Using your knowledge of Ansible, you are required to automate the server backup process.
 Below are the manual steps currently used to perform backups on a server.
Manual Backup Procedure
2.1 Create Backup Directory
mkdir -p /backups
chmod 700 /backups

2.2 Create Timestamp Variable
DATE=$(date +%F_%H-%M-%S)

2.3 Backup Important Directories
Backup system configuration files:
tar -czvf /backups/etc_backup_$DATE.tar.gz /etc

Backup web application files:
tar -czvf /backups/web_backup_$DATE.tar.gz /var/www

2.4 Verify Backup Files
ls -lh /backups

Task
Write an Ansible playbook that automates the same backup process.

3- Server Patching Automation
Scenario
In your company, all servers need to have their security packages updated monthly to ensure the systems remain secure and compliant.
 Manually patching servers is time-consuming and error-prone.
As an engineer, you are required to automate server security updates using Ansible and schedule the task with a Cron job.
Manual Patching Procedure
3.1 Update Security Packages on Linux
For Debian/Ubuntu:
sudo apt update
sudo apt upgrade -y
sudo apt install unattended-upgrades -y

For RHEL/CentOS/Amazon Linux:
sudo yum updateinfo security
sudo yum update -y


3.2 Verify Updates
# Debian/Ubuntu
sudo apt list --upgradable


# RHEL/CentOS/Amazon Linux
sudo yum check-update

 Task
Write an Ansible playbook that automates server patching.

project4 

Your company already uses Datadog as the primary enterprise monitoring platform. Leadership has approved adding Prometheus + Grafana as a secondary open source monitoring stack.

For this , we need to deploy Prometheus node exporter on all the linux machines and all the environment. ( dev, qa, uat, prod).
You are in charge of rolling this out. Please go ahead and give the rollout strategy.
