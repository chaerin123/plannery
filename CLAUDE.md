# CLAUDE.md — Plannery

This file provides context for AI assistants working on this codebase.

---

## Project Overview

**Plannery** is a React Native mobile planner application built with Expo. It supports day/week/month calendar views, plan management with group categorization, user authentication flow, and local state persistence via AsyncStorage. The app is currently in MVP stage with no backend implementation.

---

## Tech Stack

| Category | Technology |
|---|---|
| Framework | React Native 0.81.5 + Expo ~54.0.30 |
| Language | TypeScript ~5.9.2 (strict mode) |
| Navigation | React Navigation 7 (native-stack + bottom-tabs) |
| State | React Context API |
| Persistence | @react-native-async-storage/async-storage |
| UI | Expo Blur, Expo Linear Gradient, Expo Vector Icons (Ionicons) |
| Web support | react-native-web 0.21 |

---

## Repository Structure

```
plannery/
├── App.tsx                    # Root component; wraps providers + NavigationContainer
├── index.ts                   # App entry point; registers root component with Expo
├── app.json                   # Expo config (name, icons, orientation, platforms)
├── tsconfig.json              # Extends expo/tsconfig.base; strict: true
├── package.json
│
├── navigation/
│   ├── AppNavigator.tsx       # Root navigator; switches Auth ↔ Main based on isLoggedIn
│   ├── AuthStack.tsx          # Stack: Login → Signup
│   └── MainTab.tsx            # Bottom tabs: Home, Plan, MyPage + nested screens
│
├── contexts/
│   ├── AuthContext.tsx        # isLoggedIn, login(), logout()
│   ├── PlanContext.tsx        # plans[], groups[], CRUD + toggle operations
│   └── ProfileContext.tsx     # nickname, studyGoals[]
│
├── screens/
│   ├── HomeScreen.tsx         # Dashboard; day/week/month calendar views
│   ├── PlanCreateScreen.tsx   # Create/edit plan items
│   ├── PlanScreen.tsx         # Plan achievement statistics
│   ├── MyPageScreen.tsx       # User profile and settings
│   ├── LoginScreen.tsx        # Onboarding carousel + login
│   ├── SignupScreen.tsx       # Signup flow
│   ├── StudyGoalSelectScreen.tsx
│   ├── ProfileEditScreen.tsx
│   └── NicknameEditScreen.tsx
│
├── components/                # Reusable UI components (26 files)
│   ├── PlanCard.tsx           # Plan item card
│   ├── DayCalendar.tsx        # Daily calendar view
│   ├── WeekCalendar.tsx       # Weekly calendar view
│   ├── GroupListScreen.tsx    # Group management
│   ├── TimePickerWheel.tsx    # Custom time picker wheel
│   ├── *BottomSheet.tsx       # Modal bottom sheets (color, time, alarm, group, etc.)
│   └── ...
│
├── types/
│   ├── navigation.ts          # Typed param lists for all navigators
│   └── group.ts               # Group interface + GROUP_COLORS constant
│
├── utils/
│   ├── dateFormatter.ts       # Date formatting helpers (day/week/month strings)
│   └── timeFormatter.ts       # Time formatting helpers (HH:MM, ranges, 12/24h)
│
├── src/constants/
│   ├── colors.ts              # Design system color palette
│   ├── typography.ts          # Font sizes, weights, line heights
│   └── spacing.ts             # 4px-grid spacing scale
│
├── assets/                    # Images and icons (PNG)
└── api/                       # Empty; reserved for future backend API
```

---

## Core Data Models

### PlanItem (`contexts/PlanContext.tsx`)

```typescript
interface PlanItem {
  id: string;             // Date.now().toString()
  title: string;
  time: string;           // "HH:MM" formatted string
  status: 'TODO' | 'DONE';
  colorBar: string;       // Hex color code for visual indicator
  type: 'DAY' | 'WEEK' | 'MONTH';
  date: string;           // "YYYY-MM-DD"
  groupId: string | null; // References Group.id or null
  isImportant: boolean;
}
```

### Group (`types/group.ts`)

```typescript
interface Group {
  id: string;    // Date.now().toString()
  name: string;
  color: string; // Hex color code, must be from GROUP_COLORS
}
```

`GROUP_COLORS` is a constant array of 20 predefined hex color strings defined in `types/group.ts`.

---

## Navigation Architecture

```
RootStackParamList
├── AuthStack (when !isLoggedIn)
│   ├── Login
│   └── Signup
└── MainTab (when isLoggedIn)
    ├── Home      — params: { selectedDate?, viewMode?, selectedGroupId? }
    ├── Plan
    ├── MyPage
    ├── PlanCreate — params: { type?, selectedGroupId?, planId? }
    ├── GroupList
    ├── ProfileEdit
    ├── NicknameEdit
    └── StudyGoalSelect
```

All navigation param types are defined in `types/navigation.ts`. Always use typed navigation hooks:

```typescript
import { useNavigation } from '@react-navigation/native';
import { NativeStackNavigationProp } from '@react-navigation/native-stack';
import { MainTabParamList } from '../types/navigation';

const navigation = useNavigation<NativeStackNavigationProp<MainTabParamList>>();
```

---

## State Management

All global state is managed with React Context. Contexts wrap the app in `App.tsx` in this order (outermost first):

1. `AuthProvider` — authentication state
2. `PlanProvider` — plans and groups
3. `ProfileProvider` — user profile

**Consuming contexts:**

```typescript
import { usePlan } from '../contexts/PlanContext';
const { plans, addPlan, updatePlan, deletePlan, togglePlanStatus } = usePlan();

import { useAuth } from '../contexts/AuthContext';
const { isLoggedIn, login, logout } = useAuth();

import { useProfile } from '../contexts/ProfileContext';
const { nickname, studyGoals } = useProfile();
```

IDs are generated via `Date.now().toString()`. There is no UUID library in use.

---

## Design System

Import constants from `src/constants/` — never hardcode colors, font sizes, or spacing.

### Colors (`src/constants/colors.ts`)

```typescript
import { colors } from '../src/constants/colors';

colors.main.main      // '#8D8DF5' — primary purple
colors.main.main2     // '#D8AEE3' — secondary lavender
colors.main.sub1      // '#E6E6FA' — light purple tint
colors.main.sub2      // '#F0E8FF' — lightest purple tint
colors.grayscale.white
colors.grayscale.gray50 … gray900
```

### Typography (`src/constants/typography.ts`)

Font: **Pretendard**. Text styles include `h1`–`h4` (28px–18px), `bodyLarge`/`bodyMedium`/`bodySmall` (16px–12px), and `caption` (10px). Font weights: `bold` (700), `semibold` (600), `medium` (500), `regular` (400).

### Spacing (`src/constants/spacing.ts`)

4px base grid: `xs`(4), `sm`(8), `md`(12), `base`(16), `lg`(20), `xl`(24), `2xl`(32), `3xl`(40), `4xl`(48), `5xl`(64).

---

## Utility Functions

### `utils/dateFormatter.ts`

```typescript
formatDayDate(date: Date): string     // "2025.06.22 (화)"
formatWeekDate(date: Date): string    // "2025.06.22 (일) ~ 2025.06.28 (토)"
formatMonthDate(date: Date): string   // "2025년 6월"
```

Also exports week start/end and month calculation helpers.

### `utils/timeFormatter.ts`

```typescript
formatTime(h: number, m: number): string           // "09:30"
formatTimeRange(start: string, end: string): string // "09:30 ~ 10:30"
```

Also exports 12/24h conversion and time array generators (used by picker wheels).

---

## Development Commands

```bash
# Install dependencies
npm install

# Start Expo dev server (choose platform interactively)
npm start

# Platform-specific
npm run android   # Start on Android emulator/device
npm run ios       # Start on iOS simulator/device
npm run web       # Start in browser
```

There is no build step separate from Expo's bundler. No linting or testing scripts are configured yet.

---

## Conventions and Patterns

### File naming
- Screens: `PascalCase` ending in `Screen.tsx` — e.g., `HomeScreen.tsx`
- Components: `PascalCase` ending in component role — e.g., `PlanCard.tsx`, `GroupCreateBottomSheet.tsx`
- Contexts: `PascalCase` ending in `Context.tsx`
- Navigators: `PascalCase` — `AppNavigator.tsx`, `AuthStack.tsx`, `MainTab.tsx`
- Types: `camelCase` — `navigation.ts`, `group.ts`
- Utils: `camelCase` — `dateFormatter.ts`, `timeFormatter.ts`
- Constants: `camelCase` — `colors.ts`, `typography.ts`, `spacing.ts`

### Component structure
- Functional components using `export default function ComponentName()`
- Props typed inline or as a local `interface Props`
- Styles defined at the bottom of the file using `StyleSheet.create({})`
- No class components

### TypeScript
- Strict mode is enabled (`tsconfig.json` extends `expo/tsconfig.base`)
- All context types, navigation param lists, and data models are explicitly typed
- Use `Omit<T, 'id'>` for creation payloads (e.g., `addPlan` takes `Omit<PlanItem, 'id'>`)

### Bottom sheets / modals
Modal UI is consistently implemented as bottom sheet components (files ending in `BottomSheet.tsx`). They receive `visible`, `onClose`, and relevant data/callback props.

### No backend yet
- The `api/` directory is empty
- All data lives in React Context (in-memory, reset on app restart)
- AsyncStorage is imported as a dependency but integration may be partial

---

## What Does Not Exist Yet

- No test framework (no Jest, no Vitest, no test files)
- No linting configuration (no ESLint config file)
- No backend or API layer (`api/` is empty)
- No `.env` file (no environment variables in use)
- No CI/CD configuration

When adding any of the above, follow Expo community conventions and update this file.

---

## Key Files Quick Reference

| Purpose | File |
|---|---|
| App entry | `index.ts` |
| Root component + providers | `App.tsx` |
| Auth/main routing | `navigation/AppNavigator.tsx` |
| Navigation types | `types/navigation.ts` |
| Plan data + CRUD | `contexts/PlanContext.tsx` |
| Auth state | `contexts/AuthContext.tsx` |
| Profile state | `contexts/ProfileContext.tsx` |
| Group types + colors | `types/group.ts` |
| Color palette | `src/constants/colors.ts` |
| Typography | `src/constants/typography.ts` |
| Spacing | `src/constants/spacing.ts` |
| Date helpers | `utils/dateFormatter.ts` |
| Time helpers | `utils/timeFormatter.ts` |
