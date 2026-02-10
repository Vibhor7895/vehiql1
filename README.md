# 🚗 Vehiql - AI Car Marketplace

A modern, full-stack car marketplace platform powered by AI that enables users to search, browse, save, and book test drives for cars. The platform features advanced AI-powered image search using Google Gemini, comprehensive admin dashboard, and real-time dealership management.

![Vehiql](https://github.com/user-attachments/assets/dee04576-f30e-4ab8-af7d-f4633621379c)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [Key Features Explained](#key-features-explained)
- [Admin Panel](#admin-panel)
- [API Actions](#api-actions)

## ✨ Features

### User Features
- 🔍 **AI-Powered Search**: Search cars using natural language or upload images for visual search powered by Google Gemini
- 🚘 **Advanced Filtering**: Filter cars by make, model, body type, price range, year, mileage, and more
- ❤️ **Save Favorite Cars**: Bookmark cars for later viewing
- 📅 **Test Drive Booking**: Schedule test drives with availability checking
- 💰 **EMI Calculator**: Calculate monthly payments with customizable down payment and interest rates
- 🎨 **Modern UI/UX**: Responsive design with dark mode support using Shadcn UI
- 🔐 **Authentication**: Secure user authentication with Clerk
- 📱 **Mobile Responsive**: Fully optimized for mobile, tablet, and desktop devices

### Admin Features
- 📊 **Dashboard**: Comprehensive overview with statistics and charts
- 🚗 **Car Management**: Full CRUD operations for vehicle listings
- 🖼️ **Image Upload**: Multi-image upload with Supabase storage integration
- 📅 **Test Drive Management**: View and manage all test drive bookings
- ⚙️ **Dealership Settings**: Configure dealership information and working hours
- 👥 **User Role Management**: Admin and user role separation

### Security & Performance
- 🛡️ **Rate Limiting**: ArcJet integration for API rate limiting and protection
- ⚡ **Optimized Performance**: Built with Next.js 15 with Turbopack
- 🗄️ **Database Optimization**: Prisma ORM with indexed queries for fast data retrieval

## 🛠️ Tech Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **React 19** - UI library
- **Tailwind CSS** - Utility-first CSS framework
- **Shadcn UI** - Re-usable component library
- **Lucide React** - Icon library
- **React Hook Form** - Form management
- **Zod** - Schema validation

### Backend & Database
- **PostgreSQL** - Primary database
- **Prisma** - Next-generation ORM
- **Supabase** - Backend as a Service (BaaS) for file storage

### Authentication & Security
- **Clerk** - Authentication and user management
- **ArcJet** - Rate limiting and bot protection

### AI & Machine Learning
- **Google Gemini AI** - Image recognition and natural language processing

### Additional Tools
- **React Dropzone** - File upload handling
- **Date-fns** - Date manipulation
- **Sonner** - Toast notifications
- **UUID** - Unique identifier generation

## 📦 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v18 or higher)
- **npm** or **yarn** or **pnpm**
- **PostgreSQL** database
- **Supabase** account
- **Clerk** account
- **Google Cloud** account (for Gemini API)
- **ArcJet** account

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-car-marketplace-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory and add the required environment variables (see [Environment Variables](#environment-variables) section below)

4. **Set up the database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   
   Navigate to `http://localhost:3000`

## 🔐 Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Database Configuration (Supabase PostgreSQL)
DATABASE_URL="postgresql://..."
DIRECT_URL="postgresql://..."

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# Google Gemini AI
GEMINI_API_KEY=...

# ArcJet (Rate Limiting & Security)
ARCJET_KEY=...

# Supabase (Optional - if using Supabase Storage)
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

### How to Obtain API Keys

**Database (Supabase):**
1. Create a project at [supabase.com](https://supabase.com)
2. Go to Project Settings → Database
3. Copy the Connection String for `DATABASE_URL`
4. Copy the Direct Connection String for `DIRECT_URL`

**Clerk:**
1. Create an application at [clerk.com](https://clerk.com)
2. Go to API Keys
3. Copy the Publishable Key and Secret Key

**Google Gemini:**
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create or select a project
3. Generate an API key

**ArcJet:**
1. Sign up at [arcjet.com](https://arcjet.com)
2. Create a new site
3. Copy the site key

## 🗄️ Database Setup

The application uses PostgreSQL with Prisma ORM. The database schema includes:

- **User**: User accounts with roles (USER/ADMIN)
- **Car**: Vehicle listings with details, images, and status
- **UserSavedCar**: Saved cars functionality
- **TestDriveBooking**: Test drive appointments
- **DealershipInfo**: Dealership configuration
- **WorkingHour**: Business hours management

### Database Commands

```bash
# Generate Prisma Client
npx prisma generate

# Push schema to database
npx prisma db push

# Open Prisma Studio (Database GUI)
npx prisma studio

# Create a migration
npx prisma migrate dev --name migration_name

# Reset database (⚠️ Development only!)
npx prisma migrate reset
```

## 🏃 Running the Application

### Development Mode
```bash
npm run dev
# Runs with Turbopack for faster development
```

### Production Build
```bash
npm run build
npm start
```

### Linting
```bash
npm run lint
```

## 📁 Project Structure

```
ai-car-marketplace/
├── actions/              # Server actions
│   ├── admin.js         # Admin operations
│   ├── car-listing.js   # Car CRUD operations
│   ├── cars.js          # Car filtering & search
│   ├── home.js          # Homepage data & AI search
│   ├── settings.js      # Dealership settings
│   └── test-drive.js    # Test drive bookings
├── app/                 # Next.js App Router
│   ├── (admin)/        # Admin panel routes
│   ├── (auth)/         # Authentication routes
│   ├── (main)/         # Main application routes
│   ├── waitlist/       # Waitlist page
│   ├── globals.css     # Global styles
│   ├── layout.js       # Root layout
│   └── page.js         # Homepage
├── components/          # Reusable components
│   ├── ui/             # Shadcn UI components
│   ├── car-card.jsx    # Car display card
│   ├── header.jsx      # Navigation header
│   └── home-search.jsx # AI search component
├── hooks/               # Custom React hooks
│   └── use-fetch.js    # Async data fetching hook
├── lib/                 # Utility libraries
│   ├── arcjet.js       # Rate limiting config
│   ├── checkUser.js    # User verification
│   ├── data.js         # Static data (makes, body types)
│   ├── helpers.js      # Helper functions
│   ├── prisma.js       # Prisma client instance
│   ├── supabase.js     # Supabase client
│   └── utils.js        # Utility functions
├── prisma/              # Database
│   ├── schema.prisma   # Database schema
│   └── migrations/     # Migration history
└── public/              # Static assets
    ├── body/           # Body type images
    └── make/           # Car brand logos
```

## 🎯 Key Features Explained

### 1. AI-Powered Image Search

The platform uses Google Gemini Vision AI to analyze uploaded car images and extract:
- Car make/brand
- Body type (sedan, SUV, truck, etc.)
- Color
- Other visual attributes

Users can simply upload a photo of a car they like, and the AI will find similar vehicles in the inventory.

### 2. Advanced Car Filtering

Multi-parameter filtering system:
- **Make & Model**: Filter by manufacturer and specific model
- **Price Range**: Min/max price with slider
- **Year Range**: Filter by manufacturing year
- **Mileage**: Maximum mileage filter
- **Body Type**: Sedan, SUV, Coupe, Hatchback, Truck, Convertible, Wagon
- **Fuel Type**: Petrol, Diesel, Electric, Hybrid
- **Transmission**: Automatic, Manual
- **Color**: Multiple color options
- **Seats**: Number of seats
- **Status**: Available, Sold, Reserved

### 3. Test Drive Booking System

Smart booking system with:
- **Availability Checking**: Prevents double bookings
- **Time Slot Management**: 30-minute to multi-hour slots
- **Dealership Hours Integration**: Only shows available times based on business hours
- **Status Tracking**: Pending, Confirmed, Completed, Cancelled, No-Show
- **User Notifications**: Email/SMS notifications (can be integrated)

### 4. EMI Calculator

Built-in financial calculator:
- Adjustable down payment
- Customizable interest rate
- Flexible loan tenure (1-7 years)
- Real-time monthly payment calculation
- Total payment breakdown

### 5. Dealership Management

Comprehensive dealership configuration:
- Business information (name, address, phone, email)
- Working hours for each day of the week
- Open/closed status management
- Holiday scheduling

## 🔑 Admin Panel

Access the admin panel at `/admin` (requires admin role)

### Dashboard (`/admin`)
- Total cars count
- Available cars
- Test drive bookings statistics
- Recent activity

### Car Management (`/admin/cars`)
- View all cars in a table format
- Create new car listings
- Edit existing cars
- Delete cars
- Bulk operations
- Image management with Supabase

### Test Drive Management (`/admin/test-drives`)
- View all test drive bookings
- Filter by status
- Update booking status
- View customer details
- Cancel/confirm bookings

### Settings (`/admin/settings`)
- Update dealership information
- Configure working hours
- Set business policies
- Manage notifications

## 📡 API Actions

The application uses Next.js Server Actions for backend operations:

### Home Actions (`actions/home.js`)
- `getFeaturedCars()` - Fetch featured vehicles
- `processImageSearch(formData)` - AI image analysis

### Car Actions (`actions/cars.js`)
- `getCars(searchParams)` - Get filtered cars
- `getCarById(id)` - Get single car details
- `toggleSaveCar(carId)` - Save/unsave car
- `getSavedCars()` - Get user's saved cars

### Admin Actions (`actions/admin.js`)
- `getDashboardStats()` - Get admin statistics
- `getAllTestDriveBookings()` - Fetch all bookings
- `updateBookingStatus(id, status)` - Update booking

### Car Listing Actions (`actions/car-listing.js`)
- `createCar(data)` - Create new car listing
- `updateCar(id, data)` - Update car details
- `deleteCar(id)` - Delete car listing
- `uploadCarImages(files)` - Upload to Supabase

### Test Drive Actions (`actions/test-drive.js`)
- `bookTestDrive(data)` - Create booking
- `getUserTestDrives()` - Get user bookings
- `checkAvailability(carId, date, time)` - Check slot

### Settings Actions (`actions/settings.js`)
- `getDealershipInfo()` - Get dealership config
- `updateDealershipInfo(data)` - Update settings
- `updateWorkingHours(data)` - Set business hours

## 🔒 Security Features

- **Rate Limiting**: 10 requests per hour for image search (via ArcJet)
- **Authentication**: Protected routes with Clerk middleware
- **Role-Based Access**: Admin-only routes and actions
- **Input Validation**: Zod schema validation on all forms
- **SQL Injection Prevention**: Prisma ORM parameterized queries
- **XSS Protection**: React automatic escaping
- **CSRF Protection**: Built-in Next.js protection

## 🎨 UI/UX Features

- **Dark Mode Support**: System-based theme detection
- **Responsive Design**: Mobile-first approach
- **Loading States**: Skeleton screens and spinners
- **Error Handling**: Toast notifications for user feedback
- **Optimistic Updates**: Instant UI feedback
- **Accessibility**: ARIA labels and keyboard navigation

## 📱 Routes

### Public Routes
- `/` - Homepage
- `/cars` - Browse all cars
- `/cars/[id]` - Car details page
- `/sign-in` - Sign in page
- `/sign-up` - Sign up page

### Protected Routes (Requires Authentication)
- `/saved-cars` - User's saved cars
- `/reservations` - User's bookings
- `/test-drive/[id]` - Book test drive

### Admin Routes (Requires Admin Role)
- `/admin` - Dashboard
- `/admin/cars` - Car management
- `/admin/cars/create` - Add new car
- `/admin/test-drives` - Booking management
- `/admin/settings` - Dealership settings

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Prisma](https://www.prisma.io/)
- [Clerk](https://clerk.com/)
- [Supabase](https://supabase.com/)
- [Shadcn UI](https://ui.shadcn.com/)
- [Google Gemini AI](https://deepmind.google/technologies/gemini/)
- [ArcJet](https://arcjet.com/)

## 📞 Support

For support, please open an issue in the GitHub repository or contact the development team.

---

**Built with ❤️ using Next.js and modern web technologies**
