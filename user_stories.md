# User Story Template

**Title:**
_As a [user role], I want [feature/goal], so that [reason]._

**Acceptance Criteria:**
1. [Criteria 1]
2. [Criteria 2]
3. [Criteria 3]

**Priority:** [High/Medium/Low]
**Story Points:** [Estimated Effort in Points]
**Notes:**
- [Additional information or edge cases]

---

## Admin User Stories

**Title:**
_As an admin, I want to log into the portal with my username and password, so that I can manage the platform securely._

**Acceptance Criteria:**
1. The admin can open a login page and submit a username and password.
2. Valid credentials return a session/JWT token and redirect the admin to the admin dashboard.
3. Invalid credentials show an "Invalid username or password" message and no token is issued.

**Priority:** High
**Story Points:** 3
**Notes:**
- Passwords must be stored hashed, never in plain text.
- Lock or throttle the account after 5 consecutive failed attempts.

---

**Title:**
_As an admin, I want to log out of the portal, so that no one else can use my session on a shared computer._

**Acceptance Criteria:**
1. A "Log out" option is visible on every admin page.
2. Selecting it invalidates the session/token and returns the admin to the login page.
3. Using the browser back button after logout does not expose any admin page.

**Priority:** High
**Story Points:** 2
**Notes:**
- Session should also expire automatically after 30 minutes of inactivity.

---

**Title:**
_As an admin, I want to add a new doctor to the portal, so that patients can find and book appointments with them._

**Acceptance Criteria:**
1. The admin can open an "Add doctor" form with name, email, specialization, contact number and available time slots.
2. Submitting a valid form saves the doctor and shows a success confirmation.
3. Mandatory fields and a unique email are validated, and errors are shown inline.

**Priority:** High
**Story Points:** 5
**Notes:**
- Reject a duplicate email with a clear message.
- The new doctor receives login credentials by email.

---

**Title:**
_As an admin, I want to delete a doctor's profile from the portal, so that doctors who have left the clinic are no longer bookable._

**Acceptance Criteria:**
1. The admin can select a doctor from the list and choose "Delete".
2. A confirmation dialog appears before the deletion is performed.
3. After deletion the doctor no longer appears in search results or booking screens.

**Priority:** Medium
**Story Points:** 3
**Notes:**
- Decide between soft delete and hard delete; existing appointment history must be preserved.
- Warn the admin if the doctor still has upcoming appointments.

---

**Title:**
_As an admin, I want to run a stored procedure in the MySQL CLI to get the number of appointments per month, so that I can track the clinic's usage over time._

**Acceptance Criteria:**
1. A stored procedure (for example get_appointments_per_month) exists in the clinic database.
2. Running it from the MySQL CLI returns one row per month with the month and the appointment count.
3. Months with no appointments are reported as zero rather than being skipped.

**Priority:** Medium
**Story Points:** 3
**Notes:**
- Results should be ordered chronologically.
- Useful as the basis for a later reporting dashboard.

---

## Patient User Stories

**Title:**
_As a patient, I want to view a list of doctors without logging in, so that I can explore my options before registering._

**Acceptance Criteria:**
1. The public home page lists doctors with name, specialization and available time slots.
2. The list can be filtered or searched by specialization and by name.
3. Booking an appointment from this page prompts the visitor to log in or sign up.

**Priority:** High
**Story Points:** 3
**Notes:**
- Do not expose doctors' personal contact details to anonymous visitors.

---

**Title:**
_As a patient, I want to sign up using my email and password, so that I can book appointments online._

**Acceptance Criteria:**
1. The sign-up form captures name, email, password and phone number.
2. The email must be unique and in a valid format; the password must meet the minimum strength rules.
3. On success the account is created and the patient is taken to the login page or signed in directly.

**Priority:** High
**Story Points:** 5
**Notes:**
- Show a clear message if the email is already registered.
- Consider email verification as a follow-up story.

---

**Title:**
_As a patient, I want to log into the portal, so that I can manage my bookings._

**Acceptance Criteria:**
1. The patient can log in with the registered email and password.
2. Valid credentials return a token and open the patient dashboard.
3. Invalid credentials show an error without revealing which field was wrong.

**Priority:** High
**Story Points:** 3
**Notes:**
- Offer a "Forgot password" link on the login screen.

---

**Title:**
_As a patient, I want to log out of the portal, so that my medical information stays private._

**Acceptance Criteria:**
1. A "Log out" option is available from the patient dashboard.
2. Selecting it invalidates the token and returns the patient to the home page.
3. Protected pages are not reachable after logout.

**Priority:** High
**Story Points:** 2
**Notes:**
- The session should expire automatically after a period of inactivity.

---

**Title:**
_As a patient, I want to book an hour-long appointment with a doctor, so that I can consult them at a time that suits me._

**Acceptance Criteria:**
1. A logged-in patient can pick a doctor, a date and an available one-hour slot.
2. Confirming the booking saves the appointment and shows a confirmation with the details.
3. A slot that is already booked cannot be selected and double booking is rejected.

**Priority:** High
**Story Points:** 8
**Notes:**
- Appointment duration is fixed at one hour.
- Past dates and times must not be selectable.

---

**Title:**
_As a patient, I want to view my upcoming appointments, so that I can prepare for them in advance._

**Acceptance Criteria:**
1. The dashboard lists all future appointments with doctor name, specialization, date and time.
2. Appointments are sorted with the nearest one first.
3. A patient with no upcoming appointments sees a friendly empty-state message.

**Priority:** Medium
**Story Points:** 3
**Notes:**
- Past appointments belong in a separate history view.
- A patient must only ever see their own appointments.

---

## Doctor User Stories

**Title:**
_As a doctor, I want to log into the portal, so that I can manage my appointments._

**Acceptance Criteria:**
1. The doctor can log in with the email and password issued by the admin.
2. Valid credentials return a token and open the doctor dashboard.
3. Invalid credentials show an error message and access is denied.

**Priority:** High
**Story Points:** 3
**Notes:**
- A doctor's token must not grant access to admin endpoints.

---

**Title:**
_As a doctor, I want to log out of the portal, so that my patients' data is protected when I step away._

**Acceptance Criteria:**
1. A "Log out" option is available on every doctor page.
2. Selecting it invalidates the token and returns the doctor to the login page.
3. Doctor pages cannot be reopened from the browser history after logout.

**Priority:** High
**Story Points:** 2
**Notes:**
- Especially important on shared clinic workstations.

---

**Title:**
_As a doctor, I want to view my appointment calendar, so that I can plan my working day._

**Acceptance Criteria:**
1. The dashboard shows the doctor's appointments in a day, week and month view.
2. Each entry shows the patient name, date and time slot.
3. Only the logged-in doctor's own appointments are shown.

**Priority:** High
**Story Points:** 5
**Notes:**
- Default the calendar to today's date.

---

**Title:**
_As a doctor, I want to mark my unavailability, so that patients can only book the slots I am actually free for._

**Acceptance Criteria:**
1. The doctor can block a full day or specific time slots.
2. Blocked slots disappear from the patient booking screen immediately.
3. Blocking a slot that already has an appointment is prevented, with a prompt to cancel or reschedule it first.

**Priority:** High
**Story Points:** 5
**Notes:**
- Supporting recurring unavailability, such as every Friday afternoon, would be a useful enhancement.

---

**Title:**
_As a doctor, I want to update my profile with my specialization and contact information, so that patients have up-to-date details._

**Acceptance Criteria:**
1. The doctor can edit specialization, contact number, email and a short biography.
2. Saving validates the fields and shows a success confirmation.
3. The updated details appear in the public doctor list.

**Priority:** Medium
**Story Points:** 3
**Notes:**
- A doctor must not be able to edit another doctor's profile.

---

**Title:**
_As a doctor, I want to view the patient details for my upcoming appointments, so that I can prepare for each consultation._

**Acceptance Criteria:**
1. Selecting an appointment opens the patient's name, age, contact details and reason for the visit.
2. Details are only visible for appointments belonging to the logged-in doctor.
3. An audit entry records each time patient details are opened.

**Priority:** Medium
**Story Points:** 5
**Notes:**
- Show only the minimum information needed for the consultation.
