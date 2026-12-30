# This is my CS50 Journey
#### Video Demo:  <https://youtu.be/R8UIR9JxjUI >

#### Description:

A complementary guide for CS50x students: honest opinions, community-rated difficulty, spoiler-free hints and common traps, and comments for each problem set.
This project looks forward to helping other CS50 students based on my experience as a student of CS50x 2026: how hard each problem feels, what common traps to avoid, and what other students think. It started as my CS50x final project and as a resource for those who come after me.
This website is my attempt to give back to the CS50 community. It is not a solution repository: it does not contain complete code for the problem sets, out of respect for CS50's academic honesty policy. Instead, it offers opinions, difficulty ratings voted by real users, spoiler-free hints, and a space for students to comment on each week.

## Impact / Who it helps

- Future CS50x students who want to plan their time and know what to expect before starting a problem set.

- The CS50 community, looking for a complementary, spoiler-free reference or a place to share their experience.

- Myself, as a portfolio of my learning journey and as my final project for the course..

## Features

- Dynamic week pages: 10 week pages (one per problem set), generated from a single week.html template. week_10.html exists separately because the final week has a different structure (it is the final project week, not a regular problem set).

- Difficulty votes (1–5) per problem: registered users can rate each problem, and the average is calculated in real time using SQL AVG.

- Pie chart (Chart.js): shows the hardest problem of each set, built with JavaScript and fed by data from the database.

- Comments per week: only registered users can post comments, and all comments are displayed in reverse chronological order.

- Problem search: search by name or slug and get redirected to the corresponding week page, with the problem highlighted via an anchor.

- Register / login / logout: passwords are hashed with Werkzeug, and sessions are managed with Flask-Session.

- Responsive design: built with Bootstrap 5, including an offcanvas sidebar for navigation on small screens.

Consistent layout: a navbar at the top and a sidebar, both defined in layout.html so every page shares the same navigation.

HTML templates: layout.html, index.html, apology.html, login.html, register.html, week.html, and week_10.html.
## Tech Stack

- **Backend:** Flask, Jinja2, Flask-Session
- **Database:** SQLite (5 tables: users, weeks, problems, votes, comments)
- **Frontend:** Bootstrap 5, Chart.js, custom CSS
- **Security:** Werkzeug password hashing, `login_required`, vote validation

## Database Schema

- `users` — id, username (unique), hash, created_at
- `weeks` — id, number (unique), title
- `problems` — id, week_id (FK), slug (unique), name, type, language, traps, hints, official_url
- `votes` — id, user_id (FK), problem_id (FK), rating (1–5), created_at, UNIQUE(user_id, problem_id)
- `comments` — id, week_id (FK), user_id (FK), body, created_at
The UNIQUE(user_id, problem_id) constraint in votes ensures that each user can only vote once per problem. If a user votes again, the existing vote is updated instead of inserted.

## Design Choices

- One week.html for 11 weeks: instead of creating 11 separate HTML files, a single template is reused and filled with data from the database. This keeps the code DRY and makes it easy to add new weeks.

- Votes as a separate table: difficulty is not stored in problems; it lives in votes so that each user's rating is tracked and the average can be calculated dynamically.

- Comments per week, not per problem: to keep the MVP focused. Comments are tied to a week, which matches how students usually discuss a problem set as a whole.

- No complete solutions: the site offers hints and common traps, but never full code, to respect CS50's academic honesty policy.

- week_10.html as an exception: the final week has a different structure, so it has its own template instead of forcing it into the regular week.html loop.

- Disclaimer to clarify that it is not affiliated to Harvard: This is a personal, educational project. It is not affiliated with, endorsed by, or sponsored by CS50, HarvardX, or Harvard University. CS50 is a trademark of Harvard University. All opinions are my own. This site does not provide complete solutions to course problems out of respect for CS50's academic honesty policy.

## WHat each file contains and does

- app.py: The main Flask application. It configures the app, sessions, and the SQLite database connection. It defines all the routes: / (home), /weeks/<int:week_num> (week detail, including problems, averages, chart data, and comments), /problems/<int:problem_id>/vote (POST, register or update a vote), /weeks/<int:week_num>/comment (POST, add a comment), /search (redirects to the matching week), and the authentication routes /register, /login, and /logout.

- helpers.py: Contains two utilities: apology(), which renders an error message using apology.html, and login_required, a decorator that redirects unauthenticated users to /login before they can access protected routes such as voting or commenting.

- schema.sql:  five tables (users, weeks, problems, votes, comments) with their columns, foreign keys, and constraints such as UNIQUE(user_id, problem_id) in votes.

- templates/layout.html
The base template. It includes the <head>, Bootstrap CSS and JS, the top navbar, and the offcanvas sidebar. Every other template extends it and fills the {% block content %} and {% block title %} blocks, so the navigation is consistent across the whole site.

- templates/index.html
The homepage. It contains the hero section, the list of weeks with links to each /weeks/<n>, and the disclaimer.

- templates/week.html
The detail page for a problem set. It receives the week, its problems (with average ratings and vote counts), the chart data, and the comments. It renders the problems with their traps, hints, official link, voting form (only for logged-in users), the pie chart, and the comments section.

- templates/week_10.html
A separate template for Week 10 because its structure differs from the regular problem set weeks.

- templates/register.html, templates/login.html
The authentication forms. They display inline error messages passed from app.py.

- templates/apology.html
The error page rendered by apology().

- static/styles.css
Custom CSS on top of Bootstrap: the hero, the sidebar colors, the scrollbar styling, and small layout adjustments.

- static/hero_cs50.png
The hero image used on the homepage, the picture was taken and edited by me.

database.db
The SQLite database with all the content( weeks, problems, votes, comments, and users).

requirements.txt
Lists the Python dependencies needed to run the app (Flask, Flask-Session, cs50, Werkzeug, Gunicorn, requests).

## How to Run Locally

```bash
pip install -r requirements.txt
flask run --debug




