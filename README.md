# Flask User Form with MySQL RDS on AWS

A simple Flask app that saves a **username**, **phone number** and **place** to MySQL and lists the saved entries. It runs on an Amazon Linux 2023 EC2 instance with an AWS RDS MySQL database.

## Features
- Clean, responsive form with a live database status
- Stores data in AWS RDS MySQL over TLS
- Lists saved entries
- Dockerfile, multistage Dockerfile and Docker Compose included

## Project structure
```
├── app.py                  # Flask backend
├── requirements.txt
├── templates/form.html     # Page
├── static/styles.css       # Design
├── Dockerfile
├── multistagedocker/Dockerfile
├── docker-compose.yml
└── setup.sh
```

## Prerequisites
- EC2 instance running Amazon Linux 2023
- RDS MySQL instance
- Security groups allowing port **5000** to EC2 (from your IP) and port **3306** from EC2 to RDS

## 1. Set up MySQL
Run this on your RDS instance:
```sql
CREATE DATABASE mydb;
USE mydb;
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100),
    phone VARCHAR(20),
    place VARCHAR(100)
);
```

## 2. Install on EC2
```bash
sudo dnf update -y
sudo dnf install git python3-pip -y
pip3 install flask pymysql
git clone https://github.com/Ardx1416/FlaskApp-withDbConnect.git
cd FlaskApp-withDbConnect
```

## 3. Configure the database
Run `nano app.py` and replace the placeholder values:
```python
DB_HOST = os.getenv("DB_HOST", "your-rds-endpoint")
DB_USER = os.getenv("DB_USER", "admin")
DB_PASS = os.getenv("DB_PASS", "yourpassword")
DB_NAME = os.getenv("DB_NAME", "mydb")
```
Do not commit your real password to GitHub.

## 4. Run
```bash
python3 app.py          # foreground
nohup python3 app.py &  # background
```
Open `http://<EC2_PUBLIC_IP>:5000`.

## Docker (optional, requires Docker installed)
Local database with Compose, then open port 5003:
```bash
docker compose --profile local-db up --build
```
For RDS with Compose, put `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME` and `DB_SSL_MODE=required` in a `.env` file, then run `docker compose up --build`.

Multistage build:
```bash
docker build -t multibuildflask -f multistagedocker/Dockerfile .
```

## Note
This is a learning project with no login. Don't store real personal data in it.
