# 📘 Database Schema

This page documents the database schema for **KU Volunteer**.

---

## 📊 Schema Diagram
<img width="1466" height="1116" alt="Untitled (2)" src="https://github.com/user-attachments/assets/81a6f790-0be4-4d49-9888-e4797f176f0c" />


---

## 🗂️ Tables & Entities

## Users
Stores all users in the system.

| Field | Type | Description |
|-------|-------|-------------|
| id (PK) | integer | Unique identifier |
| email | varchar(255) | User email (unique) |
| password | varchar(128) | Encrypted password |
| title | varchar(255) | Title (Mr/Ms/etc.) |
| first_name | varchar(150) | First name |
| last_name | varchar(150) | Last name |
| role | varchar(20) | student / organizer / admin |
| profile_picture | varchar(255) | Profile image URL |
| created_at | datetime | Created timestamp |
| updated_at | datetime | Updated timestamp |
| is_active | boolean | Active flag |
| is_staff | boolean | Staff flag |
| is_superuser | boolean | Superuser flag |

---


## Student Profiles
1:1 relationship with Users.

| Field | Type | Description |
|-------|-------|-------------|
| id (PK) | integer | Unique identifier |
| user_id (FK) | integer | References users.id |
| external_student_id | varchar(20) | External student ID |
| year | integer | Study year |
| faculty | varchar(150) | Faculty |
| major | varchar(150) | Major |

---

## Organizations Profiles

| Field | Type | Description |
|-------|-------|-------------|
| id (PK) | integer | Unique identifier |
| user_id (FK) | integer | Owner (references users.id) |
| organization_type | varchar(255) | Type |
| organization_name | varchar(255) | Name |
---

## Activities
Volunteer activity information.

| Field | Type | Description |
|--------|--------|------------|
| id (PK) | integer | Identifier |
| title | varchar(255) | Title |
| description | text | Description |
| location | varchar(255) | Location |
| start_at | timestamptz | Start time |
| end_at | timestamptz | End time |
| max_participants | integer | Maximum participants |
| status | varchar(20) | open / closed / cancelled / completed |
| category | varchar(50) | Category |
| organizer_id (FK) | integer | User organizer |
| organization_id (FK) | integer | Organization profile |
| created_at | timestamptz | Created time |
| updated_at | timestamptz | Updated time |
| cover_image | varchar(255) | Cover image URL |

---
## Activity Categories

| Field | Type | Description |
|-------|-------|-------------|
| id (PK) | integer | Identifier |
| name | varchar(50) | Category name |
| description | text | Description |
| icon | varchar(50) | Icon path |

---
## Activity Images

| Field | Type | Description |
|-------|-------|-------------|
| id (PK) | integer | Identifier |
| activity_id (FK) | integer | References activities.id |
| image_url | varchar(255) | Image URL |
| caption | text | Caption |
| uploaded_at | timestamptz | Timestamp |

---
## Applications
Students apply for activities.

| Field | Type | Description |
|--------|--------|-------------|
| id (PK) | integer | Identifier |
| activity_id (FK) | integer | Activity |
| student_id (FK) | integer | User(Student) |
| status | varchar(20) | pending / approved / rejected / cancelled |
| applied_at | timestamptz | Applied timestamp |
| reviewed_at | timestamptz | Reviewed timestamp |
| reviewed_by (FK) | integer | Reviewer user |
| rejection_reason | text | Reason |

---
## Check-in Codes
Unique check-in codes generated per day.

| Field | Type | Description |
|--------|--------|-------------|
| id (PK) | integer | Identifier |
| activity_id (FK) | integer | References activities.id |
| code | varchar(6) | 6-digit code |
| valid_date | date | Date valid for |
| created_at | timestamptz | Created time |

---
## Check-ins
Attendance records per student per activity.

| Field | Type | Description |
|--------|--------|-------------|
| id (PK) | integer | Identifier |
| activity_id (FK) | integer | Activity |
| student_id (FK) | integer | User(Student) |
| attendance_status | varchar(20) | present / absent |
| checked_in_at | timestamptz | Timestamp |
| marked_absent_at | timestamptz | Auto absent |
---
## Social Auth
For OAuth connections.

| Field | Type | Description |
|--------|--------|-------------|
| id (PK) | integer | Identifier |
| user_id (FK) | integer | User |
| provider | varchar(50) | google / facebook |
| provider_user_id | varchar(255) | Provider UID |
| access_token | text | Token |
| refresh_token | text | Token |
| expires_at | timestamptz | Expiration |
| created_at | timestamptz | Timestamp |
---

## 🔗 Entity Relationships

users
 ├── 1—1 student_profiles
 ├── 1—N organizations_profiles
 ├── 1—N activities (as organizer)
 ├── 1—N applications (as student)
 ├── 1—N applications (as reviewer)
 ├── 1—N check_ins
 ├── 1—N social_auth

organizations_profiles
 └── 1—N activities

activities
 ├── N—N users (via applications)
 ├── N—N users (via check_ins)
 ├── 1—N applications
 ├── 1—N check_ins
 ├── 1—N check_in_codes
 └── 1—N activity_images

activity_categories  
 └── (no FK relations)

applications
 ├── N—1 users (student)
 ├── N—1 users (reviewer)
 └── N—1 activities

check_ins
 ├── N—1 users
 └── N—1 activities

check_in_codes
 └── N—1 activities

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