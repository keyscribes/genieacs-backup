GenieACS Backup

Automated backup system for GenieACS configurations, presets, and related data. This repository is designed to store regular snapshots of your GenieACS environment to GitHub for safety, versioning, and easy recovery.


---

📌 Features

🔄 Automated backup using Git

🗂️ Version history for all configuration changes

☁️ Secure off-site storage on GitHub

🛠️ Easy restore process

🕒 Supports scheduled backups (cron)



---

📁 Repository Structure

backup-genieacs/
├── config/        # GenieACS configuration files
├── presets/      # Presets and provisioning rules
├── scripts/      # Backup automation scripts
└── logs/         # Backup logs (optional)


---

🚀 Getting Started

1. Clone Repository

git clone https://github.com/keyscribes/genieacs-backup.git
cd genieacs-backup

2. Initialize Backup Folder

Create folders if they don’t exist:

mkdir -p config presets scripts logs


---

🔁 Manual Backup

git add .
git commit -m "Backup GenieACS - $(date +'%Y-%m-%d %H:%M:%S')"
git push


---

⏰ Automatic Backup (Cron)

Edit crontab:

crontab -e

Add daily backup at 2 AM:

0 2 * * * cd /home/backup-genieacs && git add . && git commit -m "Auto Backup $(date +\"\\%Y-\\%m-\\%d\\")" && git push >> logs/backup.log 2>&1


---

🔄 Restore Backup

git pull

Then copy files back into your GenieACS directories as needed.


---

🔐 Security Notes

Never store API keys, tokens, or passwords in this repository

Use .gitignore for sensitive files

Prefer private repository for production systems



---

🧑‍💻 Maintainer

keyscribes
GitHub: https://github.com/keyscribes


---

📜 License

This project is open-source and available under the MIT License.


---

> "Better a boring backup than an exciting disaster." 😄
