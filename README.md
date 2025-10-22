# Employee Management Hub 🏢

A modern, responsive employee management dashboard built with React, featuring a beautiful purple & teal gradient theme.

## ✨ Features

- **Employee Dashboard** - View all employees in an elegant card layout
- **External API Integration** - Fetches data from JSONPlaceholder API
- **Employee Form** - Add/Edit employees with validation
- **Responsive Design** - Works on all screen sizes
- **Modern UI** - Custom purple-teal gradient theme
- **CRUD Operations** - Create, Read, Update, Delete employees
- **Real-time Updates** - Instant feedback and state management

## 🚀 Quick Start

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. **Extract the project files**
2. **Open terminal in project directory**
3. **Install dependencies:**
   ```bash
   npm install
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```

5. **Open your browser and visit:** `http://localhost:5173`

## 📁 Project Structure

```
employee-management-hub/
├── src/
│   ├── components/
│   │   ├── Dashboard.jsx     # Main dashboard with employee cards
│   │   ├── EmployeeForm.jsx  # Add/Edit employee form
│   │   └── Navbar.jsx        # Navigation component
│   ├── styles/
│   │   └── custom.css        # Custom styling and theme
│   ├── App.jsx               # Main app component with routing
│   └── main.jsx              # App entry point
├── index.html                # HTML template
├── package.json              # Dependencies and scripts
└── vite.config.js           # Vite configuration
```

## 🎨 Design Features

- **Custom Color Scheme:** Purple & Teal gradients
- **Modern Cards:** Rounded corners with hover animations
- **Professional Layout:** Clean, spacious design
- **Icon Integration:** Bootstrap Icons throughout
- **Responsive Grid:** Works on mobile, tablet, and desktop

## �️ Technologies Used

- **React 18** - Modern JavaScript library
- **React Router** - Client-side routing
- **Bootstrap 5** - Responsive CSS framework
- **Vite** - Fast development build tool
- **Bootstrap Icons** - Icon library

## � Assignment Requirements Met

✅ Employee Dashboard with Navbar (Home and Employee Form links)  
✅ External API integration (https://jsonplaceholder.typicode.com/users)  
✅ Display data in card view with ID, name, and email  
✅ Employee form with Name, Designation, Location, and Salary fields  
✅ Proper routing between Dashboard and Form  
✅ CSS library implementation (Bootstrap + Custom CSS)  

## 🎯 Additional Features

- Form validation with real-time feedback
- Edit functionality for all employees
- Delete functionality for custom employees
- Loading states and error handling
- Success notifications
- Professional animations and transitions

## � Build for Production

```bash
npm run build
```

The build files will be in the `dist/` directory.

## 📞 Support

If you encounter any issues:
1. Make sure Node.js is installed
2. Try deleting `node_modules` and run `npm install` again
3. Check that all dependencies are installed correctly

---

**Note:** This project requires an internet connection for the external API and Bootstrap Icons CDN.