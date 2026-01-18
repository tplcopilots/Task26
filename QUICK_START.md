# Quick Start Guide

## Prerequisites Installation

### 1. Install PostgreSQL (Ubuntu)
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### 2. Create Database
```bash
sudo -u postgres psql
CREATE DATABASE contactdb;
CREATE USER postgres WITH PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE contactdb TO postgres;
\q
```

### 3. Install Java 17 (Ubuntu)
```bash
sudo apt update
sudo apt install openjdk-17-jdk
java -version
```

### 4. Install Maven (Ubuntu)
```bash
sudo apt update
sudo apt install maven
mvn -version
```

### 5. Install Node.js and npm (Ubuntu)
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm -v
```

### 6. Install Angular CLI
```bash
sudo npm install -g @angular/cli
ng version
```

## Running the Application

### Step 1: Start the Backend

Open Terminal 1 (or IntelliJ IDEA):

```bash
cd "contact-app-backend"
mvn clean install
mvn spring-boot:run
```

Wait for the message: "Started ContactAppApplication in X seconds"

Backend will be available at: http://localhost:8080
Swagger UI: http://localhost:8080/swagger-ui.html

### Step 2: Start the Frontend

Open Terminal 2 (or VS Code):

```bash
cd "contact-app-frontend"
npm install
npm start
```

Wait for the message: "Compiled successfully"

Frontend will be available at: http://localhost:4200

### Step 3: Test the Application

1. Open browser to http://localhost:4200
2. Click "Sign Up" to create a new account
3. Fill in the registration form and submit
4. Login with your credentials
5. You'll be redirected to the Dashboard
6. Click "Add Contact" to create your first contact
7. Test edit, delete, and pagination features
8. Navigate to Profile to update your information

## Verification Steps

### Backend Verification
- ✅ Check http://localhost:8080/swagger-ui.html loads
- ✅ Database tables are created automatically
- ✅ No errors in console

### Frontend Verification
- ✅ Check http://localhost:4200 loads
- ✅ Login page displays correctly
- ✅ Can register new user
- ✅ Can login successfully
- ✅ Dashboard loads with navbar

## Default Database Configuration

**Database Name:** contactdb
**Username:** postgres
**Password:** postgres
**Host:** localhost
**Port:** 5432

To change these, edit: `contact-app-backend/src/main/resources/application.properties`

## Common Issues & Solutions

### Issue: Port 8080 already in use
**Solution:** Stop any service using port 8080 or change the port in application.properties

### Issue: Database connection failed
**Solution:** 
- Ensure PostgreSQL is running: `sudo systemctl status postgresql`
- Verify database exists: `sudo -u postgres psql -l`
- Check credentials in application.properties

### Issue: npm install fails
**Solution:**
- Clear npm cache: `npm cache clean --force`
- Delete node_modules and package-lock.json, then run `npm install` again

### Issue: CORS errors in browser
**Solution:** Ensure backend is running and CORS is configured for http://localhost:4200

## Stopping the Application

### Stop Backend
Press `Ctrl + C` in the terminal running the Spring Boot application

### Stop Frontend
Press `Ctrl + C` in the terminal running `npm start`

## Testing with Swagger

1. Open http://localhost:8080/swagger-ui.html
2. Try the `/api/auth/register` endpoint
3. Then try `/api/auth/login` to get a JWT token
4. Click "Authorize" button and paste the token
5. Test other endpoints with authentication

## Project Features Checklist

### Module 1 - Backend ✅
- [x] User Registration API
- [x] User Login API
- [x] User Update API
- [x] Create Contact API
- [x] List Contacts API (Paginated)
- [x] Update Contact API
- [x] Delete Contact API
- [x] Delete All Contacts API
- [x] Swagger Documentation

### Module 2 - Authentication UI ✅
- [x] Login Page
- [x] Register Page
- [x] Form Validation
- [x] Error Handling
- [x] JWT Token Management

### Module 3 - Dashboard UI ✅
- [x] Contact List (Paginated)
- [x] Add Contact Modal
- [x] Edit Contact Modal
- [x] Delete Contact
- [x] Delete All Contacts
- [x] Profile Management
- [x] Navbar with Logout

## Next Steps

1. Customize the styling to match your brand
2. Add profile picture upload functionality
3. Implement search and filter features
4. Add contact categories
5. Export contacts to CSV
6. Add email notifications

## Support

For detailed information:
- Backend README: `contact-app-backend/README.md`
- Frontend README: `contact-app-frontend/README.md`
- Main README: `README.md`
