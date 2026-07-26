# Course Planner MCP Server Design

## 1. Project Pitch

University students often manage their courses, assignments, and deadlines across multiple notebooks, messaging apps, and calendar tools, making it easy to lose track of important academic work. The Course Planner MCP Server enables an AI assistant to help students organize their academic life through a collection of structured MCP tools. The server allows users to create courses, manage assignments, and view their academic tasks using local storage, making it fully functional offline without requiring paid APIs or external services.

---

## 2. User & Demo Story

During Demo Day, a university student says:

> "Create a course called Machine Learning, add Assignment 1 due next Friday, and show me all my assignments."

The AI assistant first calls the `create_course` tool to store the course. Next, it calls `create_assignment` to save the assignment associated with that course. Finally, it calls `list_assignments` and returns a clear list of the student's assignments, showing the newly added assignment together with its due date and completion status.

---

## 3. Tool Inventory

| Tool Name | Description | Inputs | Output (Shape) | Priority |
|-----------|-------------|--------|----------------|----------|
| `create_course` | Create and store a new university course. | courseCode, courseName, semester, creditHours | Course object | **P0** |
| `create_assignment` | Create and store a new assignment linked to a course. | courseCode, title, dueDate, priority | Assignment object | **P0** |
| `list_assignments` | Return all assignments, with optional filtering by course or completion status. | optional courseCode, optional status | Array of Assignment objects | **P0** |
| `list_courses` | Return all stored university courses. | optional semester | Array of Course objects | P1 |
| `complete_assignment` | Mark an assignment as completed. | assignmentId | Updated Assignment object | P1 |
| `get_upcoming_deadlines` | Return incomplete assignments due within a specified number of days, sorted by due date. | days | Array of Assignment objects | P1 |

---

## 4. Out of Scope

The first version of this project will **not** include:

- User authentication or multi-user accounts.
- Integration with university portals (Moodle, SIS, etc.).
- Google Calendar synchronization.
- Grade prediction or GPA calculation.
- AI-generated study schedules or recommendations.
- Mobile or web user interface.

---

## 5. Demo Day Success Criteria

- [ ] Successfully create and store a new university course.
- [ ] Successfully create and retrieve assignments associated with a course.
- [ ] Display all assignments with their due dates and completion status.

---

## 6. Risks & Mitigation

### Risk 1: Project scope becomes too large.

**Mitigation**

Keep the first version focused only on course management and assignment management. Advanced features will be considered future work.

---

### Risk 2: Incorrect date formats may cause deadline filtering errors.

**Mitigation**

Validate all dates using a single ISO-8601 format through Zod schemas before storing or processing assignment data.