# Yemen Universities Student System

> Part of the M.GH.AL Technology Ecosystem  
> Developed and maintained by **Mohammed Ghaleb Alaosimi**.

A scalable academic and student-management platform built with React, Node.js, Express, and PostgreSQL. The current codebase provides a foundation for student records, academic scheduling, role-based administration, and institutional notifications.

> **Project scope:** The repository currently reflects the existing university scheduling and student-management implementation. Multi-institution onboarding and broader cross-university workflows are part of the product direction and should not be considered delivered unless implemented and verified in the code.

## 🚀 Features

- **Student Management**: Register, verify, and manage student profiles
- **Schedule Management**: Create, view, and override class schedules
- **Role-Based Access Control**: Admin and Super Admin roles with different permissions
- **Notifications**: Automated daily schedule summaries via cron jobs
- **Authentication**: JWT-based authentication with email/phone verification
- **Real-time Updates**: Schedule overrides with instant notifications

## 📋 Prerequisites

- Node.js 16+ 
- PostgreSQL 12+
- npm or yarn

## 🛠️ Installation

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/mghalaosimi-web/yemen-universities-student-system.git
   cd yemen-universities-student-system
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```
   *(This automatically installs dependencies for both backend and frontend, and generates the Prisma client.)*

3. **Configure environment variables**
   ```bash
   cd backend && cp .env.example .env
   # Edit backend/.env with your database URL and JWT secret
   ```

4. **Set up the database**
   ```bash
   cd backend && npx prisma migrate dev --name init && npx prisma db seed
   ```

5. **Start development servers**
   ```bash
   npm run dev
   ```

## 🚀 Deployment on Render

### Step 1: Push to GitHub
Make sure your code is pushed to GitHub.

### Step 2: Create Render Account
Go to [render.com](https://render.com) and create an account.

### Step 3: Create PostgreSQL Database
1. Click "New" → "PostgreSQL"
2. Give it a name (e.g., `manar-schedule-db`)
3. Choose the plan (Free or Starter recommended)
4. Create the database
5. Copy the connection string

### Step 4: Deploy Backend Service
1. Click "New" → "Web Service"
2. Connect your GitHub repository
3. Configure as follows:
   - **Name**: `manar-schedule-system`
   - **Runtime**: Node
   - **Build Command**: `npm install && npm run build:frontend && cd backend && npx prisma generate && npx prisma migrate deploy`
   - **Start Command**: `node backend/src/server.js`

4. **Add Environment Variables**:
   ```
   DATABASE_URL=<your_postgresql_connection_string>
   JWT_SECRET=<generate_a_secure_random_string>
   NODE_ENV=production
   ```

5. Create the service

### Step 5: Run Database Migrations
After deployment, run migrations in Render:
1. Go to your service in Render
2. Click "Shell" 
3. Run: `cd backend && npx prisma migrate deploy`
4. Run: `cd backend && node prisma/seed.js` (to seed initial data)

### Step 6: Test the Deployment
1. Visit your service URL
2. Test the health check: `GET /api/health`
3. Test login functionality

## 🔐 Environment Variables

```env
# Required
DATABASE_URL=postgresql://user:password@host:5432/dbname
JWT_SECRET=your_secure_jwt_secret_minimum_32_characters

# Optional
PORT=5000
NODE_ENV=production
```

## 📁 Project Structure

```
.
├── backend/
│   ├── src/
│   │   ├── server.js          # Main Express server
│   │   ├── middleware/
│   │   └── ...
│   ├── prisma/
│   │   ├── schema.prisma      # Database schema
│   │   └── seed.js            # Seed script
│   ├── package.json           # Backend dependencies
│   └── .env.example
├── frontend/
│   ├── src/
│   ├── package.json           # Frontend dependencies
│   └── vite.config.js
├── package.json               # Root orchestrator
└── build.js                   # Build orchestrator
```

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/login` - Student/Admin login
- `POST /api/auth/register` - Student registration
- `POST /api/auth/verify` - Email/Phone verification
- `GET /api/auth/captcha` - Get CAPTCHA challenge

### Schedules
- `GET /api/schedules` - Get all schedules
- `POST /api/schedules` - Create new schedule (Admin)
- `POST /api/schedules/override` - Override schedule (Admin)

### Admin
- `GET /api/students` - Get all students
- `GET /api/admin/metrics` - Get system metrics
- `GET /api/admin/logs` - Get notification logs
- `POST /api/broadcasts` - Send broadcast message

## 🛠️ Troubleshooting

### Database Connection Issues
- Verify DATABASE_URL is correct
- Check PostgreSQL is running
- Ensure firewall allows connections

### Build Failures
- Check Node.js version (16+)
- Clear node_modules: `rm -rf node_modules && npm install`
- Verify all environment variables are set

### Migration Errors
- Reset database: `npx prisma migrate reset`
- Check schema.prisma for syntax errors
- Ensure PostgreSQL user has proper permissions

## License and source attribution

The repository does not currently contain a `LICENSE` file, and GitHub does not identify a repository license. The previous README reference to an ISC license is therefore not supported by a license file in this repository. The applicable license and any third-party source obligations must be verified before reuse or redistribution. This documentation update does not create or change licensing terms.

## M.GH.AL Technology Ecosystem

Part of the M.GH.AL Technology Ecosystem. Developed and maintained by **Mohammed Ghaleb Alaosimi**.

- Website: https://mghalaosimi-web.vercel.app
- GitHub: https://github.com/mghalaosimi-web
- LinkedIn: https://www.linkedin.com/in/mohammed-alaosimi-038155443/
- ORCID: https://orcid.org/0009-0000-6007-3170
- Credly: https://www.credly.com/users/mohammed-ghaleb-al-aosimi

## 👥 Support

For issues or questions, please open a GitHub issue.
