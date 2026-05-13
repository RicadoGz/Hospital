# Patient Booking Flow Plan

## 1. Project Goal

Build a simple patient booking flow for Vero Scribe work sample.

The goal is not to build a full production system.

The goal is to show:

1. Clear product flow
2. Clean code structure
3. Good user experience
4. Reliable booking status logic
5. Simple technical decisions
6. Clear README communication

## 2. Tech Stack

Recommended stack:

1. Next.js
2. TypeScript
3. React
4. Local mock data first
5. Optional later: SQLite or JSON file storage

Reason:

Next.js can handle both frontend pages and backend API routes in one project. This makes the project easier to run, review, and explain.

## 3. Main Features

## 3.1 Patient Booking Flow

The patient should be able to:

1. See a list of physicians
2. Select one physician
3. See available appointment times for that physician
4. Select one appointment time
5. Fill in patient details
6. Submit a booking request
7. See a success message after submitting

Patient form fields:

1. Patient name
2. Email
3. Phone
4. Reason for visit

New booking status should be:

```txt
pending
3.2 Available Appointment Times

Each physician should have mock available time slots.

The patient should only see available times for the selected physician.

A time slot should not be bookable twice.

3.3 Admin or Physician View

The admin should be able to:

See upcoming bookings
See patient name
See physician name
See appointment time
See reason for visit
See booking status
Confirm a pending booking
Cancel a pending or confirmed booking

Booking statuses:

pending
confirmed
cancelled
4. Data Model
4.1 Physician
type Physician = {
  id: string;
  name: string;
  specialty: string;
  bio: string;
};
4.2 Availability Slot
type AvailabilitySlot = {
  id: string;
  physicianId: string;
  startTime: string;
  endTime: string;
  isBooked: boolean;
};
4.3 Booking
type Booking = {
  id: string;
  physicianId: string;
  slotId: string;
  patientName: string;
  patientEmail: string;
  patientPhone: string;
  reason: string;
  status: "pending" | "confirmed" | "cancelled";
  createdAt: string;
};
5. Page Plan
5.1 Patient Page

Path:

/

Sections:

Page title
Physician list
Available time slots
Patient details form
Submit button
Success or error message

Flow:

Choose physician
Choose time
Enter patient details
Submit booking
Show success message
5.2 Admin Page

Path:

/admin

Sections:

Page title
Booking list
Status badge
Confirm button
Cancel button
6. API Plan

If using API routes, create these endpoints.

6.1 Get Physicians
GET /api/physicians

Return all physicians.

6.2 Get Available Slots
GET /api/slots?physicianId=1

Return available slots for one physician.

6.3 Create Booking
POST /api/bookings

Create a new booking.

Validation:

Physician must exist
Slot must exist
Slot must not already be booked
Patient name is required
Email is required
Reason for visit is required

Default status:

pending
6.4 Get Bookings
GET /api/bookings

Return all bookings for admin view.

6.5 Update Booking Status
PATCH /api/bookings/:id

Allow admin to update status.

Allowed updates:

pending to confirmed
pending to cancelled
confirmed to cancelled

Do not allow:

cancelled to confirmed
7. Product Decisions
7.1 Why new bookings start as pending

In a real clinic, a patient request may need staff or physician review before it is fully confirmed.

So the first status should be pending.

7.2 Why there is no full login system

The exercise does not require full authentication.

A simple admin page is enough to show the physician or admin workflow.

7.3 Why cancelled bookings are kept

Cancelled bookings should still be visible for clinic review and record keeping.

7.4 Why time slots are locked after booking

The system should prevent two patients from booking the same physician at the same time.

8. Build Order
Step 1: Create project

Create the Next.js TypeScript project.

Expected result:

Project runs locally with npm run dev
Step 2: Add mock data

Create mock physicians and time slots.

Expected result:

The app has sample doctors and appointment times
Step 3: Build patient page

Build the main booking flow.

Expected result:

Patient can select physician, select time, fill form, and submit booking
Step 4: Add booking creation logic

Create booking object with pending status.

Expected result:

A booking is created after form submission
Step 5: Build admin page

Create admin view to show bookings.

Expected result:

Admin can see upcoming bookings
Step 6: Add status actions

Add confirm and cancel buttons.

Expected result:

Admin can update booking status
Step 7: Add validation and error states

Add simple form validation and clear error messages.

Expected result:

User cannot submit incomplete or invalid booking request
Step 8: Polish UI

Improve spacing, mobile view, status badges, and empty states.

Expected result:

The app feels clean and easy to use
Step 9: Write README

README should include:

How to run the project
What was built
Key technical decisions
Key product decisions
What could be improved with more time
9. Minimum Version

The minimum version must include:

Patient can choose a physician
Patient can choose an available time
Patient can enter details and reason for visit
Patient can submit booking request
Booking starts as pending
Admin can see bookings
Admin can confirm or cancel bookings
README explains how to run and what was built
10. Nice To Have

Only add these after the minimum version works:

Status filter on admin page
Better mobile design
Search or filter physicians
Better empty state
Better success screen
Local database
Simple tests
Better API error handling
11. What Not To Build

Do not spend time on:

Full authentication
Payment system
Insurance logic
Real calendar integration
Real clinical data
Production deployment
Complex role based permissions
12. Final Delivery Checklist

Before submitting, check:

Project runs with README instructions
Patient flow works
Admin flow works
Booking status logic works
Form validation works
No obvious console errors
Code is easy to read
README is clear
GitHub repo is public or accessible
GitHub link is ready to send