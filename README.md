# NFC-Based Student Laptop Gatepass System

## Project Overview

The NFC-Based Student Laptop Gatepass System is a collaborative university security project designed to replace paper-based laptop gatepass receipts with a digital system using Near Field Communication (NFC) tags.

The system links a student's profile and laptop hardware details to a unique NFC tag. This allows registered devices to be verified through the system rather than relying on physical paper receipts.

The wider application is being developed using Flask and SQLite, with separate interfaces for students and administrators and verification functionality for security personnel.

> **Portfolio Repository:** This repository documents my individual contributions to the collaborative project. I am assisting another developer with the project; I do not own or independently maintain the complete application.

## Main Project Repository

The complete collaborative source code is maintained here:

[NeoA231/NFC_gatepass](https://github.com/NeoA231/NFC_gatepass)

## Technology Stack

The wider project uses:

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Flask | Web application framework |
| SQLite | Relational database |
| HTML5 | Frontend structure |
| CSS3 | Interface styling |
| Jinja2 | Server-side HTML templating |
| Werkzeug | Password hashing and authentication utilities |
| NFC | Physical device identification |

## System Functionality

The collaborative application is designed to provide the following functionality:

- **Student Registration:** Students can create accounts using their student and contact details.
- **Student Login:** Registered students can access their accounts.
- **Student Dashboard:** Students can view their profile and registered gatepass information.
- **Laptop and NFC Tag Registration:** Students can link their laptop details to a provisioned NFC tag.
- **Administrator Student Registry:** Administrators can view student records and associated hardware information.
- **NFC Verification:** The system provides separate verification responses for security personnel and public scans.
- **Information Privacy:** Public verification responses mask certain student information.

## My Contributions

My involvement has focused on the **frontend interface and its alignment with the wider application's data structure and functionality**.

I have assisted with the design and development of the student-facing pages and the administrator's student registry interface.

### 1. Student Authentication Interfaces

Worked on the frontend interfaces for student account access:

- `login.html` — Student login form.
- `register.html` — Student account registration form.

These interfaces provide the forms needed to collect student credentials and registration details.

### 2. Student Dashboard

Worked on the student dashboard interface (`dashboard.html`), which presents:

- Student profile information.
- Student number and contact details.
- Registered laptop information.
- Associated NFC tag UID.
- Gatepass registration status.
- A link to the laptop and NFC tag registration page when no gatepass is linked.

### 3. Laptop and NFC Tag Registration Interface

Worked on the claim page (`claim.html`), which provides the form for linking a student's laptop to an issued NFC tag.

The form collects:

- NFC tag UID.
- Laptop make and model.
- Hardware serial number.

This interface follows the data structure expected by the wider application and supports the student-facing gatepass registration workflow.

### 4. Administrator Student Registry

Worked on the administrator student registry interface (`admin_students.html`), which presents student and registered hardware information in a tabular format.

The interface displays:

- Student numbers and names.
- Contact information.
- Residence addresses.
- Associated NFC tag UIDs.
- Laptop specifications.
- Hardware serial numbers.
- Gatepass registration status.

### 5. Frontend and Data-Structure Alignment

I also assisted with aligning the frontend forms and displayed information with the data structure provided for the application.

This involved understanding how student details, NFC tag identifiers and laptop information are represented so that the frontend interfaces remain consistent with the wider system.

## Frontend Pages

The interfaces I worked on are organised as follows:

| File | Responsibility |
|---|---|
| `login.html` | Student login interface |
| `register.html` | Student registration interface |
| `dashboard.html` | Student account and gatepass overview |
| `claim.html` | Laptop and NFC tag registration interface |
| `admin_students.html` | Administrator student registry |

These pages use HTML, CSS and Jinja2 templating to display information supplied by the Flask application.

## Collaboration and Project Ownership

This is a collaborative project originally maintained in the following repository:

[View the complete NFC Gatepass project](https://github.com/NeoA231/NFC_gatepass)

My work has focused on the frontend interfaces and supporting their alignment with the application's data structure. The backend, database implementation and NFC verification functionality form part of the wider collaborative project and should not be interpreted as work completed solely by me.

This portfolio repository exists to document my involvement and provide a reference to the complete project.

## Learning Outcomes

Through this collaboration, I have gained practical experience in:

- Developing structured web interfaces using HTML and CSS.
- Using Jinja2 for server-rendered frontend templates.
- Designing forms for user registration and data collection.
- Building dashboard-style interfaces.
- Presenting relational data in tabular layouts.
- Aligning frontend forms with an application's data structure.
- Contributing to an existing collaborative software project.

## Project Repository

**Project owner:**[NeoR](https://github.com/NeoA231)
**Complete collaborative project:** [https://github.com/NeoA231/NFC_gatepass](https://github.com/NeoA231/NFC_gatepass) 
