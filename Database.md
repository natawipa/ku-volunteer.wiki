# 📘 Database Schema

This page documents the database schema for **KU Volunteer**.  
The schema powers user management, student profiles, activities, applications, attendance tracking, and audit logs.

---

## 📊 Schema Diagram
<img width="1772" height="1758" alt="Untitled (1)" src="https://github.com/user-attachments/assets/5c983a02-758c-4d33-909d-38f13ace7346" />


---

## 🗂️ Tables & Entities

### **Users**
Stores all registered users (Students, Organizers, Admins).

| Field           | Type        | Description |
|-----------------|-------------|-------------|
| id (PK)         | integer     | Unique identifier |
| email           | varchar(255)| Login email (unique) |
| password        | varchar(128)| Encrypted password |
| first_name      | varchar(150)| First name |
| last_name       | varchar(150)| Last name |
| role            | varchar(20) | Role in system (`student`, `organizer`, `admin`) |
| student_id      | varchar(20) | KU student ID (unique, for students only) |
| phone_number    | varchar(15) | Contact phone |
| profile_picture | varchar(255)| Profile image URL |
| date_joined     | timestamptz | Registration timestamp |
| is_active       | boolean     | Account status |
| is_staff        | boolean     | Staff access flag |
| is_superuser    | boolean     | Superuser flag |
| last_login      | timestamptz | Last login timestamp |

---

### **Student Profiles**
One-to-one extension of `users` for additional student information.

| Field              | Type         | Description |
|--------------------|--------------|-------------|
| id (PK)            | integer      | Unique identifier |
| user_id (FK)       | integer      | References `users.id` (unique) |
| faculty            | varchar(100) | Student's faculty |
| department         | varchar(100) | Student's department |
| year_of_study      | integer      | Current year (1-4) |
| bio                | text         | Student biography |
| skills             | text         | Skills list |
| interests          | text         | Areas of interest |
| total_hours        | integer      | Total volunteer hours |
| total_activities   | integer      | Total activities completed |

---

### **Organizations**
Represents volunteer organizations.

| Field         | Type        | Description |
|---------------|-------------|-------------|
| id (PK)       | integer     | Unique identifier |
| name          | varchar(255)| Organization name |
| description   | text        | Organization description |
| contact_email | varchar(255)| Contact email |
| contact_phone | varchar(15) | Contact phone |
| website       | varchar(255)| Organization website |
| logo          | varchar(255)| Logo image URL |
| is_verified   | boolean     | Verification status |
| created_at    | timestamptz | Created timestamp |
| updated_at    | timestamptz | Updated timestamp |

---

### **Organization Members**
Links users to organizations with roles.

| Field             | Type        | Description |
|-------------------|-------------|-------------|
| id (PK)           | integer     | Unique identifier |
| organization_id (FK)| integer   | References `organizations.id` |
| user_id (FK)      | integer     | References `users.id` |
| role              | varchar(20) | Member role (`owner`, `admin`, `member`) |
| joined_at         | timestamptz | Join timestamp |

**Unique constraint:** `(organization_id, user_id)`

---

### **Activities**
Represents volunteer activities/events.

| Field            | Type        | Description |
|------------------|-------------|-------------|
| id (PK)          | integer     | Unique identifier |
| title            | varchar(255)| Activity title |
| description      | text        | Activity details |
| location         | varchar(255)| Event location |
| start_at         | timestamptz | Start time |
| end_at           | timestamptz | End time |
| max_participants | integer     | Maximum participants |
| status           | varchar(20) | Activity status (`open`, `closed`, `cancelled`, `completed`) |
| category         | varchar(50) | Activity category |
| cover_image      | varchar(255)| Cover image URL |
| organizer_id (FK)| integer     | References `users.id` (organizer) |
| organization_id (FK)| integer  | References `organizations.id` |
| created_at       | timestamptz | Created timestamp |
| updated_at       | timestamptz | Updated timestamp |

---

### **Activity Categories**
Predefined categories for activities.

| Field       | Type        | Description |
|-------------|-------------|-------------|
| id (PK)     | integer     | Unique identifier |
| name        | varchar(50) | Category name (unique) |
| description | text        | Category description |
| icon        | varchar(50) | Icon identifier |

---

### **Activity Images**
Additional images for activities.

| Field        | Type        | Description |
|--------------|-------------|-------------|
| id (PK)      | integer     | Unique identifier |
| activity_id (FK)| integer  | References `activities.id` |
| image_url    | varchar(255)| Image URL |
| caption      | text        | Image caption |
| uploaded_at  | timestamptz | Upload timestamp |

---

### **Applications**
Tracks student applications to activities.

| Field            | Type        | Description |
|------------------|-------------|-------------|
| id (PK)          | integer     | Unique identifier |
| activity_id (FK) | integer     | References `activities.id` |
| student_id (FK)  | integer     | References `users.id` |
| status           | varchar(20) | Application status (`pending`, `approved`, `rejected`, `cancelled`) |
| applied_at       | timestamptz | Application submission time |
| reviewed_at      | timestamptz | Review timestamp |
| reviewed_by (FK) | integer     | References `users.id` (reviewer) |
| rejection_reason | text        | Rejection reason (max 225 chars) |

**Unique constraint:** `(activity_id, student_id)`

---

### **Check-in Codes**
Daily check-in codes for activities.

| Field        | Type        | Description |
|--------------|-------------|-------------|
| id (PK)      | integer     | Unique identifier |
| activity_id (FK)| integer  | References `activities.id` |
| code         | varchar(6)  | 6-digit alphanumeric code |
| valid_date   | date        | Date code is valid |
| created_at   | timestamptz | Creation timestamp |

**Unique constraint:** `(activity_id, valid_date)`

---

### **Check-ins**
Attendance records for activities.

| Field             | Type        | Description |
|-------------------|-------------|-------------|
| id (PK)           | integer     | Unique identifier |
| activity_id (FK)  | integer     | References `activities.id` |
| student_id (FK)   | integer     | References `users.id` |
| attendance_status | varchar(20) | Status (`present`, `absent`) |
| checked_in_at     | timestamptz | Check-in timestamp |
| marked_absent_at  | timestamptz | Auto-marked absent timestamp |

**Unique constraint:** `(activity_id, student_id)`

---

### **Social Auth**
OAuth provider integration (Google, etc.).

| Field              | Type        | Description |
|--------------------|-------------|-------------|
| id (PK)            | integer     | Unique identifier |
| user_id (FK)       | integer     | References `users.id` |
| provider           | varchar(50) | Provider name (`google`, etc.) |
| provider_user_id   | varchar(255)| Provider's user ID |
| access_token       | text        | OAuth access token |
| refresh_token      | text        | OAuth refresh token |
| expires_at         | timestamptz | Token expiration |
| created_at         | timestamptz | Creation timestamp |

**Unique constraint:** `(provider, provider_user_id)`

---

### **Notifications**
User notifications system.

| Field                   | Type        | Description |
|-------------------------|-------------|-------------|
| id (PK)                 | integer     | Unique identifier |
| user_id (FK)            | integer     | References `users.id` |
| type                    | varchar(50) | Notification type |
| title                   | varchar(255)| Notification title |
| message                 | text        | Notification message |
| is_read                 | boolean     | Read status |
| created_at              | timestamptz | Creation timestamp |
| related_activity_id (FK)| integer     | References `activities.id` (optional) |
| related_application_id (FK)| integer  | References `applications.id` (optional) |

---

## 🔗 Relationships

### **One-to-One**
- `users` ↔ `student_profiles`: Each student user has one profile

### **One-to-Many**
- `users` → `activities`: Organizer creates many activities
- `users` → `applications`: Student has many applications
- `users` → `check_ins`: Student has many check-ins
- `users` → `notifications`: User receives many notifications
- `users` → `organization_members`: User can be member of multiple organizations
- `organizations` → `activities`: Organization hosts many activities
- `organizations` → `organization_members`: Organization has many members
- `activities` → `applications`: Activity receives many applications
- `activities` → `check_ins`: Activity has many attendance records
- `activities` → `check_in_codes`: Activity has daily codes
- `activities` → `activity_images`: Activity has multiple images

### **Many-to-Many** (through join tables)
- `users` ↔ `organizations`: Through `organization_members`
- `users` ↔ `activities`: Through `applications` (student applies)
- `users` ↔ `activities`: Through `check_ins` (attendance)

---

## 📌 Data Flow Examples

### **1. Student applies for an activity**
```
1. Student browses activities → GET /api/activities/list/
2. Student applies → POST /api/activities/applications/create/
   → Row created in `applications` with status `pending`
   → Notification created for organizer
```

### **2. Organizer reviews application**
```
1. Organizer views applications → GET /api/activities/{id}/applications/
2. Organizer approves → POST /api/activities/applications/{id}/review/
   → `applications.status` updated to `approved`
   → `applications.reviewed_at` and `reviewed_by` set
   → Notification created for student
```

### **3. Student checks in to activity**
```
1. Organizer gets today's code → GET /api/activities/{id}/checkin-code/
   → Auto-generates code in `check_in_codes` if not exists
2. Organizer displays code to students
3. Student enters code → POST /api/activities/{id}/checkin/
   → Validates: approved application, correct code, activity timing
   → Row created in `check_ins` with status `present`
   → `checked_in_at` timestamp recorded
```

### **4. Auto-mark absent students**
```
1. Activity ends (end_at timestamp passes)
2. Admin runs command: python manage.py mark_absent_students
   → Finds all approved applications without check-ins
   → Creates `check_ins` with status `absent`
   → Sets `marked_absent_at` timestamp
```

### **5. Student views their activities**
```
1. View all activities with application status:
   GET /api/activities/list/
   → Returns activities with `user_application_status` field
   
2. View only approved activities:
   GET /api/activities/my-approved-activities/
   → Filters activities where application status = `approved`
```

---

## 📝 Key Features & Conventions

### **Check-in System**
- ✅ One unique 6-digit code per activity per day
- ✅ Codes are case-insensitive (AN6813 = an6813)
- ✅ Students can only check in once per activity
- ✅ Check-in only allowed during activity time (start_at to end_at)
- ✅ Must have approved application to check in
- ✅ Auto-mark absent after activity ends

### **Application Workflow**
```
pending → approved/rejected/cancelled
```
- **pending**: Initial state after submission
- **approved**: Organizer accepts application
- **rejected**: Organizer declines (requires reason, max 225 chars)
- **cancelled**: Student cancels their own application

### **Activity Status**
```
open → closed/cancelled/completed
```
- **open**: Accepting applications
- **closed**: No longer accepting applications
- **cancelled**: Activity cancelled
- **completed**: Activity finished

### **Attendance Status**
```
present | absent
```
- **present**: Student checked in during activity
- **absent**: Student didn't check in (auto-marked)

### **Data Integrity**
- All timestamps use **`timestamptz`** (timezone-aware)
- Unique constraints prevent duplicate applications/check-ins
- Foreign key constraints maintain referential integrity
- Soft deletes via `is_active` flag on users

### **Security**
- Passwords stored as hashed values (never plain text)
- JWT tokens for API authentication
- OAuth tokens encrypted in database
- Role-based access control (student/organizer/admin)

---

## 🔍 Database Indexes

**Recommended indexes for performance:**

```sql
-- Users
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_student_id ON users(student_id);

-- Activities
CREATE INDEX idx_activities_status ON activities(status);
CREATE INDEX idx_activities_start_at ON activities(start_at);
CREATE INDEX idx_activities_organizer ON activities(organizer_id);
CREATE INDEX idx_activities_organization ON activities(organization_id);

-- Applications
CREATE INDEX idx_applications_activity ON applications(activity_id);
CREATE INDEX idx_applications_student ON applications(student_id);
CREATE INDEX idx_applications_status ON applications(status);

-- Check-ins
CREATE INDEX idx_checkins_activity ON check_ins(activity_id);
CREATE INDEX idx_checkins_student ON check_ins(student_id);
CREATE INDEX idx_checkins_status ON check_ins(attendance_status);

-- Check-in Codes
CREATE INDEX idx_checkin_codes_code ON check_in_codes(code);
CREATE INDEX idx_checkin_codes_date ON check_in_codes(valid_date);

-- Notifications
CREATE INDEX idx_notifications_user ON notifications(user_id);
CREATE INDEX idx_notifications_read ON notifications(is_read);
```

---

## 📊 Statistics & Aggregations

### **Student Statistics**
```sql
-- Total volunteer hours per student
SELECT student_id, SUM(total_hours) 
FROM student_profiles 
GROUP BY student_id;

-- Activities completed per student
SELECT student_id, COUNT(*) 
FROM check_ins 
WHERE attendance_status = 'present' 
GROUP BY student_id;
```

### **Activity Statistics**
```sql
-- Current participants per activity
SELECT activity_id, COUNT(*) 
FROM applications 
WHERE status = 'approved' 
GROUP BY activity_id;

-- Attendance rate per activity
SELECT activity_id,
  COUNT(CASE WHEN attendance_status = 'present' THEN 1 END) * 100.0 / 
  COUNT(*) as attendance_rate
FROM check_ins
GROUP BY activity_id;
```

---