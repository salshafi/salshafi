# Hi, I'm Salman Shafi 👋

Software Engineering Technology (AI) co-op student at Centennial College, building backend, data and full-stack software in Python, Java, C# and JavaScript.

**Seeking a Winter 2027 co-op in backend, data, AI or full-stack (January–April 2027, 4 months) · Remote (Canada) or in-person in Ottawa**

[Portfolio](https://salmanshafi-portfolio.netlify.app) · [LinkedIn](https://www.linkedin.com/in/salmanshafi44) · [Email](mailto:salshafi44@gmail.com)

## Tech Stack

- **Languages:** Python, Java, C#, JavaScript, SQL
- **Data & ML:** pandas, scikit-learn, matplotlib (linear regression, data cleaning and visualization)
- **Backend & APIs:** Node.js, Express, FastAPI, SQLAlchemy, Pydantic, ASP.NET Core, Entity Framework Core, JDBC, REST, JWT authentication, SQLite, MongoDB
- **Testing & Tools:** pytest, GitHub Actions CI, Git/GitHub, Linux and Bash
- **Front end:** React, Vite, React Router
- **Learning:** Docker, AI/ML fundamentals

## Featured Projects

### Welcome Compass · [Live demo](https://welcome-compass.onrender.com) · [Code](https://github.com/salshafi/welcome-compass)
**Target roles:** Full-Stack Developer, Backend Developer

Mobile-first inclusive travel directory built with React, Express and MongoDB Atlas.

- Search, category and feature filters, sorting, reviews and an add-place form
- Validated REST API (Express) with MongoDB Atlas storage
- 6 automated API tests and GitHub Actions CI; deployed on Render

### FindIt (campus lost and found) · [Live demo](https://findit-group10.netlify.app) · [Code](https://github.com/salshafi/comp229-group10-project)
**Target roles:** Backend Developer, Full-Stack Developer

Three-person Agile team project built with React, Node.js, Express and MongoDB Atlas.

- My part: Express API, MongoDB data model, JWT authentication with user and admin roles, and 51 automated API checks
- Team: React front end with full CRUD, deployed on Netlify and Render, with Vitest and Cypress tests and a GitHub Actions CI pipeline

### Job Application Tracker API · [Code](https://github.com/salshafi/job-tracker-api)
**Target roles:** Backend Developer, Python Developer, API Developer

REST API for tracking job applications, built with FastAPI, SQLAlchemy and SQLite.

- Create, list, view, update (including partial PATCH) and delete endpoints, with filtering by status
- Pydantic validation: empty fields and unknown statuses return 422
- Automated pytest suite against a throwaway in-memory database, run by GitHub Actions CI

### Weather ETL Pipeline · [Code](https://github.com/salshafi/weather-etl-pipeline)
**Target roles:** Data Engineer, Data Analyst, Python Developer

Python ETL pipeline that pulls hourly Ottawa temperature forecasts from the Open-Meteo API and stores them in SQLite.

- Separate extract, transform and load functions, with request timeout and HTTP error handling
- Composite primary key (city, time) with INSERT OR REPLACE, so re-running the pipeline never creates duplicate rows
- Setup and run instructions in the README, with dependencies listed in requirements.txt

### GradeTrackerApi · [Code](https://github.com/salshafi/GradeTrackerApi)
**Target roles:** C# / .NET Developer, Backend Developer

ASP.NET Core Web API for tracking grades, using Entity Framework Core with SQLite.

- Three normalized tables (Courses, Assignments, Grades) linked by foreign keys, with a flat DTO so the front end sees one simple record
- Trimmed, case-insensitive name matching, so duplicate courses are not created
- JavaScript front end that lists and adds grades

### Java Transaction Engine · [Code](https://github.com/salshafi/java-transaction-engine)
**Target roles:** Software Developer, Java Developer, Backend

Java console app that processes batches of transactions on a pool of worker threads and saves them to SQLite.

- Interface and implementing class, plus a custom exception for business-rule violations
- JDBC with parameterized PreparedStatement queries
- Fixed thread pool (ExecutorService) for parallel processing

### Linux CLI Toolkit · [Code](https://github.com/salshafi/linux-cli-toolkit)
**Target roles:** Linux / Cloud Engineer Intern, Software Developer

Hands-on Linux command-line practice from my COMP301 course, with real terminal output from an Ubuntu VM.

- XAMPP (Apache and PHP) setup, including a form that posts to a PHP script
- grep, sed, find and awk on sample log and student data
- A cron job scheduled with a safe crontab edit

### Portfolio Website · [Live site](https://salmanshafi-portfolio.netlify.app)
**Target roles:** Full-Stack Developer, Front-End Developer

Multi-page portfolio built with React, Vite and React Router, deployed on Netlify.

- Contact form handled by Netlify Forms
- AI chat assistant that answers questions about my projects, using a serverless function so the API key never reaches the browser
- Installable as a web app (PWA)

## Currently Learning

Docker, deployment on a Linux VM, and AI/ML fundamentals through my Intro to AI course.
