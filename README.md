# GameStation OS

GameStation OS is a responsive web-based dashboard for managing a gaming center. It helps operators start and bill game sessions, manage reservations, track earnings, and maintain customer loyalty records.

## Features

- Start and stop gaming sessions
- Calculate live session duration and billing
- Support multiple stations and game types
- Create and manage bookings
- View today's collections and payment methods
- Generate reports for earnings, hours, and busy periods
- Search customer activity and loyalty hours
- Configure discounts and loyalty rewards
- Set opening and closing hours
- Switch between dark and light themes
- Export and import JSON backups
- Responsive layout for mobile and desktop

## Technology

- HTML5
- CSS3
- JavaScript
- Supabase JavaScript Client
- Browser `localStorage`
- Supabase CDN

## Getting Started

1. Download or clone the repository.
2. Open `GameStation OS.html` in a modern web browser.

No build process or package installation is required.

You can also serve the project locally:

```bash
python -m http.server 8000

**Then open:

Current Data Storage
The application currently stores data in browser localStorage.

It includes the following collections:

Stations
Games
Sessions
Bookings
Discount rules
Loyalty rules
Settings
Data remains in the current browser unless it is exported as a backup.

Clearing browser storage will permanently remove the app's locally stored data.

Supabase Setup
A Supabase client is included in the project, but the application currently uses localStorage for data storage.

To enable Supabase storage:

Create a Supabase project.
Create tables for stations, games, sessions, bookings, discount rules, loyalty rules, and settings.
Enable Row Level Security on every table.
Add appropriate RLS policies.
Replace the placeholder URL and publishable key in GameStation OS.html.
The Supabase project URL should be in this format:

Do not add any Supabase service-role key or database secret to frontend code.

Backup and Restore
Open Setup in the application:

Select Export backup to download all application data as JSON.
Select Import backup to restore a previously exported backup.
Importing a backup replaces the current browser data.

Screens
Live – Manage active sessions
Slots – View availability and create reservations
Today – View today's earnings and finished sessions
Reports – Review revenue and playing-time statistics
Customers – Search customers and loyalty activity
Setup – Configure stations, games, rules, hours, and backups
Browser Support
Use a recent version of:

Google Chrome
Microsoft Edge
Mozilla Firefox
Safari
Security
Only publish Supabase publishable keys in frontend code. Never publish:

Supabase service-role keys
Database passwords
Private API keys
Authentication secrets
Server environment variables
Keep Row Level Security enabled and verify that each Supabase policy allows only the intended operations.

License
Add your preferred license here, such as MIT License.
**
