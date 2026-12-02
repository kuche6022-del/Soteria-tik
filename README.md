# Soteria School Attendance

A responsive, Supabase-backed attendance portal for Soteria Business School.

## Features
- Secure email/password sign-in for administrators and students
- Student self-registration with name, matric/registration number, department and class
- Admin-only attendance marking: Present, Absent, Late or Excused
- Student view of their own attendance history and attendance rate
- Online records shared between devices through Supabase
- Mobile-responsive interface

## Open / deploy
The site is a static app. Open `index.html` for a quick local preview (online authentication requires internet access).

To publish on Render:
1. Open the Render dashboard and create or update a **Static Site** connected to this repository.
2. Build command: leave blank.
3. Publish directory: `.`
4. Deploy the latest commit.

If your existing Render/Cloudflare deployment is connected to this GitHub repository, it should redeploy after the latest commit.

## Supabase setup
This site is already configured with the Soteria project URL and its **publishable** browser key. No service-role/secret key is stored in the website.

The database has attendance-specific tables with Row Level Security:
- `attendance_profiles`
- `attendance_sessions`
- `attendance_marks`

A database trigger creates a student profile after a student signs up. Admin role is assigned from the existing trusted `admins` table; students cannot promote themselves to admin.

## First use
- Administrator: sign in with the administrator account already created in the school's Supabase Auth. The existing admin account has been linked to the attendance administrator profile. Use the admin's existing password; it is not stored in this repository.
- Students: select **Create student account**, fill in their school details and register. If email confirmation is enabled, confirm the email before signing in.
- Admin: open **Mark attendance**, choose date/department/class, click **Load student list**, choose each status, and **Save attendance marks**.
- Students: sign in to view their own attendance summary and history.

## Supabase Auth URL configuration
In Supabase Dashboard → Authentication → URL Configuration, set the Site URL to your deployed website URL and add that URL to the Redirect URLs list. Email confirmation links must point back to the deployed site.

## Security
RLS policies enforce admin write access and student-owned attendance visibility. Keep the Supabase service-role or secret key out of the browser and GitHub. The publishable key included in the HTML is intended for public client use and is protected by RLS.
