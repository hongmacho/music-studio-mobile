# Music Studio Mobile - Technical Architecture & Roadmap

**Project**: music-studio-mobile  
**Stack**: React Native + Expo SDK 53 + TypeScript + expo-sqlite + React Navigation 6 + Zustand  
**Document Version**: 1.0  
**Last Updated**: 2026-06-03  

---

## 1. Technical Architecture Overview

### 1.1 Layered Architecture

```
┌─────────────────────────────────────────┐
│     Presentation (Screens + UI)         │
│  Teacher App | Parent App               │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  State Management (Zustand Stores)      │
│  authStore, lessonStore, paymentStore   │
│  progressStore, notificationStore,      │
│  syncStore                              │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  Business Logic (Services)              │
│  AuthService, LessonService,            │
│  PaymentService, ProgressService,       │
│  NotificationService, SyncService       │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  Data Layer (Database + Sync)           │
│  SQLite (expo-sqlite v2)                │
│  Repositories, Query Builder            │
│  Offline Queue, Sync Manager            │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  Native Services                        │
│  expo-notifications, expo-file-system   │
│  AsyncStorage, netinfo                  │
└─────────────────────────────────────────┘
```

---

## 2. Directory Structure

```
music-studio-mobile/
├── app/                           # Expo Router screens
│   ├── (auth)/                    # Auth flows
│   │   ├── signup.tsx
│   │   ├── login.tsx
│   │   ├── invite.tsx
│   │   └── role-selector.tsx
│   ├── teacher/                   # Teacher app (5 tabs)
│   │   ├── _layout.tsx            # Bottom tab navigator
│   │   ├── (home)/
│   │   │   ├── index.tsx          # Dashboard
│   │   │   ├── today.tsx
│   │   │   └── quick-add.tsx
│   │   ├── (lessons)/
│   │   │   ├── index.tsx          # Calendar view
│   │   │   ├── [id].tsx           # Lesson detail
│   │   │   ├── create.tsx
│   │   │   └── recurring-setup.tsx
│   │   ├── (students)/
│   │   │   ├── index.tsx
│   │   │   ├── [id].tsx
│   │   │   └── create.tsx
│   │   ├── (payments)/
│   │   │   ├── index.tsx          # Ledger
│   │   │   ├── create.tsx         # Log payment
│   │   │   ├── summary.tsx
│   │   │   └── export.tsx
│   │   ├── (progress)/
│   │   │   ├── index.tsx
│   │   │   ├── [studentId].tsx
│   │   │   └── edit/[itemId].tsx
│   │   └── (settings)/
│   │       ├── index.tsx
│   │       ├── profile.tsx
│   │       ├── notifications.tsx
│   │       ├── language.tsx
│   │       └── about.tsx
│   ├── parent/                    # Parent app (5 tabs)
│   │   ├── _layout.tsx
│   │   ├── (home)/
│   │   ├── (calendar)/
│   │   ├── (progress)/
│   │   ├── (payments)/
│   │   └── (settings)/
│   └── _layout.tsx                # Root navigator
│
├── components/
│   ├── common/                    # Shared UI (Header, Button, Card, etc.)
│   ├── form/                      # Form inputs
│   ├── lesson/                    # Lesson components
│   ├── payment/                   # Payment components
│   ├── progress/                  # Progress components
│   ├── notification/              # Notification components
│   ├── auth/                      # Auth UI components
│   └── layout/                    # Layout wrappers
│
├── lib/
│   ├── db/
│   │   ├── index.ts               # DB initialization
│   │   ├── schema.ts              # CREATE TABLE statements
│   │   ├── migrations/
│   │   ├── repository.ts          # Base repository
│   │   ├── repositories/          # Entity repositories
│   │   └── queryBuilder.ts
│   ├── services/
│   │   ├── AuthService.ts
│   │   ├── LessonService.ts
│   │   ├── PaymentService.ts
│   │   ├── ProgressService.ts
│   │   ├── NotificationService.ts
│   │   ├── SyncService.ts
│   │   └── FileService.ts
│   ├── stores/
│   │   ├── authStore.ts
│   │   ├── lessonStore.ts
│   │   ├── paymentStore.ts
│   │   ├── progressStore.ts
│   │   ├── notificationStore.ts
│   │   └── syncStore.ts
│   ├── utils/
│   │   ├── date.ts
│   │   ├── currency.ts
│   │   ├── validators.ts
│   │   ├── constants.ts
│   │   ├── logger.ts
│   │   ├── error.ts
│   │   ├── uuid.ts
│   │   └── crypto.ts
│   ├── types/
│   │   ├── index.ts
│   │   ├── models.ts
│   │   ├── api.ts
│   │   └── navigation.ts
│   ├── locales/
│   │   ├── ko.json
│   │   ├── en.json
│   │   └── i18n.ts
│   └── hooks/
│       ├── useAuth.ts
│       ├── useLesson.ts
│       ├── usePayment.ts
│       ├── useProgress.ts
│       ├── useNotification.ts
│       ├── useSyncStatus.ts
│       ├── useNetworkStatus.ts
│       └── useOfflineQueue.ts
│
├── assets/                        # Images, fonts, icons
├── __tests__/
│   ├── unit/
│   │   ├── services/
│   │   ├── stores/
│   │   ├── utils/
│   │   └── db/
│   ├── integration/
│   └── setup.ts
├── app.json
├── package.json
├── tsconfig.json
├── jest.config.js
├── .env.example
└── README.md
```

---

## 3. SQLite Schema (expo-sqlite v2)

### 3.1 Complete CREATE TABLE Statements

```sql
-- Users (teacher/parent authentication)
CREATE TABLE IF NOT EXISTS users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  phone TEXT,
  name TEXT NOT NULL,
  role TEXT CHECK(role IN ('teacher', 'parent')) NOT NULL,
  password_hash TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  avatar_url TEXT,
  bio TEXT,
  language TEXT DEFAULT 'ko',
  is_active BOOLEAN DEFAULT 1,
  last_login DATETIME
);
CREATE UNIQUE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);

-- Students (children taking lessons)
CREATE TABLE IF NOT EXISTS students (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  instrument TEXT NOT NULL,
  age INTEGER,
  teacher_id TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  notes TEXT,
  is_active BOOLEAN DEFAULT 1,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);
CREATE INDEX idx_students_teacher_id ON students(teacher_id);

-- StudentParents (linking table)
CREATE TABLE IF NOT EXISTS student_parents (
  id TEXT PRIMARY KEY,
  student_id TEXT NOT NULL,
  parent_id TEXT NOT NULL,
  joined_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  is_active BOOLEAN DEFAULT 1,
  UNIQUE(student_id, parent_id),
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(parent_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Lessons (scheduled lessons with status tracking)
CREATE TABLE IF NOT EXISTS lessons (
  id TEXT PRIMARY KEY,
  student_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  start_time DATETIME NOT NULL,
  end_time DATETIME NOT NULL,
  duration_minutes INTEGER NOT NULL,
  cost DECIMAL(10, 2) NOT NULL,
  status TEXT CHECK(status IN ('scheduled', 'completed', 'canceled', 'rescheduled')) DEFAULT 'scheduled',
  notes TEXT,
  recurring_lesson_id TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  is_synced BOOLEAN DEFAULT 1,
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);
CREATE INDEX idx_lessons_student_id ON lessons(student_id);
CREATE INDEX idx_lessons_teacher_id ON lessons(teacher_id);
CREATE INDEX idx_lessons_start_time ON lessons(start_time);

-- RecurringLessons (template for recurring events)
CREATE TABLE IF NOT EXISTS recurring_lessons (
  id TEXT PRIMARY KEY,
  student_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  day_of_week INTEGER NOT NULL,
  start_time TEXT NOT NULL,
  duration_minutes INTEGER NOT NULL,
  cost DECIMAL(10, 2) NOT NULL,
  end_date DATETIME NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  is_active BOOLEAN DEFAULT 1,
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Payments (payment tracking per lesson)
CREATE TABLE IF NOT EXISTS payments (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL,
  student_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  payment_method TEXT CHECK(payment_method IN ('cash', 'card', 'transfer')) DEFAULT 'cash',
  paid_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  is_synced BOOLEAN DEFAULT 1,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE,
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);
CREATE INDEX idx_payments_teacher_id ON payments(teacher_id);
CREATE INDEX idx_payments_paid_at ON payments(paid_at);

-- ProgressItems (instrument-specific checklist)
CREATE TABLE IF NOT EXISTS progress_items (
  id TEXT PRIMARY KEY,
  student_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  lesson_id TEXT,
  instrument TEXT NOT NULL,
  category TEXT NOT NULL,
  item_name TEXT NOT NULL,
  status TEXT CHECK(status IN ('not_started', 'in_progress', 'completed')) DEFAULT 'not_started',
  notes TEXT,
  completed_date DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  is_synced BOOLEAN DEFAULT 1,
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE SET NULL
);
CREATE INDEX idx_progress_items_student_id ON progress_items(student_id);
CREATE INDEX idx_progress_items_status ON progress_items(status);

-- LessonNotes (teacher notes per lesson)
CREATE TABLE IF NOT EXISTS lesson_notes (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL UNIQUE,
  teacher_id TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);

-- LessonTags (quick tags: Practiced, Needs Review, etc.)
CREATE TABLE IF NOT EXISTS lesson_tags (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL,
  tag_name TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(lesson_id, tag_name),
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE
);

-- Attachments (images/PDFs per lesson)
CREATE TABLE IF NOT EXISTS attachments (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL,
  file_name TEXT NOT NULL,
  file_path TEXT NOT NULL,
  file_type TEXT CHECK(file_type IN ('image', 'pdf')) NOT NULL,
  file_size_bytes INTEGER,
  uploaded_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE
);

-- NotificationPreferences (user settings)
CREATE TABLE IF NOT EXISTS notification_preferences (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL UNIQUE,
  reschedule_alerts BOOLEAN DEFAULT 1,
  lesson_reminders BOOLEAN DEFAULT 1,
  payment_receipts BOOLEAN DEFAULT 1,
  daily_digest BOOLEAN DEFAULT 0,
  reminder_hours_before INTEGER DEFAULT 24,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- SyncQueue (offline changes awaiting sync)
CREATE TABLE IF NOT EXISTS sync_queue (
  id TEXT PRIMARY KEY,
  table_name TEXT NOT NULL,
  operation TEXT CHECK(operation IN ('INSERT', 'UPDATE', 'DELETE')) NOT NULL,
  record_id TEXT NOT NULL,
  payload TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  is_synced BOOLEAN DEFAULT 0
);
CREATE INDEX idx_sync_queue_synced ON sync_queue(is_synced);

-- NotificationsLog (in-app notification history)
CREATE TABLE IF NOT EXISTS notifications_log (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  notification_type TEXT NOT NULL,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  related_lesson_id TEXT,
  read_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY(related_lesson_id) REFERENCES lessons(id) ON DELETE SET NULL
);
CREATE INDEX idx_notifications_user_id ON notifications_log(user_id);

-- DbVersion (migration tracking)
CREATE TABLE IF NOT EXISTS db_version (
  id INTEGER PRIMARY KEY CHECK(id = 1),
  version INTEGER DEFAULT 1,
  migrated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
INSERT OR IGNORE INTO db_version (id, version) VALUES (1, 1);
```

### 3.2 Data Model Relationships

```
users (teacher/parent)
  ├── students (teacher creates)
  │   ├── lessons (scheduled lessons)
  │   │   ├── payments (cash logged)
  │   │   ├── lesson_notes (teacher notes)
  │   │   ├── lesson_tags (Practiced, Excellent, etc.)
  │   │   └── attachments (images/PDFs)
  │   ├── progress_items (instrument checklist)
  │   └── student_parents (parent joins)
  ├── recurring_lessons (template)
  └── notification_preferences

sync_queue (offline changes)
  └── queued INSERT/UPDATE/DELETE operations
```

---

## 4. Navigation Structure

### 4.1 Teacher App (5-Tab Bottom Navigator)

1. **Home** - Dashboard + Today's lessons
2. **Lessons** - Calendar + CRUD operations
3. **Students** - Student list + progress management
4. **Payments** - Ledger + summary + export
5. **Settings** - Profile, notifications, language, about

### 4.2 Parent App (5-Tab Bottom Navigator)

1. **Home** - Upcoming lessons + progress summary
2. **Calendar** - Child's lesson calendar
3. **Progress** - Checklist view + history
4. **Payments** - Payment history + receipts
5. **Settings** - Child profile, notifications, language, about

### 4.3 Authentication Flow

Before login:
- RoleSelector → Signup/Login (email + OTP) → InviteLinkHandler (for parents)

---

## 5. Zustand Store Design

Each store manages a domain and exports actions:

```typescript
// authStore: User identity, role, login state
interface AuthStore {
  user: User | null;
  role: 'teacher' | 'parent' | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (email, otpCode) => Promise<void>;
  signup: (email, otpCode, name, role) => Promise<void>;
  logout: () => Promise<void>;
}

// lessonStore: All lesson data and filtering
interface LessonStore {
  lessons: Lesson[];
  filterStatus: 'all' | 'scheduled' | 'completed' | 'canceled';
  calendarView: 'month' | 'week' | 'list';
  fetchLessons: () => Promise<void>;
  addLesson: (lesson) => Promise<void>;
  updateLesson: (id, updates) => Promise<void>;
  deleteLesson: (id) => Promise<void>;
  createRecurringLessons: (template) => Promise<void>;
}

// paymentStore: Payment ledger and summaries
interface PaymentStore {
  payments: Payment[];
  monthlySummary: MonthlySummary | null;
  fetchPayments: () => Promise<void>;
  logPayment: (payment) => Promise<void>;
  getMonthlySummary: (month) => Promise<MonthlySummary>;
  exportToCSV: (dateRange) => Promise<string>;
}

// progressStore: Checklists and tracking
interface ProgressStore {
  checklistsByStudent: Record<string, ChecklistItem[]>;
  fetchProgressItems: (studentId) => Promise<void>;
  updateProgressItem: (itemId, status, notes?) => Promise<void>;
}

// notificationStore: Preferences and subscriptions
interface NotificationStore {
  preferences: NotificationPreferences;
  fetchPreferences: () => Promise<void>;
  updatePreferences: (prefs) => Promise<void>;
  scheduleNotification: (notif) => Promise<void>;
}

// syncStore: Offline queue and sync status
interface SyncStore {
  syncQueue: SyncQueueItem[];
  isSyncing: boolean;
  addToQueue: (item) => Promise<void>;
  processSyncQueue: () => Promise<SyncResult>;
}
```

---

## 6. Service Layer Architecture

Each service encapsulates business logic:

```typescript
class AuthService {
  sendOTP(email: string): Promise<void>;
  verifyOTP(email: string, code: string): Promise<{ token, user }>;
  signup(email, otpCode, name, role): Promise<User>;
  login(email, otpCode): Promise<{ token, user }>;
}

class LessonService {
  createLesson(lesson: Lesson): Promise<Lesson>;
  updateLesson(id: string, updates): Promise<Lesson>;
  deleteLesson(id: string): Promise<void>;
  getLessonsByDateRange(start, end, teacherId?): Promise<Lesson[]>;
  createRecurringLessons(template): Promise<Lesson[]>;
  notifyParentOfReschedule(lessonId, oldTime, newTime): Promise<void>;
}

class PaymentService {
  logPayment(payment: Payment): Promise<Payment>;
  getPaymentsByTeacher(teacherId, filters?): Promise<Payment[]>;
  getMonthlySummary(teacherId, month): Promise<MonthlySummary>;
  exportToCSV(teacherId, dateRange): Promise<string>;
}

class ProgressService {
  getChecklistsByInstrument(instrument): Promise<ChecklistItem[]>;
  getProgressByStudent(studentId): Promise<ChecklistItem[]>;
  updateProgressItem(itemId, status, notes?): Promise<ChecklistItem>;
}

class NotificationService {
  scheduleReschedulePushNotification(parentId, lessonDetails): Promise<void>;
  scheduleCancellationPushNotification(parentId, lessonDetails): Promise<void>;
  scheduleLessonReminder(parentId, lessonId, minutesBefore): Promise<void>;
  updatePreferences(userId, prefs): Promise<void>;
}

class SyncService {
  addToOfflineQueue(operation: SyncQueueItem): Promise<void>;
  processSyncQueue(): Promise<{ synced, failed, conflicts }>;
  resolveConflict(conflictId, resolution): Promise<void>;
}
```

---

## 7. Sprint Roadmap (20 weeks to MVP)

### Sprint 0: Setup & Foundation (Weeks 1-2, 10 pts)

**Tasks**:
- Initialize Expo SDK 53 project
- Install core dependencies (React Navigation 6, Zustand, expo-sqlite, TypeScript)
- Configure ESLint, Prettier, Jest
- Set up GitHub Actions CI/CD (lint, type check, tests)
- Create project directory structure
- Database schema finalization

**Deliverables**:
- Expo project boots without errors
- TypeScript compiles cleanly
- Linting passes
- Database schema validated

---

### Sprint 1: Database & Authentication (Weeks 3-5, 13 pts)

**User Stories**:
- **Auth1** - Teacher Signup & Student Registration (5 pts)
  - Email + OTP signup
  - Teacher registers students
  - Generate shareable parent invite link
  
- **Auth2** - Email + OTP Login (3 pts)
  - Login with email + OTP code
  - Token refresh mechanism
  - Persistent login (AsyncStorage)
  
- **DB Setup** - Database Initialization (5 pts)
  - Create all tables with migrations
  - Repository pattern for all entities
  - Query builder utility

**Technical Tasks**:
- AuthService (signup, login, OTP verification)
- AuthStore (Zustand)
- Database initialization + migration system
- All repositories (UserRepository, StudentRepository, etc.)

**Acceptance Criteria**:
- Teacher signs up in <2 min
- Parent joins via invite link
- Offline login works
- All DB tables created
- 80%+ test coverage on AuthService

---

### Sprint 2: Lesson Scheduling CRUD (Weeks 6-8, 13 pts)

**User Stories**:
- **T1** - Teacher Creates Recurring Lesson (5 pts)
  - Add lesson form (student, time, duration, cost)
  - Recurring toggle: weekly, end date
  - Generate 12 lessons for 12 weeks
  
- **Calendar View** - Lesson Calendar (5 pts)
  - Month/week/list calendar view
  - Teacher can edit, reschedule, cancel lessons
  - Status badges (scheduled, completed, canceled)
  
- **P1** - Parent Views Child's Schedule (3 pts)
  - Parent calendar showing upcoming 4 weeks
  - Tap lesson for details

**Deliverables**:
- LessonService (CRUD, recurring, filtering)
- LessonStore (Zustand)
- Calendar component (reusable)
- Lesson forms and detail screens

**Acceptance Criteria**:
- Teacher creates 10 lessons in <2 min
- Recurring lesson generates 12 lessons correctly
- Parent sees changes within 2 sec
- Calendar loads <2 sec for 50 lessons
- 80%+ test coverage on LessonService

---

### Sprint 3: Payment Tracking & Progress (Weeks 9-11, 13 pts)

**User Stories**:
- **T2** - Teacher Logs Cash Payment (5 pts)
  - Log payment post-lesson (amount, method, date)
  - Mark lesson as paid/unpaid
  - Monthly settlement summary
  - CSV export for accounting
  
- **T3** - Teacher Updates Progress Checklist (5 pts)
  - Instrument-specific checklists (Piano, Guitar, Violin)
  - Check off items, add notes
  - Parent sees visual progress (e.g., 5/10 scales)
  
- **Lesson Notes & Attachments** (3 pts)
  - Teacher writes lesson notes
  - Attach image/PDF per lesson
  - Parent views notes + attachments

**Deliverables**:
- PaymentService (ledger, summary, CSV export)
- PaymentStore (Zustand)
- ProgressService (checklists, tracking)
- ProgressStore (Zustand)
- Payment forms, ledger view, summary screen
- Progress checklist component, attachment viewer

**Acceptance Criteria**:
- Teacher logs 20 payments in <5 min
- Monthly summary accurate (<10 sec to load)
- CSV export has all fields
- Parent sees progress update within 2 sec
- Parent sees attached image correctly
- 80%+ test coverage

---

### Sprint 4: Notifications & Multi-Role (Weeks 12-14, 10 pts)

**User Stories**:
- **P2** - Parent Receives Reschedule Alert (5 pts)
  - Push notification when teacher reschedules
  - Delivery within 10 sec
  - Notification includes old/new time
  - Parent can disable per type
  
- **M4** - Push Notifications (5 pts)
  - Reschedule alerts (parent)
  - Cancellation alerts (parent)
  - 24-hr lesson reminder (configurable)
  - Payment receipt notification (parent)

**Deliverables**:
- expo-notifications setup (iOS, Android)
- NotificationService (trigger logic, scheduling)
- NotificationStore (preferences, queue)
- Notification preference screen
- In-app notification log

**Acceptance Criteria**:
- Notifications send within 10 sec
- Works on iOS + Android
- Background app receives notifications
- Preference persists across app restart

---

### Sprint 5: Offline Sync & Polish (Weeks 15-17, 8 pts)

**Tasks**:
- Offline queue (AsyncStorage + SQLite sync_queue table)
- Network monitoring (netinfo)
- Conflict resolution (last-write-wins)
- Periodic sync on network return
- Error handling review
- Loading states, empty states
- Input validation (email, amount, date)
- Localization (Korean, English)
- Accessibility audit (WCAG 2.1 AA)
- Performance optimization

**Acceptance Criteria**:
- App fully functional offline; syncs on reconnect
- Offline changes persist (not lost on restart)
- 80%+ test coverage
- All screens load <3 sec
- Accessibility audit passes
- Beta testers: >80% onboarding completion

---

### Sprint 6: QA & App Store (Weeks 18-20, 5 pts)

**Tasks**:
- Comprehensive manual QA on iOS + Android
- Crash reporting setup (Sentry)
- Basic analytics setup
- Privacy policy + Terms of Service
- App Store description, screenshots, category
- TestFlight submission for iOS
- Google Play beta branch
- Support email setup
- Closed pilot onboarding (20-30 users)

**Acceptance Criteria**:
- Zero P1 bugs
- TestFlight + Google Play beta live
- Privacy policy + ToS approved
- Closed pilot users onboarded

---

## 8. Component Composition

### 8.1 Reusable Components (Shared)

- **LessonCard**: Displays lesson with date, time, student, status
- **LessonDetail**: Full lesson info + notes + attachments
- **PaymentReceipt**: Payment confirmation
- **ChecklistItem**: Single checklist item with checkbox
- **ProgressBadge**: Visual indicator (3/10 scales)
- **CalendarGrid**: Month/week calendar
- **Button, Modal, Card, Header**: Standard UI blocks

### 8.2 Teacher-Specific Components

- **LessonForm**: Add/edit lesson (recurrence, cost)
- **PaymentForm**: Log payment
- **ChecklistEdit**: Edit progress items
- **StudentList**: All students

### 8.3 Parent-Specific Components

- **RescheduleRequest**: Request lesson reschedule
- **NotificationItem**: Log entry
- **PaymentHistory**: Payment list

---

## 9. Key Technical Decisions

| Decision | Why | Trade-off |
|----------|-----|-----------|
| **React Native + Expo** | Single codebase iOS/Android, fast iteration | Slightly lower performance than native |
| **Local SQLite** | Offline-first MVP, no external deps | No real-time sync; implement cloud backup Phase 2 |
| **Zustand** | Lightweight, TypeScript-friendly, minimal boilerplate | Smaller ecosystem than Redux |
| **OTP-only auth** | Simple UX, matches target user tech level | Email setup required; SMS fallback Phase 2 |
| **Last-write-wins sync** | Simple, deterministic, no complex conflict UI | Potential data inconsistency if simultaneous edits |
| **Recurring as template** | Enables editing one lesson without affecting others | More complex than event series generation |

---

## 10. Performance Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Cold app start | <3 sec | Tap app → home screen |
| Lesson loading | <2 sec | Calendar with 50 lessons |
| Payment summary | <10 sec | Calculate 100+ transactions |
| Notification latency | <10 sec | Parent receives push alert |
| Offline sync | <30 sec | Sync queued changes on reconnect |
| Database size | <50 MB | 1 year of data (100 lessons) |

---

## 11. Testing Strategy

**Unit Tests** (80% coverage):
- Services (AuthService, LessonService, PaymentService, ProgressService)
- Utilities (validators, date helpers, currency)
- Repositories (CRUD operations)

**Integration Tests** (60% coverage):
- Offline queue + sync flow
- Lesson CRUD + notification triggers
- Payment logging + monthly summary

**E2E Tests** (40% coverage):
- Teacher creates lesson → parent views → logs payment → parent sees receipt
- Parent requests reschedule → teacher approves → parent notified

**Manual Testing**:
- Closed pilot (20-30 users, 4 weeks)
- Beta (100-200 users via TestFlight + Play Beta)
- Weekly 1-on-1 calls with 3-5 teachers

---

## 12. Success Metrics (Post-MVP)

**Adoption**:
- 50+ active teachers within 3 months
- 70%+ parent signup rate from invites
- >80% onboarding completion

**Engagement**:
- >80% lesson completion rate
- >85% payment logging within 24 hrs
- >95% reschedule notification delivery within 10 sec

**Retention**:
- >60% MAU/DAU at month 3
- <10% monthly churn

**Quality**:
- >4.0 App Store rating
- <0.5% crash rate
- <24 hr critical bug resolution

---

## 13. Phase 2+ Roadmap

**Phase 2 (Q4 2026)**:
- Cloud backup (Firebase/Supabase)
- Sheet music sharing
- Practice logging
- Attendance reports
- Web dashboard

**Phase 3+ (Q1 2027+)**:
- Card payment processing (Stripe)
- Multi-language support
- Teacher marketplace
- Video lesson recording

---

## 14. Known Limitations (MVP)

- **No real-time sync**: Local-first; cloud backup in Phase 2
- **No video conferencing**: Use Zoom/Google Meet externally
- **Cash-only payments**: Card integration in Phase 2
- **Single device per role**: Multi-device login Phase 2
- **No web dashboard**: Mobile-first MVP

---

## 15. Documentation

```
/docs
├── PRD.md (product requirements)
├── ROADMAP.md (this file)
├── API.md (backend contracts for Phase 2)
├── ARCHITECTURE.md (detailed patterns)
├── DEPLOYMENT.md (EAS, TestFlight, Play Store)
├── TESTING.md (test strategy)
└── TROUBLESHOOTING.md (common issues)
```

---

**Document History**:
- **v1.0** (2026-06-03): Initial ROADMAP from PRD

**Next Review**: After Sprint 0 completion (mid-June 2026)

*End of ROADMAP Document*
