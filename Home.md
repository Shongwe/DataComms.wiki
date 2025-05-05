# 📚 Informatics 3 Project Server – Wiki Home

Welcome to the central documentation hub for the **Informatics 3 Project Server**.

---

## 🔗 Quick Navigation

- [🛠️ Installation Guide](wiki_installation.md)
- [💡 Usage Guide](wiki_usage.md)
- [📡 API Documentation](wiki_api.md)
- [🗄️ Database Schema](wiki_database.md)
- [🔐 Authentication](wiki_authentication.md)
- [❓ Frequently Asked Questions](wiki_faq.md)
- [🤝 Contributing Guide](wiki_contributing.md)

---

## 📌 Project Summary

The **Informatics 3 Project Server** is a secure, web-based collaboration platform designed for Informatics 3B students. It supports:

- 🗂️ File management via FTP
- 🔄 Version control via Git
- 📝 Blogging for project progress
- 💬 Forum discussions within teams

### 👥 User Roles

| Role    | Description                           |
|---------|---------------------------------------|
| Admin   | Full system access and user management |
| Student | Collaborate, upload, and document work |

# 🛠️ Installation Guide

## 📦 Requirements

- Ubuntu Server 22.04 LTS
- At least 2GB RAM and 100GB storage
- Stable Internet connection

## 🔧 Step-by-Step Setup

### 1. Update the system
```bash
sudo apt update && sudo apt upgrade
```
### 2. **Install essential packages**
   ```bash
   sudo apt install apache2 mariadb-server php php-mysql git vsftpd ufw
   ```
### 3. **Configure FTP (vsftpd)** 
   - Edit `/etc/vsftpd.conf`
   - Enable `local_enable=YES`, `write_enable=YES`, and `chroot_local_user=YES`
   - Restart service: `sudo systemctl restart vsftpd`
### 4. **Secure MariaDB**
   ```bash
   sudo mysql_secure_installation
   ```

### 5. **Set up firewall**
   ```bash
   sudo ufw allow OpenSSH
   sudo ufw allow 80/tcp
   sudo ufw allow 21/tcp
   sudo ufw enable
   ```

### 6. **Clone the project repo**
   ```bash
   git clone https://github.com/Shongwe/informatics3-server.git /var/www/html/
   ```

### 7. **Set up Git repositories**
   - Create bare repos: `/var/git/<team-name>.git`
   - Initialize with `git init --bare`

### 8. **Configure Apache/Nginx**
   - Set DocumentRoot to `/var/www/informatics3`
   - Enable site and restart web server

## Done!
Now access the platform via `http://192.168.56.102:5000`