# Habit Tracker

A beautiful and functional React-based habit tracker with progress visualization and data persistence.

## Features

- ✅ **Add/Remove Habits**: Easily manage your daily habits
- ✅ **Daily Completion Tracking**: Check off habits as you complete them each day
- ✅ **Progress Visualization**: Beautiful charts showing your progress over time
- ✅ **Data Persistence**: Your habits and progress are saved locally
- ✅ **Responsive Design**: Works great on desktop and mobile devices
- ✅ **Real-time Statistics**: See your completion rate and daily progress

## Technologies Used

- **React 18** - Modern React with hooks
- **Recharts** - Beautiful and responsive charts
- **Webpack** - Module bundling
- **Babel** - JavaScript transpilation
- **CSS3** - Modern styling with animations

## Installation

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start the development server**:
   ```bash
   npm start
   ```

3. **Open your browser** and navigate to `http://localhost:3000`

## Available Scripts

- `npm start` - Start development server
- `npm run build` - Build for production
- `npm run dev` - Start development server and open browser

## How to Use

1. **Add Habits**: Type a habit name in the input field and click "Add Habit"
2. **Track Progress**: Check the checkbox next to each habit when you complete it
3. **View Statistics**: See your daily completion rate and progress over the last 7 days
4. **Visualize Data**: Use the interactive charts to understand your habit patterns
5. **Persistent Storage**: Your data is automatically saved and will persist between sessions

## Features in Detail

### State Management
- Uses React's `useState` hook to manage habits and their completion status
- Tracks completion dates for each habit
- Real-time progress calculation

### Progress Tracking
- Daily completion rate calculation (completed habits / total habits)
- 7-day progress visualization with bar charts
- Pie chart showing today's completion breakdown

### Data Persistence
- Uses `localStorage` to save habits and completion data
- Data persists between browser sessions
- Automatic save on every change

### Visualizations
- **Progress Bar**: Shows today's completion percentage
- **Bar Chart**: 7-day progress history
- **Pie Chart**: Today's habit breakdown
- **Statistics**: Real-time completion metrics

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## License

MIT License - feel free to use this project for personal or commercial purposes.
