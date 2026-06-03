# Music Studio Mobile - Product Requirements Document

**Project**: music-studio-mobile  
**Platform**: Mobile App (iOS/Android)  
**Tech Stack**: React Native + Expo (SDK 53) + TypeScript + expo-sqlite + React Navigation  
**Target Launch**: MVP (Q3 2026)  
**Document Version**: 1.0  
**Last Updated**: 2026-06-03  

---

## 1. Executive Summary

Music Studio Mobile is a specialized lesson management platform built for freelance music instructors and their students' parents. Unlike generic booking platforms (Mindbody, Thorne, ClassPass), this app integrates lesson scheduling, progress tracking (with music-specific features), and simplified payments into a single mobile experience.

**Core Value Proposition**: Reduce student dropout rates by enabling real-time communication between teachers and parents through progress visibility, while simplifying administrative overhead for instructors.

---

## 2. Business Objectives

- **Student Retention**: Increase lesson completion rates through parent visibility and engagement
- **Operational Efficiency**: Reduce scheduling conflicts and payment disputes for instructors
- **Revenue Impact**: Enable instructors to offer premium features (progress reports, sheet music sharing) for upsell
- **Market Fit**: Dominate the niche of 1-20 student freelance music teachers in Korea/SEA

---

## 3. Target User Personas

### 3.1 Primary: Freelance Music Instructor ("Teacher")

**Demographics**:
- Age: 25-45
- Education: Music degree or 5+ years teaching experience
- Tech Proficiency: Moderate (smartphone native, but limited app usage)
- Students: 5-20 active lessons per week
- Lesson Frequency: 10-20 lessons/week

**Pain Points**:
- Schedule conflicts (students canceling last-minute, rescheduling via KakaoTalk)
- Cash payment tracking (no record, disputed amounts)
- Manual progress tracking (notebook-based, not visible to parents)
- No lesson history or recurring lesson management
- Parent communication scattered across SMS/KakaoTalk

**Goals**:
- Spend <5 min/day managing schedules
- Automated payment tracking with settlement reports
- Reduce no-shows through parent reminders
- Professional credibility via progress reporting

**Feature Priority**: Scheduling → Payments → Progress Reports

---

### 3.2 Secondary: Parent of Student

**Demographics**:
- Age: 30-55
- Relationship: Parent/guardian of lesson-taking child
- Tech Proficiency: High (smartphone + apps)
- Devices: 1-2 children taking lessons
- Decision Driver: Child's progress + absence alerts

**Pain Points**:
- No visibility into lesson progress (only anecdotal from child)
- Uncertain about lesson cancellations (mixed messages)
- Late payment disputes or missed payment confirmations
- Cannot reschedule lessons without calling teacher
- Missing lesson preparation feedback (e.g., "practice this piece")

**Goals**:
- See child's weekly progress and upcoming lessons
- Get push notifications for cancellations/rescheduling
- Confirm payments with receipts
- Know what to practice between lessons

**Feature Priority**: Progress View → Notifications → Lesson Details

---

### 3.3 Tertiary: Student (Under 18)

**Note**: Student app is read-only in MVP. Students use parent app or teacher provides lesson notes verbally.

---

## 4. Market Analysis

### 4.1 Competitive Landscape

| Competitor | Strength | Weakness | Market Position |
|-----------|----------|----------|-----------------|
| **Mindbody** | Large feature set, payment integration, US-dominant | Expensive ($$ per lesson), bloated for solo teachers, English-only | Enterprise/studio-focused |
| **Thorne (또는 비슷 한국 앱)** | Local Korean support, simple UI | No music-specific features, limited payment methods, poor parent view | General teaching (sports, tutoring) |
| **ClassPass** | Unified payment, student discovery | Monthly subscription model (misfit for music lessons), no progress tracking | Consumer marketplace, not teacher-centric |
| **KakaoTalk + Naver Scheduling** | Existing user base, ubiquitous | No payment integration, no progress tracking, ad-hoc | De facto but fragmented |

### 4.2 Differentiation

**Music-Specific Features**:
1. **Instrument-based Progress Templates**: Pre-built checklists for Piano, Violin, Guitar, etc. (e.g., "Know C Major Scale", "Play Twinkle Twinkle Little Star")
2. **Sheet Music Sharing**: Teacher uploads practice pieces; parent/student views in-app
3. **Lesson Note Templates**: Quick tagging system (e.g., "Needs rhythm work", "Great intonation today")
4. **Practice Tracking**: Parent can log daily practice (minutes, focused on what)

**Teacher-Centric Design**:
- **No monthly subscription**: Pay-per-feature (one-time or low flat fee)
- **Cash-first**: Built for Korean/SEA cash-hand culture; optional card payment
- **Quick Onboarding**: 5 min setup, no complex billing setup
- **Offline-first**: Lessons sync when network available (rural areas support)

**Parent Engagement**:
- **Real-time Notifications**: Push alerts for schedule changes, absent lessons
- **Progress Dashboard**: Visual weekly/monthly progress summary
- **Two-way Messaging**: Quick notes between parent and teacher (not full chat)

---

## 5. Core Features (MoSCoW Prioritization)

### 5.1 MUST HAVE (MVP Phase 1 — Q3 2026)

Limited to 5 features that are:
- Technically achievable in React Native + Expo + SQLite
- Address the #1 pain point per persona
- Can be validated with 20-50 users in pilot

#### M1. Lesson Scheduling & Calendar View (Teacher + Parent)

**Teacher App**:
- Add recurring lessons (e.g., "Every Tuesday 4 PM")
- One-time lessons
- Edit/cancel/reschedule with auto-notify
- View weekly calendar grid
- Lesson details: student name, instrument, duration, cost, status (completed/pending/canceled)

**Parent App**:
- View child's upcoming lessons
- Receive push notification on reschedule/cancel (teacher-initiated)
- Request lesson reschedule (teacher approves/declines)
- Mark as attended/absent (after lesson auto-prompt)

**Tech Scope**: React Navigation tabs, local calendar library, expo-notifications

**Acceptance Criteria**:
- Teacher can create 10 lessons in <2 min
- Parent sees changes within 2 sec of teacher action
- Recurring lessons generate correctly for 12 weeks
- Push notifications send within 10 sec of teacher action

---

#### M2. Payment Tracking & Ledger (Teacher + Parent)

**Teacher App**:
- Log cash payment per lesson (amount, date, method: cash/card)
- View monthly settlement summary (total earned, per-student breakdown)
- Export CSV for tax/accounting
- Mark lesson paid/unpaid

**Parent App**:
- See payment history for child's lessons
- Receive payment receipt (push notification + in-app)
- Payment status for upcoming lessons

**Tech Scope**: SQLite ledger table, basic sum/group-by queries, file export

**Acceptance Criteria**:
- Teacher logs 20 payments in <5 min
- Monthly summary accurate within 10 sec of load
- CSV export contains all fields (date, student, amount, method)
- Parent sees payment within 2 sec of teacher logging

---

#### M3. Student Progress Tracking (Teacher + Parent)

**Teacher App**:
- Pre-built checklists per instrument (Piano: scales, pieces, sight-reading; Guitar: chords, strumming patterns, etc.)
- Quick tagging per lesson (e.g., "Practiced", "Needs review", "Excellent progress")
- Free-text lesson notes (100-500 chars)
- Attach one image/PDF per lesson (e.g., annotation on sheet music)

**Parent App**:
- View child's progress checklist (read-only)
- See teacher's lesson notes and tags
- View attached images/PDFs
- Progress summary (e.g., "3/10 scales completed")

**Tech Scope**: SQLite progress_items table, expo-image-picker, simple file storage (local disk)

**Acceptance Criteria**:
- Teacher can update progress in <30 sec per lesson
- Progress visible on parent app within 2 sec
- Checklist reflects instrument accurately
- Attached image loads correctly on parent app

---

#### M4. Push Notifications (Lesson Alerts)

**Triggers**:
- Lesson rescheduled (parent notified)
- Lesson canceled (parent notified)
- Lesson reminder (24 hrs before, configurable)
- Payment received (parent notified)

**Tech Scope**: expo-notifications, local storage of notification preferences

**Acceptance Criteria**:
- Notifications send within 10 sec of event
- Parent can disable notifications per type
- Notification works on iOS + Android
- Background app receives notifications

---

#### M5. Authentication & Multi-Role Support (Teacher + Parent)

**Features**:
- Email/phone signup (simple)
- Two app roles: Teacher | Parent
- Teacher registers students
- Parent joins via invite link or student ID
- Persistent login (offline support)

**Tech Scope**: expo-auth-session (optional), local AsyncStorage, role-based navigation

**Acceptance Criteria**:
- Signup/login in <2 min
- Teacher can invite parent with single link
- Parent joins correctly and sees child's data only
- Offline login works; resync when network available

---

### 5.2 SHOULD HAVE (Phase 2 — Post-MVP, Q4 2026+)

- **Sheet Music Sharing**: Teacher uploads PDF/image; student practices against playback
- **Practice Logging**: Parent/student logs daily practice time and focus area
- **Attendance Reports**: Monthly attendance summary (for parent reference or tuition agreements)
- **Recurring Lesson Auto-Billing**: Auto-mark lessons paid if recurring pattern established
- **Teacher Ratings**: Parent rates lesson quality (1-5 stars) per session
- **Student Discovery Marketplace**: Teachers list availability; parents search locally (monetization v2)

---

### 5.3 COULD HAVE (Phase 3+)

- **Video Lesson Recording**: In-app recording + playback of lesson clips
- **Metronome & Practice Tools**: Built-in practice aids
- **Integration with Major Payment Systems**: Stripe, Square (currently cash-only)
- **Web Dashboard**: Teacher desktop view for scheduling/reporting
- **Multi-language Support**: Korean, English, Simplified Chinese

---

### 5.4 WON'T HAVE (Out of Scope)

- **Real-time video conferencing**: Use Zoom/Google Meet externally; app focuses on coordination
- **Social features**: No student-to-student messaging or community
- **Instrument marketplace**: No sales of music books or instruments
- **AI-powered practice feedback**: No computer vision or audio analysis in MVP

---

## 6. Data Model (Expo SQLite)

### 6.1 Core Tables

```sql
-- Users Table
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  phone TEXT,
  name TEXT NOT NULL,
  role TEXT CHECK(role IN ('teacher', 'parent')) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  avatar_url TEXT,
  bio TEXT,
  language TEXT DEFAULT 'ko'
);

-- Students (children taking lessons)
CREATE TABLE students (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  instrument TEXT NOT NULL,  -- 'piano', 'guitar', 'violin', etc.
  age INTEGER,
  teacher_id TEXT NOT NULL,  -- FK to users (teacher)
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);

-- StudentParents (linking parents to students)
CREATE TABLE student_parents (
  id TEXT PRIMARY KEY,
  student_id TEXT NOT NULL,
  parent_id TEXT NOT NULL,  -- FK to users (parent)
  joined_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(student_id, parent_id),
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(parent_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Lessons (scheduled lessons)
CREATE TABLE lessons (
  id TEXT PRIMARY KEY,
  student_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  start_time DATETIME NOT NULL,
  end_time DATETIME NOT NULL,
  duration_minutes INTEGER NOT NULL,
  cost DECIMAL(10, 2) NOT NULL,
  status TEXT CHECK(status IN ('scheduled', 'completed', 'canceled', 'rescheduled')) DEFAULT 'scheduled',
  notes TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Payments (payment tracking per lesson)
CREATE TABLE payments (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL,
  student_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  payment_method TEXT CHECK(payment_method IN ('cash', 'card', 'transfer')) DEFAULT 'cash',
  paid_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE,
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Progress Items (instrument-specific progress checklist)
CREATE TABLE progress_items (
  id TEXT PRIMARY KEY,
  student_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  lesson_id TEXT,  -- FK to lessons (nullable; created independently)
  category TEXT NOT NULL,  -- e.g., 'scales', 'pieces', 'technique'
  item_name TEXT NOT NULL,  -- e.g., 'C Major Scale', 'Twinkle Twinkle'
  status TEXT CHECK(status IN ('not_started', 'in_progress', 'completed')) DEFAULT 'not_started',
  notes TEXT,
  completed_date DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE SET NULL
);

-- Lesson Notes (teacher notes per lesson)
CREATE TABLE lesson_notes (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL,
  teacher_id TEXT NOT NULL,
  content TEXT NOT NULL,  -- 100-500 chars
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE,
  FOREIGN KEY(teacher_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Lesson Tags (quick tags: "Practiced", "Needs Review", etc.)
CREATE TABLE lesson_tags (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL,
  tag_name TEXT NOT NULL,  -- predefined: 'practiced', 'needs_review', 'excellent', 'absent'
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE,
  UNIQUE(lesson_id, tag_name)
);

-- Attachments (images/PDFs per lesson)
CREATE TABLE attachments (
  id TEXT PRIMARY KEY,
  lesson_id TEXT NOT NULL,
  file_path TEXT NOT NULL,  -- local app storage path
  file_type TEXT CHECK(file_type IN ('image', 'pdf')) NOT NULL,
  uploaded_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(lesson_id) REFERENCES lessons(id) ON DELETE CASCADE
);

-- Notification Preferences (user settings)
CREATE TABLE notification_preferences (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL UNIQUE,
  reschedule_alerts BOOLEAN DEFAULT 1,
  lesson_reminders BOOLEAN DEFAULT 1,
  payment_receipts BOOLEAN DEFAULT 1,
  daily_digest BOOLEAN DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### 6.2 Data Relationships Diagram

```
users (teacher/parent)
  ├── students (has many)
  │   ├── student_parents (links parent to student)
  │   ├── lessons (has many)
  │   │   ├── payments
  │   │   ├── lesson_notes
  │   │   ├── lesson_tags
  │   │   └── attachments
  │   └── progress_items
  └── notification_preferences
```

---

## 7. Non-Functional Requirements

### 7.1 Performance

- **Lesson Loading**: <2 sec for 50 lessons on 4G
- **Payment Summary**: <10 sec for monthly calculation (100+ transactions)
- **Notification Latency**: <10 sec from teacher action to parent notification
- **Offline Sync**: Sync queued changes within 30 sec of network return
- **App Launch**: <3 sec from tap to home screen (cold start)
- **Database Size**: Keep SQLite <50 MB for 1 year of data (100 lessons)

### 7.2 Reliability & Data Safety

- **Data Backup**: Auto-backup to cloud (encrypted) once per day
- **Conflict Resolution**: Last-write-wins for schedule conflicts; teacher action overrides parent request
- **Payment Audit Trail**: All payment changes logged with timestamp + user
- **Offline Resilience**: App fully functional offline; syncs on reconnect

### 7.3 Security

- **Authentication**: Email/SMS OTP (no password required; stateless tokens)
- **Authorization**: Row-level security (parent sees only own child; teacher sees only own students)
- **Data Encryption**: In-transit (HTTPS); at-rest (SQLite encryption optional for future)
- **PII Handling**: No storage of card data (cash-first model); comply with local data protection
- **Payment Security**: No PCI-DSS in MVP (cash-only); future card integration via trusted gateway

### 7.4 Usability

- **Mobile-First**: Responsive design for 375px–428px screens (iPhone 12–15, Galaxy S21–S23)
- **Accessibility**: WCAG 2.1 AA compliance (font sizes, touch targets 48x48 px)
- **Localization**: Korean (KO) and English (EN) supported in MVP
- **Language Toggle**: Settings > Language (reload app on toggle)

### 7.5 Compliance

- **Privacy**: Clear privacy policy; user data not shared with third parties
- **Terms of Service**: Standard ToS covering teacher liability, payment disputes
- **Data Retention**: User can delete account; data purged within 30 days
- **Financial Reporting**: Payment records suitable for tax/accounting (CSV export)

---

## 8. MVP Scope & Success Metrics

### 8.1 MVP Definition

**In Scope**:
- Lesson scheduling (teacher creates, parent views)
- Payment ledger (teacher logs, parent sees)
- Progress tracking (teacher updates, parent views)
- Push notifications (reschedule, cancel, payment)
- Authentication & multi-role support
- Offline-first sync (local SQLite + cloud backup)

**Out of Scope**:
- Video conferencing
- Real-time chat
- Payment processing (card/transfer)
- Web dashboard
- Student discovery marketplace

### 8.2 MVP Timeline & Phases

| Phase | Duration | Deliverables | Users |
|-------|----------|--------------|-------|
| **Phase 1: Core Build** | 8 weeks | M1-M5 complete; internal testing | 0 |
| **Phase 2: Pilot (Closed)** | 4 weeks | 20-30 teacher/parent pairs; feedback collection | 20-30 |
| **Phase 3: Beta Launch** | 4 weeks | App Store/Play Store release; 100-200 users | 100-200 |
| **Phase 4: Post-Launch (Phase 2 features)** | Ongoing | Should-Have features; analytics-driven roadmap | 500+ |

### 8.3 Success Metrics (Post-MVP)

**User Adoption**:
- 50+ active teachers (daily active users) within 3 months
- Parent join rate: 70%+ of invited parents sign up within 2 weeks

**Engagement**:
- Lesson completion rate: >80% (teacher or parent marks done)
- Reschedule accuracy: 95%+ of schedule changes reach parent within 10 sec
- Payment logging: Teacher logs 85%+ of lessons within 24 hrs

**Retention**:
- Monthly active user rate (MAU/DAU): >60% at month 3
- Churn rate: <10% per month after launch

**Quality**:
- App Store rating: >4.0 stars (50+ reviews)
- Crash rate: <0.5% of sessions
- Time to resolution for critical bugs: <24 hrs

---

## 9. User Stories & Acceptance Criteria

### 9.1 Core User Stories (Priority Order)

#### Story: T1 - Teacher Creates Recurring Lesson

**As a** freelance piano teacher  
**I want to** create a recurring lesson (e.g., every Tuesday 4 PM)  
**So that** I don't manually add the same lesson each week

**Acceptance Criteria**:
- [ ] Teacher opens "Add Lesson" screen
- [ ] Selects student, instrument, time, cost
- [ ] Toggles "Recurring" and selects "Weekly" + end date
- [ ] Confirms: 12 lessons generated for 12 weeks
- [ ] Parent app shows all 12 lessons in calendar
- [ ] Teacher can edit one instance without affecting others

**Story Points**: 5

---

#### Story: T2 - Teacher Logs Cash Payment

**As a** teacher managing multiple students  
**I want to** log a cash payment after a lesson  
**So that** I have a record for tax purposes

**Acceptance Criteria**:
- [ ] After lesson marked complete, "Log Payment" button appears
- [ ] Teacher enters amount (default: lesson cost)
- [ ] Selects payment method (cash/card/transfer)
- [ ] Payment logged; parent receives notification
- [ ] Monthly summary shows total earned + per-student breakdown
- [ ] CSV export includes all payment records

**Story Points**: 3

---

#### Story: T3 - Teacher Updates Progress Checklist

**As a** teacher  
**I want to** check off items from a pre-built progress list  
**So that** parents see their child's advancement in specific areas

**Acceptance Criteria**:
- [ ] Teacher selects instrument (piano, guitar, etc.)
- [ ] Checklist appears with category-based items (scales, pieces, technique)
- [ ] Teacher checks off completed items and adds notes
- [ ] Parent app shows visual progress (e.g., "5/10 scales")
- [ ] Progress history preserved (parent can see when each item was completed)

**Story Points**: 5

---

#### Story: P1 - Parent Views Child's Schedule

**As a** parent of a piano student  
**I want to** see my child's upcoming lessons in a calendar view  
**So that** I can plan transport and confirm scheduling

**Acceptance Criteria**:
- [ ] Parent app opens to calendar showing 4 weeks ahead
- [ ] Lessons color-coded by instrument or status
- [ ] Tap lesson → see details (time, location, cost, teacher notes if any)
- [ ] Reschedule button triggers teacher approval flow
- [ ] Canceled lessons show red/strikethrough

**Story Points**: 3

---

#### Story: P2 - Parent Receives Reschedule Alert

**As a** parent  
**I want to** receive a notification when the teacher reschedules a lesson  
**So that** I'm not surprised and can adjust my schedule

**Acceptance Criteria**:
- [ ] Teacher reschedules lesson
- [ ] Push notification sent to parent within 10 sec
- [ ] Notification includes old time, new time, reason (optional)
- [ ] Tap notification → opens lesson detail with new time highlighted
- [ ] Parent can disable alerts in settings per type

**Story Points**: 3

---

#### Story: Auth1 - Teacher Signup & Student Registration

**As a** new music teacher  
**I want to** sign up with email and invite parents to my students' lessons  
**So that** I can start coordinating immediately

**Acceptance Criteria**:
- [ ] Signup flow: email → OTP verification → name + instrument specialties
- [ ] Teacher can add students with name, age, instrument
- [ ] Generate shareable invite link per student
- [ ] Parent signs up, enters student ID, joins child's lessons
- [ ] Offline login works (stored token)

**Story Points**: 5

---

### 9.2 Additional User Stories (Phase 2)

- **T4 - Teacher Attaches Lesson Notes Image**: Teacher photographs annotated sheet music; parent views in app
- **T5 - Teacher Exports Monthly Report**: CSV export for accounting (date, student, amount, method)
- **P3 - Parent Logs Practice Time**: Parent/student record daily practice duration; teacher sees trend
- **P4 - Parent Rates Lesson**: Parent submits 1-5 star rating after lesson with optional comment

---

## 10. Technical Constraints & Dependencies

### 10.1 Technology Stack Confirmation

- **Framework**: React Native (Expo SDK 53)
  - Rationale: Single codebase iOS/Android; Expo simplifies distribution
  - Trade-off: Slightly lower performance than native; acceptable for CRUD app

- **Database**: expo-sqlite (SQLite)
  - Rationale: Local-first, offline-capable, zero external dependencies
  - Trade-off: No real-time sync; implement periodic cloud backup separately

- **Navigation**: React Navigation 6+
  - Rationale: Industry standard for RN; supports tab + stack navigation

- **Notifications**: expo-notifications
  - Rationale: Cross-platform push support without custom native code

- **State Management**: TBD (Context API + hooks for MVP; Redux optional for Phase 2)

- **UI Library**: React Native Paper or Native Base (TBD based on design)

### 10.2 External Dependencies (Minimized for MVP)

- **Cloud Backup**: Firebase Realtime DB or Supabase (optional for MVP v1.0; required by v1.1)
- **Analytics**: Expo Analytics or Firebase Analytics (optional; post-launch)
- **Payment Gateway**: None in MVP (cash-only)

### 10.3 Known Constraints

- **iOS App Store**: Requires paid developer account ($99/year); 48 hrs for review
- **Android Play Store**: Requires Google Play Developer account ($25 one-time); immediate release (usually)
- **Notification Permissions**: iOS requires explicit user prompt; Android 12+ requires runtime permission
- **File Storage**: Local app sandbox; file sharing via expo-document-picker or OS share sheet
- **Internet Connectivity**: App designed for intermittent connectivity; periodic sync required (not real-time)

---

## 11. Design & UX Principles

### 11.1 Information Architecture

```
Teacher App
├── Home (Dashboard)
│   ├── Weekly calendar
│   ├── Quick action buttons (New Lesson, Log Payment)
│   └── Today's summary
├── Lessons
│   ├── Calendar view (month/week)
│   ├── Lesson detail → edit, reschedule, cancel, add notes
│   └── Lesson history (past 3 months)
├── Students & Progress
│   ├── Student list
│   ├── Student detail → progress checklist, payment history
│   └── Progress report (export)
├── Payments
│   ├── Monthly ledger
│   ├── Payment entry
│   └── Export CSV
├── Settings
│   ├── Account, language, notifications
│   └── Invite links
└── Messages (future: simple notifications log)

Parent App
├── Home (Dashboard)
│   ├── Child's upcoming lessons (next 2 weeks)
│   ├── Progress summary
│   └── Recent notifications
├── Calendar
│   ├── Month/week view of child's lessons
│   └── Lesson detail → reschedule request
├── Progress
│   ├── Checklist view
│   ├── Progress history
│   └── Teacher notes per lesson
├── Payments
│   ├── Lesson costs + payment status
│   └── Payment receipts/history
└── Settings
    ├── Account, language, notifications
    └── Profile (child info)
```

### 11.2 Design System (MVP Guidelines)

- **Color Palette**: 
  - Primary: Blue (#007AFF for CTAs)
  - Accent: Green (success), Red (cancellation)
  - Neutral: Gray for secondary text, white backgrounds

- **Typography**: 
  - Headlines: 18-20px, bold
  - Body: 14-16px, regular
  - Small: 12px for secondary info

- **Spacing**: 
  - Margins: 16px, 8px, 4px (consistent multiples)
  - Touch targets: 48x48 px minimum

- **Icons**: 
  - Use Feather or Ionicons (Expo-compatible)
  - Consistent weight (2px stroke)

---

## 12. Rollout & Launch Strategy

### 12.1 Closed Pilot (4 weeks, 20-30 users)

**Target Users**:
- 10-15 music teachers known to the team or via referral
- 15-20 parents (teachers' existing students)

**Metrics to Validate**:
- Onboarding completion rate >80%
- Lesson creation + payment logging daily active rate >70%
- Reschedule + notification success rate >95%
- Progress update frequency >3x per week per teacher

**Feedback Channels**:
- Weekly 1-on-1 calls with 3-5 teachers
- In-app feedback form
- WhatsApp/KakaoTalk thread for quick issues

---

### 12.2 Beta Launch (iOS TestFlight + Google Play Beta, 100-200 users)

**Distribution**:
- TestFlight link for iOS beta (no App Store approval yet)
- Google Play beta branch (manual opt-in)
- Marketing: posts in Korean music teacher Facebook groups, Instagram

**Onboarding**:
- Email: "Beta Invite" with instructions
- In-app tutorial (first-time user flow)
- Video guide (YouTube link in settings)

**Support**:
- Email support desk (24-48 hrs response)
- Bug report form in app

---

### 12.3 Production Launch (App Store + Play Store)

**Timing**: Post-Phase 2 features or strong Phase 1 retention metrics

**Requirements**:
- App Store: Privacy policy, terms, screenshots, description
- Play Store: Same + content rating questionnaire

**Marketing**: Email pilot users, press to music teacher communities, local partnerships

---

## 13. Risk Assessment & Mitigation

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|-----------|
| **Payment disputes** (teacher vs. parent on amounts) | High | Medium | Implement receipt confirmations; log payment in real-time; educate both parties on process |
| **Data sync failures** (offline lesson creation lost) | High | Medium | Persist local changes; sync queue with conflict resolution (last-write-wins); daily backup notification |
| **Notification delivery failures** (parent misses reschedule alert) | High | Low | Test on real devices; fallback in-app alert banner; SMS fallback (future) |
| **Teacher churn** (adopt app but abandon after 2 weeks) | Medium | Medium | Onboarding video + live chat support; feature education; monthly engagement email |
| **Android fragmentation** (app crashes on certain devices) | Medium | Low | Test on 5+ Android OS versions; beta testing; Sentry crash reporting (post-MVP) |
| **Competitive entry** (Mindbody launches music-specific features) | Medium | Low | Move fast on Phase 2; build network effects (parent switching costs via progress data) |
| **Regulatory change** (data protection laws in target country) | Low | Low | Privacy-by-design; clear ToS; legal review before public launch |

---

## 14. Open Questions & Decisions Pending

1. **Cloud Sync Strategy**: Firebase Realtime DB vs. Supabase vs. custom backend? (Architecture decision pending)
2. **Payment Processing**: Timeline for card payment integration? (Business decision)
3. **Teacher Marketplace**: Is student discovery a Phase 2 or Phase 3 feature? (Product decision)
4. **Multi-language**: Korean-first, but which language 2nd (English or Simplified Chinese)?
5. **Pricing Model**: Free MVP, then freemium (premium reports) or subscription ($0-$5/month)?

---

## 15. Appendix: Pre-Built Progress Checklists (By Instrument)

### Piano

**Scales & Technique**:
- C Major Scale (hands separately)
- C Major Scale (hands together)
- G Major Scale
- D Major Scale
- F Major Scale
- A Major Scale
- Alberti Bass pattern
- Broken chord progression (C-F-G-C)

**Pieces**:
- Twinkle Twinkle Little Star
- Mary Had a Little Lamb
- Hot Cross Buns
- Ode to Joy (simplified)
- Fur Elise (simplified opening)

**Theory**:
- Identify note names (treble clef)
- Identify note names (bass clef)
- Understand whole/half/quarter notes
- Understand time signatures (4/4, 3/4, 2/4)

---

### Guitar

**Chords**:
- E Major
- A Major
- D Major
- G Major
- C Major
- F Major (simplified)
- Am, Em, Dm

**Strumming Patterns**:
- Basic downstroke
- Alternating down-up
- 1-2-3 down-up-down pattern
- Syncopated pattern

**Pieces**:
- Wonderwall (simplified)
- House of the Rising Sun
- Sweet Home Chicago
- Smoke on the Water

---

### Violin

**Technique**:
- Proper bow hold
- Open string sounds (E-A-D-G)
- First finger placement (each string)
- Vibrato (intro)
- Intonation check (A = 440 Hz reference)

**Scales**:
- G Major scale (1 octave)
- D Major scale (1 octave)
- A Major scale (1 octave)

**Pieces**:
- Twinkle Twinkle Little Star (variations 1-6)
- Ode to Joy
- Simple Folk Songs

---

## 16. Document Sign-Off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Manager | [TBD] | 2026-06-03 | |
| Engineering Lead | [TBD] | | |
| Design Lead | [TBD] | | |

---

**Document History**:
- **v1.0** (2026-06-03): Initial PRD for music-studio-mobile MVP

---

*End of PRD Document*
