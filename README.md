# Users List App

A React Native app that displays a list of users with search functionality, pagination, and offline caching capabilities.

## Features

### 📋 User Display

- Display users in a clean card layout with avatar, name, username, email, and address
- Real-time search filtering by name or username
- Responsive card design with consistent styling

### 🔍 Search & Filtering

- Instant search across user names and usernames
- Query-based filtering with optimized re-renders using `useCallback`
- Clear visual feedback while searching

### 📄 Pagination & Load More

- Dynamic page size calculation based on total users
- "Load More" button to progressively load additional users
- Smart pagination state management using Redux

### 💾 Offline Support & Caching

- Automatic caching of users data using AsyncStorage
- 10-minute cache validation - fetches fresh data if cache expires
- Offline banner indicator showing cached data status
- Fallback to cached data if network request fails

### ⚡ Loading States

- Skeleton loading animation for initial data fetch
- Shimmer effect using React Native Animated API
- Loading indicator on "Load More" button
- Error state with retry functionality

## Code Techniques

### State Management

- **Redux Toolkit** with async thunks for managing complex user states
- `createAsyncThunk` for handling API calls with pending/fulfilled/rejected states
- Slice pattern for organized reducer logic

### Performance Optimization

- `useCallback` hooks to memoize event handlers (search, load more, retry)
- Optimized list rendering with `renderItem` and `keyExtractor` memoization
- Efficient filtering algorithm to avoid unnecessary re-calculations

### Caching Strategy

- Dual-layer caching: in-memory state + persistent AsyncStorage
- Timestamp-based cache validation
- Graceful fallback to cached data on network errors

### UI/UX Patterns

- Skeleton loading screens for better perceived performance
- Shimmer animation using React Native's Animated API
- Conditional rendering for empty states, errors, and offline scenarios
- Safe area layout for proper notch/status bar handling

### API Integration

- Async data fetching from JSONPlaceholder API
- Error handling with graceful degradation
- Simulated load more delay (600ms) for realistic UX

## Getting Started

### Prerequisites

- Node.js and npm/yarn installed
- Expo CLI installed

### Installation

```bash
npm install
```

### Running the App

```bash
# Start the development server
npm start

# Run on Android
npm run android

# Run on iOS
npm run ios

# Run on Web
npm run web
```

## Project Structure

```
src/
├── components/        # Reusable UI components
│   ├── UserCard.jsx
│   ├── UserCardSkeleton.jsx
│   ├── SearchBar.jsx
│   └── ...
├── redux/            # Redux store and slices
│   ├── store.js
│   └── features/users/usersSlice.js
├── screens/          # Screen components
│   └── UserListScreen.jsx
└── styles/           # Centralized styling
    ├── colors.js
    └── globalStyles.js
```

## Technologies Used

- **React Native** - Cross-platform mobile framework
- **Expo** - React Native development platform
- **Redux Toolkit** - State management
- **React Redux** - Redux bindings for React
- **AsyncStorage** - Local data persistence
- **Feather Icons** - Icon library
