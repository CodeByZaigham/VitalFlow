# VitalFlow
VitalFlow is a full-stack blood donation &amp; inventory management platform which connects blood donors, recipients, and blood banks in real time. Built with a modular FastAPI backend and a React/TypeScript frontend. It implements JWT-based stateless authentication, role-based access control, Pydantic request handling, and a normalized MySQL database

A comprehensive blood donation management system with separate portals for customers (donors/receivers) and administrators.

## 🏗️ Project Structure

```
blood-donation-system/
├── backend/                    # FastAPI Backend (Python)
│   ├── app/
│   │   ├── api/
│   │   │   └── routes/        # API route handlers
│   │   ├── models/            # Database models
│   │   ├── schemas/           # Pydantic schemas
│   │   ├── core/              # Config & security
│   │   └── utils/             # Helper functions
│   ├── requirements.txt
│   ├── .env.example
│   ├── database_schema.sql    # MySQL schema
│   └── README.md
│
├── src/                        # React Frontend
│   ├── app/
│   │   ├── components/
│   │   │   ├── customer/     # Customer portal pages
│   │   │   ├── admin/        # Admin portal pages
│   │   │   └── ui/           # Reusable UI components
│   │   ├── contexts/         # React Context (state management)
│   │   ├── services/         # API service layer
│   │   ├── config/           # Configuration files
│   │   ├── types.ts          # TypeScript types
│   │   └── App.tsx           # Main app component
│   └── styles/               # CSS styles
└── README.md                  # This file
```

## 🚀 Features

### Customer Portal
- **Blood Request**: Submit blood requests with urgency levels
- **Available Donors**: Browse and filter available donors
- **Blood Inventory**: View current blood stock levels
- **Become a Donor**: Register as a blood donor
- **About**: Learn about blood compatibility and donation facts

### Admin Portal
- **Dashboard**: Overview of donations, donors, and inventory
- **Customer Requests**: Manage and approve/reject blood requests
- **Enrolled Donors**: View and manage registered donors
- **Record Donation**: Log new blood donations
- **Donation History**: View complete donation records with filters
- **Manage Users**: Delete customer accounts

### Key Validations
- ✅ Blood quantity validation before approval
- ✅ Auto inventory update on donation/approval
- ✅ Donor eligibility check (age ≥ 18, Fit status, 3-month gap)
- ✅ Search & filter across all modules
- ✅ Real-time data synchronization

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **UI Library**: Tailwind CSS + shadcn/ui components
- **Animations**: Motion (Framer Motion)
- **State Management**: React Context API
- **Notifications**: Sonner
- **Icons**: Lucide React
- **Build Tool**: Vite

### Backend
- **Framework**: FastAPI (Python)
- **Database**: MySQL
- **Authentication**: JWT
- **Password Hashing**: bcrypt
- **Validation**: Pydantic

## 📋 Prerequisites

### Frontend
- Node.js 18+ and npm/pnpm
- Modern web browser

### Backend
- Python 3.9+
- MySQL 8.0+
- pip (Python package manager)

## 🔧 Setup Instructions

### 1. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
pip install -r requirements.txt

# Create MySQL database
mysql -u root -p
CREATE DATABASE blood_donation_db;
exit

# Run the SQL schema
mysql -u root -p blood_donation_db < database_schema.sql

# Copy environment file
cp .env.example .env

# Edit .env with your database credentials
nano .env

# Run the server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The backend will be available at `http://localhost:8000`
API documentation: `http://localhost:8000/docs`

### 2. Frontend Setup

```bash
# Install dependencies (from root directory)
npm install
# or
pnpm install

# Update API URL (if needed)
# Edit src/app/config/api.config.ts and change BASE_URL

# Run development server
npm run dev
# or
pnpm dev
```

The frontend will be available at `http://localhost:5173`

## 🔐 Default Admin Credentials

After setting up the database and backend:

**Email**: admin@bloodbank.com  
**Password**: admin123

⚠️ **Important**: Change the admin password after first login in production!

## 📡 API Configuration

The frontend connects to the backend through the API service layer. To configure:

1. Open `src/app/config/api.config.ts`
2. Update `BASE_URL` to point to your backend:

```typescript
export const API_CONFIG = {
  BASE_URL: 'http://your-backend-url:8000/api',
  // ...
};
```

## 🗄️ Database Schema

### Tables
- **users**: User accounts (customers & admins)
- **donors**: Blood donor information
- **blood_requests**: Blood request submissions
- **donations**: Donation records
- **blood_inventory**: Current blood stock levels

See `backend/database_schema.sql` for complete schema.

## 🔄 Data Flow

1. **User Authentication**
   - Login → JWT token stored → API requests include token
   - Token validates on backend → Returns user data

2. **Blood Request Flow**
   - Customer submits request → Stored as "Pending"
   - Admin reviews → Approves/Rejects
   - If approved → Inventory decreases automatically

3. **Donation Flow**
   - Admin records donation → Validates donor eligibility
   - If valid → Donation saved + Inventory increases + Donor's last donation date updated

## 🎨 UI Features

- ✨ Smooth animations and transitions
- 📱 Fully responsive design
- 🎯 Intuitive navigation
- 🔔 Toast notifications for user feedback
- 🎨 Color-coded blood types
- 📊 Visual statistics and charts
- 🔍 Advanced search and filtering

## 📝 Development Notes

### Adding New Features

1. **Backend**: Add route → Create schema → Implement logic
2. **Frontend**: Create service function → Update context → Build UI

### API Service Pattern

All API calls go through the service layer (`src/app/services/`):

```typescript
// Example: services/donorService.ts
export const donorService = {
  async getAllDonors() {
    return await apiClient.get<Donor[]>('/donors');
  }
};
```

### Error Handling

- API errors are caught and displayed as toast notifications
- Loading states prevent multiple submissions
- Form validations on both frontend and backend

## 🚦 Testing

### Backend Testing
```bash
# Add pytest to requirements.txt
pip install pytest pytest-asyncio

# Run tests
pytest
```

### Frontend Testing
```bash
# Add testing libraries
npm install -D @testing-library/react @testing-library/jest-dom

# Run tests
npm test
```

## 📦 Production Deployment

### Backend
```bash
# Use gunicorn with uvicorn workers
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

### Frontend
```bash
# Build for production
npm run build

# Output will be in dist/ directory
# Deploy to any static hosting service (Vercel, Netlify, etc.)
```

## 🤝 Contributing

1. Create a new branch
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 👥 Support

For questions or issues, please create an issue in the repository.

---

**Built with ❤️ for saving lives through blood donation**
