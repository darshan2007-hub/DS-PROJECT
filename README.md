# Travel Dreamboard - Data Science Project

An interactive web application for tracking dream destinations, analyzing travel preferences, and visualizing travel data using data science techniques.

## 🌟 Features

### Data Collection & Management
- Add destinations with comprehensive details:
  - Country, City, Continent
  - Budget, Priority (High/Medium/Low)
  - Travel Type (Leisure, Adventure, Cultural, etc.)
  - Estimated Days, Best Season
- Persistent storage using localStorage
- Delete destinations easily

### Data Analysis & Visualizations
- **Key Metrics Dashboard:**
  - Total destinations count
  - Total budget across all destinations
  - Average budget per destination
  - Total estimated travel days

- **Interactive Charts:**
  - Pie Chart: Destinations distribution by continent
  - Bar Chart: Budget allocation by continent
  - Bar Chart: Travel type distribution
  - Radar Chart: Priority analysis (High/Medium/Low)

### User Experience
- Clean, modern UI with gradient background
- Responsive design (works on mobile & desktop)
- Color-coded priority tags
- Interactive hover effects
- Tab-based navigation

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm start
   ```

3. **Open in Browser**
   The app will automatically open at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## 📁 Project Structure

```
travel-dreamboard/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Dashboard.jsx      # Analytics dashboard
│   │   ├── DestinationForm.jsx # Form to add destinations
│   │   ├── DestinationList.jsx # List of all destinations
│   │   ├── StatCards.jsx       # Key metrics cards
│   │   └── Charts.jsx          # Data visualizations
│   ├── utils/
│   │   └── storage.js          # localStorage utilities
│   ├── App.jsx                 # Main app component
│   ├── App.css                 # App styles
│   ├── index.js                # Entry point
│   └── index.css               # Global styles
├── package.json
├── tailwind.config.js
└── README.md
```

## 🛠️ Technologies Used

- **React** - UI framework
- **Recharts** - Data visualization library
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library
- **localStorage** - Data persistence

## 📊 Data Science Elements

This project demonstrates:
- **Data Collection**: Form-based input with validation
- **Data Storage**: Persistent local storage
- **Statistical Aggregation**: Sum, average, count operations
- **Data Grouping**: Categorization by continent, type, priority
- **Visual Analytics**: Multiple chart types for data insights
- **Real-time Updates**: Dynamic chart updates as data changes

## 🎨 Features in Detail

### Add Destination Tab
- Comprehensive form with all destination details
- Input validation
- Automatic form reset after submission

### My Destinations Tab
- View all saved destinations
- Color-coded priority badges
- Quick delete functionality
- Responsive card layout

### Analytics Tab
- Real-time statistics cards
- Multiple chart visualizations
- Interactive tooltips and legends
- Responsive chart layouts

## 💾 Data Persistence

All destination data is stored in the browser's localStorage, so your data persists between sessions. Data is automatically saved when you add or delete destinations.

## 🎯 Use Cases

- Personal travel planning
- Budget tracking for multiple destinations
- Analyzing travel preferences
- Visualizing travel data patterns
- Educational data science project

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this project and add your own features!

---

**Built with ❤️ for travel enthusiasts and data science learners**

