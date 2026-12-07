# Vanguard Insurance Portal

A servlet + JSP student CRUD application, adapted as a "Vanguard Insurance"
client portal: a student list rendered with JSTL, with add / update / delete
forms, backed by JDBC through an injected `DataSource`.

## Origin — please read first

This is **tutorial-derived coursework** (the luv2code "web-student-tracker"
pattern) that Ranae adapted during her Per Scholas training. It is **not**
a real insurance product and **not** the Loyalty To Locs capstone — it is
a learning exercise, kept here so the work that was actually done can be
seen in one place.

**Ranae's own part:** she rebranded the project as a "Vanguard Insurance"
portal — the list page is titled "Vanguard Insurance" — and worked through
the servlet/JSP CRUD flow with it. The inconsistent copy inside the pages
(see "Known limitations") is hers as found, not cleaned up here.

**Tutorial foundations:** the servlet/DAO/JSP structure follows the course
tutorial (`com.mycapstone.web.jdbc`, `StudentControllerServlet`,
`StudentDbUtil`, JSTL `<c:forEach>` list rendering). The "Vanguard
Insurance" branding is the customization on top of it.

## What it does

- `StudentControllerServlet` (`@WebServlet("/StudentControllerServlet")`,
  `@Resource(name="jdbc/web_student_tracker")`) — routes LIST, ADD, LOAD,
  UPDATE, DELETE; forwards to the JSP views
- `StudentDbUtil` — JDBC `SELECT` / `INSERT` / `UPDATE` / `DELETE` on the
  `student` table (id, first name, last name, email)
- `Student` — plain model class (id, first name, last name, email)
- `TestServlet` — connection smoke check via the injected `DataSource`
  (not an automated test)
- `webapp/list-students.jsp` — student list with Update / Delete links,
  "Register for a policy" button (that is what the page actually says)
- `webapp/add-student-form.jsp` / `update-student-form.jsp` — add and
  edit forms
- `webapp/index.html` — a "Hello Brave New World!" placeholder landing page

## Tech

- Java, Servlets (`javax.servlet`), JDBC (`java.sql`), JSP + JSTL
- MySQL via JNDI `jdbc/web_student_tracker` (configured in Tomcat, not in
  this repository — see "Setup")

## Project layout

| Path | What it is |
| --- | --- |
| `src/com/mycapstone/web/jdbc/Student.java` | `Student` model |
| `src/com/mycapstone/web/jdbc/StudentControllerServlet.java` | Servlet controller (LIST/ADD/LOAD/UPDATE/DELETE) |
| `src/com/mycapstone/web/jdbc/StudentDbUtil.java` | JDBC CRUD on `student` |
| `src/com/mycapstone/web/jdbc/TestServlet.java` | Connection smoke check |
| `webapp/list-students.jsp` | Student list (titled "Vanguard Insurance") |
| `webapp/add-student-form.jsp` | Add-student form |
| `webapp/update-student-form.jsp` | Update-student form |
| `webapp/index.html` | Placeholder landing page |

## Setup

1. Install **Java 8**, **Apache Tomcat**, and **MySQL**. (MySQL for this
   project lives on Ranae's Vegas laptop only; it is not installed on the
   machine used to organize this repository.)
2. Create the `student` database/table in MySQL and configure the
   `jdbc/web_student_tracker` JNDI resource in Tomcat with a database user
   of your own. No SQL creation script ships with this project in the
   materials reviewed, and **no credentials are stored in these files** —
   the database login lives in the Tomcat resource configuration, which is
   not in this repository. Set a strong password of your own there; do not
   reuse any tutorial default.
3. Deploy to Tomcat and visit the `StudentControllerServlet` list view.

## Working vs. planned

**Working (as coursework):** the full servlet/JSP CRUD flow is present in
code — list, add, update, delete — and it is the same JSTL pattern as the
customer list that **was** demonstrated live in the capstone video (the
customer tracker project). This portal itself was not separately
demonstrated in the videos in the materials reviewed.

**Not present / planned only:** there is no build file, no tests, no
authentication, and no deployment in the materials reviewed. The CSS files
the forms link to are missing (see below).

## Known limitations

- **Missing CSS:** all three JSPs link `css/style.css` and
  `css/add-student-style.css`, which are **not** in the archive or in the
  materials reviewed. The forms will render unstyled until those files are
  supplied. Recover them from the Las Vegas laptop first; restyling them
  would be new work.
- **Inconsistent copy, kept as found:** `list-students.jsp` is titled
  "Vanguard Insurance" (spelled "Vangard Insurance" in
  `add-student-form.jsp`, line 14) but its heading reads "movie List", and
  `add-student-form.jsp` is titled "Customer Sign In". These are
  leftovers from the tutorial material and Ranae's rebranding, and have
  not been rewritten here — they are part of the honest record.
- No `pom.xml` / `build.gradle`; no `web.xml` ships with this project in
  the materials reviewed (the servlet is annotation-mapped with
  `@WebServlet`).
- The `student` table here and the `clients` table in the customer tracker
  project both use the JNDI name `jdbc/web_student_tracker` in their
  respective servlets — that is how the original material was.

## Credentials

No credential value is stored in any file in this project — the database
login is supplied by the Tomcat JNDI resource at deploy time. Nothing was
redacted here, and nothing in this repository needs rotating on that
account. (The tutorial database credentials flagged elsewhere in the
organization live in other projects' config files, not this one.)

## Source

Organized from the backup archive `mvcFullCrud (1).7z` (repository root,
default branch `Loyaltytolocs-patch-1`). See `SOURCE-PATHS.md` for the
file-by-file source mapping and the history note. The archive contained
no Git history, so this repository starts fresh; the full original
repository history is preserved in the backup mirror.
