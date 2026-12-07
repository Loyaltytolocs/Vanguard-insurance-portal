# SOURCE-PATHS.md — vanguard-insurance-portal

Where every file in this repository came from, so the organized copy can be
checked against the original material.

## Source archive

`mvcFullCrud (1).7z`, held in the project backup
(`~/workspace/github-organization/backup/archives/`), originally at the
repository root of `Loyaltytolocs/LoyaltyToLocs`, default branch
`Loyaltytolocs-patch-1`. Inside the archive, the project lived under the
top-level folder `mvcFullCrud/`.

## File mapping (repo path → archive path)

| Repo path | Archive path |
| --- | --- |
| `src/com/mycapstone/web/jdbc/Student.java` | `mvcFullCrud/modelAndController/Student.java` |
| `src/com/mycapstone/web/jdbc/StudentControllerServlet.java` | `mvcFullCrud/modelAndController/StudentControllerServlet.java` |
| `src/com/mycapstone/web/jdbc/StudentDbUtil.java` | `mvcFullCrud/modelAndController/StudentDbUtil.java` |
| `src/com/mycapstone/web/jdbc/TestServlet.java` | `mvcFullCrud/modelAndController/TestServlet.java` |
| `webapp/list-students.jsp` | `mvcFullCrud/view/list-students.jsp` |
| `webapp/add-student-form.jsp` | `mvcFullCrud/view/add-student-form.jsp` |
| `webapp/update-student-form.jsp` | `mvcFullCrud/view/update-student-form.jsp` |
| `webapp/index.html` | `mvcFullCrud/view/index.html` |
| `README.md` | Added during organization |
| `.gitignore` | Added during organization |
| `SOURCE-PATHS.md` | This file |

All 8 files from the archive are included. No source file was left out.

## Credentials

No credential value is stored in any file in this archive — the database
login is supplied by the Tomcat JNDI resource (`jdbc/web_student_tracker`)
at deploy time. Nothing was redacted.

## Missing files (not in the archive)

- `css/style.css` and `css/add-student-style.css`, linked from
  `add-student-form.jsp` — not in the archive or in the materials
  reviewed.
- No `web.xml` ships in the archive (the servlet is annotation-mapped).
- No `pom.xml` / `build.gradle`.

## Git history

The archive contained **no Git history** (no `.git` directory), so no
commit history could be preserved. This repository starts with a single
organizing commit. Nothing was squashed — there was simply no history to
carry over. The full original repository history is preserved in the
backup mirror (`~/workspace/github-organization/backup/LoyaltyToLocs.git`).
