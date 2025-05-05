# 📚 Informatics 3 Project Server – Wiki Home

Welcome to the central documentation hub for the **Informatics 3 Project Server**.

---

## 🔗 Quick Navigation

- [Installation Guide](#installation-guide)
- [Usage Guide](#usage-guide)
- [API Documentation](#api-documentation)
- [Database Schema](#database-schema)
- [Authentication](#authentication)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Contributing Guide](#contributing-guide)

---

## 📌 Project Summary

The **Informatics 3 Project Server** is a secure, web-based collaboration platform designed for Informatics 3B students. It supports:

- 🗂️ File management via FTP  
- 🔄 Version control via Git  
- 📝 Blogging for project progress  
- 💬 Forum discussions within teams  

### 👥 User Roles

| Role    | Description                            |
|---------|----------------------------------------|
| Admin   | Full system access and user management |
| Student | Collaborate, upload, and document work |

---

## Installation Guide

### 📦 Requirements

- Ubuntu Server 22.04 LTS  
- At least 2GB RAM and 100GB storage  
- Stable Internet connection  

### 🔧 Step-by-Step Setup

#### 1. Update the system
```bash
sudo apt update && sudo apt upgrade
```

#### 2. Install essential packages
```bash
sudo apt install apache2 mariadb-server php php-mysql git vsftpd ufw
```

#### 3. Configure FTP (vsftpd)
- Edit `/etc/vsftpd.conf`
- Enable `local_enable=YES`, `write_enable=YES`, and `chroot_local_user=YES`
- Restart service:
```bash
sudo systemctl restart vsftpd
```

#### 4. Secure MariaDB
```bash
sudo mysql_secure_installation
```

#### 5. Set up firewall
```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 21/tcp
sudo ufw enable
```

#### 6. Clone the project repo
```bash
git clone https://github.com/Shongwe/informatics3-server.git /var/www/html/
```

#### 7. Set up Git repositories
- Create bare repos: `/var/git/<team-name>.git`
- Initialize with:
```bash
git init --bare
```

#### 8. Configure Apache/Nginx
- Set DocumentRoot to `/var/www/informatics3`
- Enable the site and restart web server

---

## Usage Guide

### Accessing the Web Portal
- URL: `http://<server-ip>`
- Register with student credentials
- Join or create a team to unlock project tools

### FTP Access
- Use FileZilla or terminal FTP client
- Host: `<server-ip>`
- Login with your credentials
- Upload to your team directory only

### Git Version Control
- Repo URL: `git@<server-ip>:/var/git/<team-name>.git`
- Use SSH keys or HTTPS depending on server setup

### Blogging
- Navigate to the "Blog" section
- Write about progress, updates, or project notes

### Forum
- Discuss issues, assign tasks, or collaborate on ideas
---

## API Documentation

### Authentication
- `POST /api/login`
- `POST /api/register`

### Teams
- `GET /api/teams`
- `POST /api/teams`

### Files
- `POST /api/upload`
- `GET /api/files/:teamId`

### Blog
- `GET /api/blog/:teamId`
- `POST /api/blog/:teamId`
---

## Database Schema

### Tables

### Users
- `id`: INT, PK
- `name`: VARCHAR
- `email`: VARCHAR (unique)
- `password`: VARCHAR (hashed)
- `role`: ENUM('admin', 'student')

### Teams
- `id`: INT, PK
- `name`: VARCHAR
- `created_by`: FK to Users

### TeamMembers
- `id`: INT, PK
- `team_id`: FK to Teams
- `user_id`: FK to Users

### BlogPosts
- `id`: INT, PK
- `team_id`: FK to Teams
- `title`: VARCHAR
- `content`: TEXT
- `created_at`: TIMESTAMP

### ForumPosts
- `id`: INT, PK
- `team_id`: FK to Teams
- `author_id`: FK to Users
- `message`: TEXT
- `posted_at`: TIMESTAMP
---

## Authentication

### Registration
- Students register with name, email, and password
- Emails must be unique

### Login
- JWT or session-based login system
- Passwords hashed with bcrypt or Argon2

### Roles
- Admin: Full access
- Student: Limited to team and collaboration areas

### Session Handling
- Inactivity timeout: 15 minutes
- CSRF protection for all POST/PUT routes

---

## Contributing Guide

_📄 To be added: how to fork, clone, branch, make pull requests, and coding standards._

---

## ✅ Done!

Now access the platform via:  
**http://192.168.56.102:5000**



