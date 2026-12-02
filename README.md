
# Durdans Hospital LIMS — Sample Lifecycle & MLT Processing

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

## Project Overview

This repository showcases my frontend development contributions to the Laboratory Information Management System (LIMS) developed for Durdans Hospital as part of a second-year collaborative software engineering project at the University of Moratuwa.

The project aims to digitize laboratory operations, improve specimen traceability, streamline medical laboratory workflows, and support accurate and efficient result processing.

This repository focuses on sample lifecycle management and Medical Laboratory Technologist (MLT) workflows within the larger LIMS platform.

## Project Information

| Attribute | Details |
|---|---|
| Project | Durdans Hospital LIMS |
| Domain | Healthcare Information Systems |
| Project Type | Academic Group Project — Real Client |
| University | University of Moratuwa |
| My Role | Full-Stack Developer |
| Primary Responsibility | Sample Lifecycle & MLT Processing |
| Repository Scope | Frontend Implementation |

## My Role & Individual Contributions

My primary responsibility within the project was the design and development of sample lifecycle management and MLT processing workflows.

My contributions to the overall project included:

- Sample collection and reception workflows.
- Specimen accessioning and quality verification.
- Specimen acceptance and rejection handling.
- Barcode management and specimen traceability.
- Priority-based laboratory worklists.
- MLT result entry and validation.
- Dynamic reference ranges and abnormal result flagging.
- Critical result detection and alert workflows.
- Laboratory quality control interfaces.
- Integration with secure, role-based laboratory workflows.

## Key Functional Areas

### 1. Phlebotomy & Sample Collection

- Sample collection queues.
- Specimen collection status tracking.
- Barcode label management.
- Collection supplies management.

### 2. Sample Reception & Specimen Accessioning

- Specimen identification and verification.
- Sample quality assessment.
- Acceptance and rejection workflows.
- Barcode reprinting.
- Priority-based specimen handling.
- Accessioning records and traceability.

### 3. MLT Worklist & Result Processing

- Laboratory test worklists.
- Test status management.
- Result entry and validation.
- Reference range visualization.
- Abnormal and critical result flagging.

### 4. Laboratory Quality Control

- Quality control dashboards.
- QC result monitoring.
- Westgard multi-rule evaluation workflows.
- Laboratory safety and result reliability support.

### 5. Critical Result Management

- Critical result identification.
- Visual differentiation of abnormal results.
- Critical alert workflows.
- Support for timely clinical notification.

## Sample Lifecycle Workflow

```mermaid
flowchart TD
    A[Sample Collection] --> B[Sample Reception]
    B --> C[Specimen Accessioning]
    C --> D{Quality Verification}
    D -->|Accepted| E[MLT Worklist]
    D -->|Rejected| F[Rejection Handling]
    E --> G[Laboratory Testing]
    G --> H[Result Entry]
    H --> I[Result Validation]
    I --> J{Critical Result?}
    J -->|Yes| K[Critical Alert Workflow]
    J -->|No| L[Technical Verification]
    K --> L
    L --> M[Clinical Review]
    M --> N[Report Authorization]
```

The workflow illustrates the broader laboratory process and the relationship between my assigned modules and downstream verification and reporting stages.

## Technology Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

### Development Tools

- Git
- GitHub
- npm

### Technologies Used in the Overall LIMS Platform

- Java
- Spring Boot
- PostgreSQL
- Keycloak
- RESTful APIs
- Docker

The backend technologies listed above belong to the wider collaborative LIMS platform and are not standalone backend implementations within this frontend repository.

## Project Structure

```text
lims-sample-lifecycle-mlt-processing/
├── app/
├── components/
├── hooks/
├── lib/
├── mock/
├── types/
├── package.json
├── package-lock.json
├── next.config.mjs
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

| Directory | Purpose |
|---|---|
| app | Application routes and pages |
| components | Reusable UI components |
| hooks | Custom React hooks |
| lib | Shared utilities and application logic |
| mock | Mock data and development resources |
| types | TypeScript type definitions |

## Getting Started

### Prerequisites

- Node.js compatible with the project's dependencies
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/Minothma/lims-sample-lifecycle-mlt-processing.git
```

Navigate to the project directory:

```bash
cd lims-sample-lifecycle-mlt-processing
```

Install dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:3000
```

Additional configuration or backend services may be required for integrated workflows.

## Engineering Focus

- Component-based frontend architecture.
- Type-safe application development.
- Reusable user interface components.
- Healthcare workflow digitization.
- Laboratory data visualization.
- Maintainable code organization.
- Secure application integration.
- User-centered interface design.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing software for real-world healthcare workflows.
- Translating business requirements into technical solutions.
- Building reusable and maintainable frontend components.
- Integrating frontend interfaces with backend services.
- Understanding authentication and role-based access control.
- Working collaboratively within a software engineering team.
- Managing source code using Git and GitHub.

## Repository Scope & Attribution

This repository serves as a technical portfolio showcase of my contributions to the Durdans Hospital LIMS project.

The complete LIMS platform was developed collaboratively by Team CodeByte at the Faculty of Information Technology, University of Moratuwa.

This repository does not represent sole authorship of the complete system.

**Original Group Project:**

[Durdans Hospital LIMS — Main Repository](https://github.com/kalanas210/durdans-lims)

## Data Privacy

Any demonstration data or screenshots shared through this repository should use synthetic or anonymized information.

Real patient records, production credentials, and confidential hospital information must not be included in public demonstrations.

## Developer

**Minothma Sithumini**

B.Sc. (Hons) in Information Technology and Management  
University of Moratuwa, Sri Lanka

- [GitHub](https://github.com/Minothma)
- [LinkedIn](https://www.linkedin.com/in/minothma-sithumini)
- [Portfolio](https://minothma-sithumini.vercel.app/)
