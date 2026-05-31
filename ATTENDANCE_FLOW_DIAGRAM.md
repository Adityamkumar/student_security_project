# Attendance System Flow Diagram

## 🎯 System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    ATTENDANCE SYSTEM FLOW                       │
└─────────────────────────────────────────────────────────────────┘

┌────────────────────┐
│   RFID Reader      │  Student scans RFID tag
│   (Hardware)       │
└──────────┬─────────┘
           │ POST /api/attendance/mark
           │ { rfidTag: "RF12345" }
           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     BACKEND API SERVER                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ 1. Find Student by RFID Tag                              │  │
│  │ 2. Update isPresent = true                               │  │
│  │ 3. Create/Update Attendance Record                       │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────┬───────────────────────────────────────────┬──────────┘
           │                                            │
           ▼                                            ▼
┌──────────────────┐                          ┌──────────────────┐
│  MongoDB         │                          │  Frontend        │
│  ┌───────────┐   │                          │  Attendance Page │
│  │Students   │   │                          └──────────────────┘
│  │-isPresent │   │
│  └───────────┘   │
│  ┌───────────┐   │
│  │Attendance │◄──┼────────────────────────┐
│  │Records    │   │                        │
│  └───────────┘   │                        │
└──────────────────┘                        │
         ▲                                   │
         │                                   ▼
         │                          ┌──────────────────┐
         │                          │  Midnight Scheduler│
         │                          │  (00:00 Daily)    │
         │                          └─────────┬─────────┘
         │                                    │
         │                                    │
         │        ┌───────────────────────────┘
         │        │
         │        ▼
         │  ┌────────────────────────────────┐
         │  │  Check all students            │
         │  │  for yesterday's attendance    │
         │  └────────────────────────────────┘
         │        │
         │        ▼
         │  ┌────────────────────────────────┐
         │  │  For students without          │
         │  │  'present' record:             │
         │  │  Create 'absent' record        │
         │  └────────────────────────────────┘
         │        │
         │        ▼
         └────────┘
    ┌──────────────────────┐
    │  Create Absent Record │
    │  Reset isPresent      │
    │  Ready for next day   │
    └──────────────────────┘
```

## 📅 Daily Cycle

```
┌─────────────────────────────────────────────────────────────────┐
│                        DAY 1 (8:00 AM - 11:59 PM)               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Student 1: RFID Scan at 8:30 AM                              │
│    ├─> Create: { status: "present", timestamp: "08:30 AM" }   │
│    └─> Update: student.isPresent = true                        │
│                                                                 │
│  Student 2: RFID Scan at 8:45 AM                              │
│    ├─> Create: { status: "present", timestamp: "08:45 AM" }   │
│    └─> Update: student.isPresent = true                        │
│                                                                 │
│  Student 3: No Scan                                            │
│    └─> student.isPresent = false                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
         ┌─────────────────────────────────────┐
         │     MIDNIGHT (00:00)                 │
         │     Scheduler Triggers               │
         └─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Scheduler Actions                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FOR EACH STUDENT:                                             │
│                                                                 │
│    Check attendance records for yesterday                      │
│                                                                 │
│    IF no 'present' record:                                     │
│      ├─> Create: { status: "absent", date: yesterday }        │
│      └─> Log: "Marked Student X as absent"                    │
│                                                                 │
│    RESET: student.isPresent = false                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                   DAY 2 (Ready for New Day)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✅ Yesterday's absent records created                         │
│  ✅ All students' isPresent reset to false                     │
│  ✅ System ready for new attendance marks                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 🔄 RFID Scan Flow

```
┌──────────────┐
│ RFID Reader  │
│ Detects Tag  │
└──────┬───────┘
       │
       │ Reads: "RF12345"
       │
       ▼
┌─────────────────────────┐
│ POST /api/attendance/    │
│        mark             │
│                         │
│ Body: {                 │
│   "rfidTag": "RF12345"  │
│ }                       │
└──────┬──────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│  Backend Processing                 │
├─────────────────────────────────────┤
│                                     │
│  1. Search Student by RFID          │
│     Student.findOne({ rfidTag })    │
│                                     │
│  2. Check if already marked today   │
│     Attendance.findOne({            │
│       studentId, date: today        │
│     })                              │
│                                     │
│  3. Create or Update Record         │
│     ┌────────────────────────────┐ │
│     │ IF record exists:          │ │
│     │   Update status="present"  │ │
│     │ ELSE:                       │ │
│     │   Create new record        │ │
│     └────────────────────────────┘ │
│                                     │
│  4. Update Student                  │
│     student.isPresent = true        │
│     await student.save()            │
│                                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌───────────────────────────────┐
│  Response to RFID Reader       │
│                                │
│  {                             │
│    "success": true,            │
│    "studentName": "Aditya",    │
│    "timestamp": "08:30 AM"    │
│  }                             │
└───────────────────────────────┘
```

## 📊 Frontend View Flow

```
┌──────────────────────────────────────┐
│   Admin Opens Attendance Page        │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│   Select Date Picker                 │
│   Choose: 2025-01-23                 │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│   GET /api/attendance/daily          │
│   ?date=2025-01-23                   │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│   Backend Queries Database           │
│                                     │
│   1. Get all active students        │
│   2. Get attendance records         │
│      for selected date              │
│   3. Match students with records    │
│   4. Mark absent if no record       │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│   Display Results                    │
│                                     │
│   Statistics:                        │
│   ├─ Total: 100                      │
│   ├─ Present: 85                     │
│   ├─ Absent: 13                      │
│   └─ Percentage: 87%                 │
│                                     │
│   Table:                             │
│   ├─ All students listed             │
│   ├─ Color-coded status              │
│   ├─ Timestamp displayed             │
│   └─ Department & Section shown      │
└──────────────────────────────────────┘
```

## 🗄️ Database Schema

```
┌────────────────────────────────────────────────────────┐
│                   STUDENTS Collection                  │
├────────────────────────────────────────────────────────┤
│  _id: ObjectId                                         │
│  name: "Aditya Kumar"                                  │
│  studentId: "STU001"                                   │
│  rfidTag: "RF12345"                                    │
│  section: "A"                                          │
│  department: "CSE"                                     │
│  isActive: true                                        │
│  isPresent: true ⭐ NEW                                 │
│  ...other fields...                                    │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│                ATTENDANCE Collection                    │
├────────────────────────────────────────────────────────┤
│  _id: ObjectId                                         │
│  studentId: ObjectId (ref: Student)                    │
│  studentName: "Aditya Kumar"                           │
│  rfidTag: "RF12345"                                    │
│  timestamp: "2025-01-23T08:30:00.000Z"               │
│  date: "2025-01-23"                                   │
│  status: "present" | "absent" | "late"                │
│  entryType: "rfid" | "manual" | "system"             │
│  location: "Main Gate"                                │
│  notes: ""                                            │
└────────────────────────────────────────────────────────┘
```

## ⏰ Scheduler Timeline

```
00:00 ────────────────────────────── 23:59:59
 │                                         │
 ├─ Scheduler Runs                        │
 │  - Check yesterday                     │
 │  - Mark absent students                │
 │  - Reset all isPresent                 │
 │                                        │
 │  Students can scan                    │
 │  throughout the day                   │
 │                                        │
 ▼                                        ▼
Next Midnight                           Next Day
```

## 🎯 Key Features

### ✅ Automatic Attendance Tracking
- Students marked present when RFID scanned
- `isPresent` field tracks real-time status
- Automatic reset at midnight

### ✅ Automatic Absent Marking
- Scheduler checks all students at midnight
- Marks absent if no present record exists
- Complete history preserved

### ✅ Historical Records
- Every student has a record for every day
- Present, Absent, or Late status recorded
- Full timestamp information
- Never lose data

### ✅ Frontend Display
- Date picker for any historical date
- Complete student information
- Color-coded status badges
- Real-time statistics

---

**System Design**: Complete attendance tracking with automatic absent marking
**Status**: Production Ready ✅




