# Requirements Document

## Introduction

The Employee Profile Page is a dedicated, persistent profile view for job seekers on ReadyMD — similar to Naukri.com's profile page. It replaces the one-time setup flow with a full, always-accessible profile page reachable by clicking the avatar ("SK") in the navbar. The page displays all profile sections (personal info, photo, resume, work experience, education, certifications, skills, salary preferences) in a structured, readable layout with inline edit capability for each section.

## Glossary

- **Employee**: A job-seeking healthcare professional registered on ReadyMD
- **Profile Page**: The persistent `/profile` route showing the employee's complete profile
- **Profile Section**: A distinct card on the profile page (e.g. Personal Info, Experience, Education)
- **Inline Edit**: Editing a section in-place on the profile page without navigating away
- **Profile Completion Score**: A percentage (0–100) reflecting how many profile sections are filled
- **Avatar**: The circular initials badge in the navbar representing the logged-in employee
- **AppContext**: The React context that holds the current user's data
- **LocalStorage**: Browser storage used to persist profile data between sessions

## Requirements

### Requirement 1

**User Story:** As an employee, I want to access my profile page by clicking my avatar in the navbar, so that I can view and manage my complete profile from anywhere in the app.

#### Acceptance Criteria

1. WHEN an employee clicks the avatar in the employee navbar, THE Profile Page SHALL navigate to `/profile`
2. WHEN the Profile Page loads, THE Profile Page SHALL display the employee's name, profession, location, and profile photo prominently at the top
3. WHEN the Profile Page loads, THE Profile Page SHALL display a profile completion score as a percentage with a progress bar
4. WHEN the profile photo is set, THE Profile Page SHALL display the actual photo in the avatar; IF no photo is set, THE Profile Page SHALL display the initials derived from the employee's name

---

### Requirement 2

**User Story:** As an employee, I want to view all my profile sections on one page, so that I can see my complete professional profile at a glance.

#### Acceptance Criteria

1. WHEN the Profile Page loads, THE Profile Page SHALL display a Personal Info section containing full name, email, phone number, city, and date of birth
2. WHEN the Profile Page loads, THE Profile Page SHALL display a Work Experience section listing each experience entry with job title, hospital, department, employment type, dates, and description
3. WHEN the Profile Page loads, THE Profile Page SHALL display an Education section listing each qualification with degree, institution, specialisation, and year of passing
4. WHEN the Profile Page loads, THE Profile Page SHALL display a Certifications & Licenses section listing each certification with license type, registration number, issuing authority, and validity date
5. WHEN the Profile Page loads, THE Profile Page SHALL display a Skills & Preferences section showing selected skills as tags and preferred job type, city, and remote preference
6. WHEN the Profile Page loads, THE Profile Page SHALL display a Salary & Preferences section showing current salary, expected salary, notice period, and relocation preference
7. WHEN the Profile Page loads, THE Profile Page SHALL display a Resume section showing the uploaded resume filename with a download affordance, or an upload prompt if none is uploaded

---

### Requirement 3

**User Story:** As an employee, I want to edit each profile section inline, so that I can update my information without leaving the profile page.

#### Acceptance Criteria

1. WHEN an employee clicks the edit icon on any profile section, THE Profile Page SHALL replace that section's display view with an editable form
2. WHEN an employee clicks "Save" on an edited section, THE Profile Page SHALL persist the updated data to AppContext and LocalStorage and return to the display view
3. WHEN an employee clicks "Cancel" on an edited section, THE Profile Page SHALL discard changes and return to the display view without modifying stored data
4. WHILE a section is in edit mode, THE Profile Page SHALL disable the edit buttons on all other sections
5. WHEN an employee saves the Personal Info section, THE Profile Page SHALL update the name displayed in the navbar avatar initials

---

### Requirement 4

**User Story:** As an employee, I want to upload or change my profile photo directly from the profile page, so that I can keep my photo up to date.

#### Acceptance Criteria

1. WHEN an employee clicks the profile photo area, THE Profile Page SHALL open a file picker accepting JPG and PNG files
2. WHEN a valid image file is selected, THE Profile Page SHALL display the image as the profile photo and persist it to LocalStorage
3. IF an employee uploads a file that is not JPG or PNG, THEN THE Profile Page SHALL display an error message and reject the file
4. WHEN an employee clicks "Remove photo", THE Profile Page SHALL clear the profile photo and revert to the initials avatar

---

### Requirement 5

**User Story:** As an employee, I want the profile completion score to update dynamically, so that I know exactly what is missing from my profile.

#### Acceptance Criteria

1. WHEN any profile section is saved with new data, THE Profile Page SHALL recalculate and update the profile completion score immediately
2. WHEN all profile sections contain data, THE Profile Page SHALL display the completion score as 100% and show a "Profile complete" message
3. WHEN the Profile Page loads, THE Profile Page SHALL display a checklist or indicator showing which sections are complete and which are incomplete
