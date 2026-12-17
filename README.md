Blood Donor Finder

A web-based prototype designed to help users identify potential blood donors through blood group compatibility and preliminary donor eligibility checks.

Features

- Donor registration interface
- Blood request system
- Blood group compatibility matching
- Preliminary donor eligibility checks
- Dashboard and simulated alerts

Technologies Used

- HTML
- CSS
- JavaScript
- Browser Local Storage

## Project Status

Blood Donor Finder is currently a frontend prototype with simulated donor, hospital, request, matching and alert data.

Supabase is integrated for user authentication and personal donor profile storage. Real-time donor discovery, blood request management, matching and notifications are planned for future development.

## MVP

The first usable version of Blood Donor Finder will include:

1. **Donor Registration:** Users can register as blood donors and provide their details.
2. **Profile & Availability:** Donors can edit their profiles and update their donation availability.
3. **Donor Search:** Requesters can search for donors using blood group and city.
4. **Contact Request:** Requesters can send blood donation requests to compatible donors.
5. **Request Approval:** Donors can approve or decline incoming requests.

## Database Schema

### Table: `profiles`

Stores donor profile information.

| Column | Type | Description | Visibility |
|---|---|---|---|
| id | UUID | Unique user ID linked to Supabase Auth | PRIVATE |
| full_name | TEXT | Donor's full name | PUBLIC |
| blood_group | TEXT | Donor's blood group | PUBLIC |
| age | INTEGER | Donor's age | PRIVATE |
| weight_kg | NUMERIC(5,2) | Donor's weight | PRIVATE |
| city | TEXT | Donor's city | PUBLIC |
| available_to_donate | BOOLEAN | Donor's availability | PUBLIC |
| created_at | TIMESTAMPTZ | Profile creation timestamp | PRIVATE |