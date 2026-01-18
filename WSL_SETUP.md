# Run the App on Ubuntu WSL via VS Code

Access URLs:
- Frontend: http://localhost:4200
- Backend:  http://localhost:8080

## 1) Install WSL + Ubuntu (Windows only)
- PowerShell (Admin): `wsl --install`
- Reboot if prompted, set a UNIX username/password.

## 2) VS Code WSL setup
- Install VS Code on Windows.
- Install extension: **Remote - WSL**.
- In VS Code: `F1` → "WSL: New WSL Window".
- Open your project folder inside WSL (e.g., `/mnt/c/Users/<you>/Downloads/Peoject Task`).

## 3) Install prerequisites inside WSL (Ubuntu)
```bash
sudo apt update
sudo apt install -y openjdk-17-jdk maven postgresql postgresql-contrib
# NVM + Node 18
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.nvm/nvm.sh
nvm install 18
# Angular CLI
npm install -g @angular/cli
```

## 4) Database setup (inside WSL)
```bash
sudo service postgresql start
sudo -u postgres psql
CREATE DATABASE contactdb;
CREATE USER postgres WITH PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE contactdb TO postgres;
\q
```
If you change credentials, update `contact-app-backend/src/main/resources/application.properties`.

## 5) Run the backend (WSL/VS Code terminal)
```bash
cd "/mnt/c/Users/<you>/Downloads/Peoject Task/contact-app-backend"
mvn clean install
mvn spring-boot:run
```
- Backend: http://localhost:8080
- Swagger: http://localhost:8080/swagger-ui.html

## 6) Run the frontend (second WSL/VS Code terminal)
```bash
cd "/mnt/c/Users/<you>/Downloads/Peoject Task/contact-app-frontend"
npm install
npm start
```
- Frontend: http://localhost:4200

## 7) Use from Windows/mac browser
- Open your regular browser: frontend at 4200, backend at 8080.
- CORS is already configured for `http://localhost:4200`.

## Common issues
- **Port busy:** change `server.port` in `application.properties` or stop the conflicting service.
- **DB connection errors:** ensure Postgres is running (`sudo service postgresql status`) and credentials/DB name match.
- **Missing modules:** rerun `npm install` in `contact-app-frontend`.

## Notes for macOS users
- WSL is Windows-only. On mac, run the same commands directly in Terminal (Homebrew for packages) or SSH into a WSL/Ubuntu box and follow these steps.
