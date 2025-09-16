# 📘 Database Schema

This page documents the database schema for **KU Volunteer**.  
The schema powers user management, student profiles, activities, applications, attendance tracking, and audit logs.

---

## 📊 Schema Diagram

<img width="1018" height="1050" alt="image" src="https://github.com/user-attachments/assets/7d0352d9-4eea-4f20-8534-5d0c6f5dcec9" />

---

## 🗂️ Tables & Entities

### **Users**
Stores all registered users (Admins, Organizations, Students).

| Field         | Type        | Description |
|---------------|------------|-------------|
| id (PK)       | integer    | Unique identifier |
| email         | varchar    | Login email (unique) |
| password_hash | varchar    | Encrypted password |
| first_name    | varchar    | First name |
| last_name     | varchar    | Last name |
| role          | varchar    | Role in system (`admin`, `organization`, `student`) |
| created_at    | timestamptz| Created timestamp |
| updated_at    | timestamptz| Updated timestamp |

---

### **Student Profile**
One-to-one extension of `users` for students.

| Field              | Type     | Description |
|--------------------|---------|-------------|
| user_id (FK)       | integer | References `users.id` |
| student_id_external| varchar | External student ID |
| graduation_year    | integer | Expected graduation year |

---

### **Activities**
Represents volunteer opportunities created by organizations/admins.

| Field          | Type        | Description |
|----------------|------------|-------------|
| id (PK)        | integer    | Unique identifier |
| organizer_id   | integer FK | References `users.id` |
| title          | varchar    | Activity title |
| description    | text       | Details of the activity |
| start_at       | timestamptz| Start time |
| end_at         | timestamptz| End time |
| location       | varchar    | Location |
| max_participants| int       | Maximum participants |
| status         | varchar    | Workflow state (`draft`, `pending`, `approved`, `rejected`) |
| hours_awarded  | numeric(5,2)| Volunteer hours awarded |
| created_at     | timestamptz| Created timestamp |
| updated_at     | timestamptz| Updated timestamp |

---

### **Categories**
List of categories to classify activities.

| Field | Type     | Description |
|-------|---------|-------------|
| id (PK) | integer | Unique identifier |
| name    | varchar | Category name |

---

### **Activity Category Map**
Join table for many-to-many between `activities` and `categories`.

| Field        | Type     | Description |
|--------------|---------|-------------|
| activity_id (FK) | integer | References `activities.id` |
| category_id (FK) | integer | References `categories.id` |

---

### **Applications**
Tracks students applying to activities.

| Field        | Type        | Description |
|--------------|------------|-------------|
| id (PK)      | integer    | Unique identifier |
| activity_id  | integer FK | References `activities.id` |
| student_id   | integer FK | References `users.id` |
| status       | varchar    | `pending`, `approved`, `rejected` |
| submitted_at | timestamptz| Submission time |
| decision_at  | timestamptz| Decision time |
| decision_by  | integer FK | References `users.id` |
| notes        | text       | Optional comments |

---

### **Attendance**
Logs attendance for participants.

| Field        | Type        | Description |
|--------------|------------|-------------|
| id (PK)      | integer    | Unique identifier |
| activity_id  | integer FK | References `activities.id` |
| student_id   | integer FK | References `users.id` |
| check_in_at  | timestamptz| Check-in time |
| check_out_at | timestamptz| Check-out time |
| method       | varchar    | How attendance was recorded (manual, QR, etc.) |
| verified     | bool       | Whether attendance is verified |
| verified_by  | integer FK | References `users.id` |
| verified_at  | timestamptz| Verification timestamp |

---

### **Audit Events**
Keeps a history of system actions for traceability.

| Field      | Type        | Description |
|------------|------------|-------------|
| id (PK)    | integer    | Unique identifier |
| actor_id   | integer FK | References `users.id` (who performed action) |
| action     | varchar    | e.g., `create_activity`, `approve_application` |
| target_type| varchar    | Entity type (e.g., `activity`, `user`) |
| target_id  | integer    | Target entity ID |
| metadata   | jsonb      | Extra details |
| created_at | timestamptz| Timestamp |

---

## 🔗 Relationships

- **Users ↔ Student Profile**: one-to-one  
- **Users ↔ Activities**: one-to-many (organizer)  
- **Activities ↔ Categories**: many-to-many (via `activity_category_map`)  
- **Activities ↔ Applications**: one-to-many  
- **Activities ↔ Attendance**: one-to-many  
- **Users ↔ Applications / Attendance**: student participation  
- **Audit Events**: logs actions performed on any entity  

---

## 📌 Data Flow Examples

1. **Student applies for an activity**  
   → Row created in `applications` with status `pending`.

2. **Admin approves application**  
   → `applications.status` updated to `approved`, log added to `audit_events`.

3. **Student attends event**  
   → Row in `attendance`, later verified by staff.

---

## 📝 Conventions

- All timestamps use **`timestamptz`** for timezone consistency.  
- Audit log ensures traceability for sensitive actions.  

---
