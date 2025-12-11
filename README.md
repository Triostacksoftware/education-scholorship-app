# Education Scholarship App

A modern, multi-role mobile application built with React Native and Expo for managing education scholarships.

## Features

- **Multi-Role Authentication**: Support for Students, Parents, Teachers, and Vendors
- **Modern UI/UX**: Clean, minimal design inspired by Duolingo, Google, Figma, and Apple design guidelines
- **Complete Auth Flow**: Splash screen, Welcome, Login, Signup, OTP verification, and Password Reset
- **Form Validation**: Real-time validation using Formik and Yup
- **Smooth Animations**: Fade-in, slide-up, and scaling animations
- **Responsive Design**: Support for various screen sizes and safe areas

## Tech Stack

- **Framework**: React Native + Expo
- **Navigation**: React Navigation v7
- **Forms**: Formik + Yup
- **Icons**: Phosphor Icons
- **Styling**: StyleSheet (React Native)
- **Date Picker**: @react-native-community/datetimepicker

## Project Structure

```
mobile-app/
├── src/
│   ├── components/      # Reusable UI components
│   ├── screens/         # Screen components
│   ├── navigation/      # Navigation configuration
│   ├── services/        # API services
│   ├── utils/           # Helper functions
│   ├── constants/       # App constants
│   └── assets/          # Images, fonts, etc.
├── App.js
├── app.json
└── package.json
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI
- Expo Go app on your mobile device

### Installation

1. Navigate to the mobile-app directory:
```bash
cd mobile-app
```

2. Install dependencies:
```bash
npm install
```

3. Start the Expo development server:
```bash
npm start
```

4. Scan the QR code with Expo Go app (Android) or Camera app (iOS)

## Available Scripts

- `npm start` - Start Expo development server
- `npm start:clear` - Start with cleared cache
- `npm start:lan` - Start on LAN network
- `npm android` - Start Android emulator
- `npm ios` - Start iOS simulator

## Screens

1. **Splash Screen** - App logo with fade-in animation
2. **Welcome Screen** - Role selection with hero illustration
3. **Login Screen** - Email/Phone and password authentication
4. **Signup Screen** - Multi-step form based on selected role
5. **OTP Screen** - 4-digit code verification
6. **Forgot Password Screen** - Password reset flow

## Components

- **InputField** - Custom input with floating labels
- **PrimaryButton** - Gradient button with loading states
- **RoleCard** - Role selection card component
- **OtpInput** - OTP input with auto-focus
- **PageHeader** - Header with back button and title

## License

This project is private and proprietary.

