---
course: PHY180H1
updated_at: 2026-11-30T14:20:07.767-05:00
edited_seconds: 40
---
# Classical Mechanics Hub 
"Everything in physics that isn't Quantum nor Chemistry".

## Prerequisite Course Hubs: 
* N/A
## Course Information
### Professor / TAs
* Jason Harlow (he/him..?)
	* jason.harlow@utoronto.ca
	* Office at MP129E (Under the "Physics Undergraduate Teaching" sign, a bit down the hall) 

Harlow's Office Hours: 

| Day        | Availability     | Type               |
| ---------- | ---------------- | ------------------ |
| Monday     | 9:30-10:30 AM    | via Zoom           |
| Tuesdays   | 10:10-11:00 AM   | in Person, @MP125B |
| Wednesdays | 12:10PM - 1:00PM | in Person, @MP125B |
| Thursdays  | 5:00-5:30PM      | in Person, @MP103  |
| Fridays    | 5:00 - 5:30PM    | in Person, @MP203  |
### Mark Breakdown

| Assessment / Deliverable       | Weight | Dates                                                     |
| ------------------------------ | ------ | --------------------------------------------------------- |
| In-Class Quizzes               | 5%     | During LEC (1/2 per week)                                 |
| Homework Assignments (10x)     | 5%     | Every Monday, right before midnight.                      |
| Practical Activities / Surveys | 10%    | During PRA (1/week)                                       |
| Term Tests                     | 40%    | Oct 8 (6pm) for TT1<br>Nov 16 (9am) for TT2               |
| Group Presentations            | 5%     | During PRAs on the following dates:<br>Nov 17, 18, 24, 25 |
| Final Exam                     | 35%    | TBD                                                       |

**Group Presentation Number: 6** (i.e. presenting experiment 6) 
**Pod Number: 17** 
### Materials 
* Syllabus: [[PHY180_Syllabus_Fall 2026.pdf]]
* Textbook [[university-physics-volume-1_-_WEB.pdf|University Physics Vol.1]]
# All Classical Mechanics Notes
```dataview
TABLE WITHOUT ID
  file.link AS "Note Name",
  padleft(string(file.frontmatter["Lecture #"]), 2, "0") AS "Lecture/Note #",
  file.frontmatter["Lecture Date"] AS "Lecture Date",
  padleft(string(Week), 2, "0") AS "Week"
FROM #PHY180H1  AND -#Hub
SORT file.frontmatter["Lecture #"] DESC, file.name ASC
```
