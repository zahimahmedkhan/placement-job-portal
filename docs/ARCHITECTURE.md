# Job & Application Tracker Portal: Technical Design (PK-FS-W1-02)

Stack: Laravel 13, PHP 8.3, MySQL 8.4, Vue 3, Inertia, Tailwind.

## 1. Requirements

M = Mandatory, S = Stretch.

| # | Module | Persona | User story | Tag |
|---|--------|---------|------------|-----|
| 1 | Authentication and roles | All | As a user, I can register, log in and reset my password. | M |
| 2 | Candidate profile | Candidate | I can manage my headline, location, experience and resume. | M |
| 3 | Skills | Candidate | I can add skills with a proficiency level. | M |
| 4 | Company profile | Employer | I can create and edit my company. | M |
| 5 | Opportunity management | Employer | I can create, publish and close opportunities with required skills. | M |
| 6 | Search and filtering | Candidate | I can filter by keyword, skill, location, type and work mode. | M |
| 7 | Applications | Candidate | I can apply once to an opportunity and withdraw. | M |
| 8 | Application tracking | Candidate, Employer | Employers move application status; candidates see its history. | M |
| 9 | Notifications | Candidate, Employer | I am notified of new applications and status changes. | M |
| 10 | Admin moderation | Admin | I can verify companies and suspend users or opportunities. | M |
| 11 | Activity logs | Admin | I can audit important actions. | S |
| 12 | Dashboards and reports | All | I can see counts relevant to my role. | S |

## 2. Database design (3NF)

```mermaid
erDiagram
    users ||--o| candidate_profiles : has
    users ||--o{ companies : owns
    companies ||--o{ opportunities : posts
    opportunities ||--o{ opportunity_skill : requires
    skills ||--o{ opportunity_skill : in
    candidate_profiles ||--o{ candidate_skill : has
    skills ||--o{ candidate_skill : in
    candidate_profiles ||--o{ applications : submits
    opportunities ||--o{ applications : receives
    applications ||--o{ application_status_histories : tracks
    users ||--o{ application_status_histories : changes
    users ||--o{ notifications : receives
    users ||--o{ activity_logs : performs

    users {
        bigint id PK
        string name
        string email UK
        string password
        string role "candidate, employer, admin"
        timestamp suspended_at
    }
    candidate_profiles {
        bigint id PK
        bigint user_id FK, UK
        string headline
        string city
        int experience_years
        string resume_path
    }
    companies {
        bigint id PK
        bigint owner_id FK
        string name
        string slug UK
        string city
        timestamp verified_at
    }
    opportunities {
        bigint id PK
        bigint company_id FK
        string title
        text description
        string type "job, internship"
        string work_mode "onsite, remote, hybrid"
        string city
        string status "draft, published, closed"
        timestamp published_at
        date deadline
    }
    skills {
        bigint id PK
        string name UK
    }
    opportunity_skill {
        bigint opportunity_id PK, FK
        bigint skill_id PK, FK
    }
    candidate_skill {
        bigint candidate_profile_id PK, FK
        bigint skill_id PK, FK
        string level
    }
    applications {
        bigint id PK
        bigint opportunity_id FK
        bigint candidate_profile_id FK
        string status
        text cover_letter
        timestamp applied_at
    }
    application_status_histories {
        bigint id PK
        bigint application_id FK
        bigint changed_by FK
        string from_status
        string to_status
        string note
        timestamp created_at
    }
    notifications {
        uuid id PK
        string type
        string notifiable_type
        bigint notifiable_id
        json data
        timestamp read_at
    }
    activity_logs {
        bigint id PK
        bigint user_id FK
        string action
        string subject_type
        bigint subject_id
        json properties
        timestamp created_at
    }
```

`notifications` follows Laravel's polymorphic notification table. The name `opportunities` avoids a clash with Laravel's queue table `jobs`.

### Constraints

- `applications`: **UNIQUE (opportunity_id, candidate_profile_id)** prevents duplicate applications at database level. A withdrawn application stays as a row, so it cannot be submitted again.
- `application_status_histories` is append-only: rows are never updated or deleted. Each transition records `from_status`, `to_status`, `changed_by`, `note` and `created_at`.
- `opportunity_skill` and `candidate_skill`: composite primary keys.
- `candidate_profiles.user_id`, `users.email`, `companies.slug`, `skills.name`: unique.
- Foreign keys cascade on pivot rows. Companies, opportunities and applications use restrict, to protect history.

### Indexing strategy

| Table | Index | Query served |
|-------|-------|--------------|
| opportunities | (status, type, work_mode, published_at) | Filtered listing, newest first |
| opportunities | (status, city, published_at) | Location filter |
| opportunities | (company_id, status) | Employer's postings |
| opportunities | FULLTEXT (title, description) | Keyword search |
| opportunity_skill | (skill_id, opportunity_id) | Opportunities by skill |
| candidate_profiles | (city, experience_years) | Candidate search |
| candidate_skill | (skill_id, candidate_profile_id) | Candidates by skill |
| applications | (candidate_profile_id, applied_at) | My applications |
| applications | (opportunity_id, status) | Applicant pipeline |
| application_status_histories | (application_id, created_at) | Timeline |
| notifications | (notifiable_type, notifiable_id, read_at) | Unread items |
| activity_logs | (subject_type, subject_id, created_at) | Audit trail |

Indexes will be checked with `EXPLAIN` on seeded data.

## 3. Architecture

```mermaid
flowchart LR
    V[Vue 3 pages] -->|Inertia| W[Web routes]
    C[API clients] --> A["/api/v1 routes (Sanctum)"]
    W --> M[Middleware and Form Requests]
    A --> M
    M --> CT[Controllers]
    CT --> P[Policies]
    CT --> S[Service classes]
    S --> DB[(MySQL)]
    S --> Q[Queued jobs]
    Q --> N[Notifications and activity logs]
```

- **Web:** session auth; controllers return Inertia pages.
- **API:** versioned under `/api/v1`, Sanctum tokens, JSON API Resources.
- **Policies:** check ownership and role on every protected action.
- **Services:** for example `ApplicationService::apply()` and `changeStatus()`, shared by web and API. Status change and history row are written in one transaction.
- **Jobs:** database queue, dispatched after commit.

Application status flow: `submitted → reviewing → shortlisted → interview → offered`. Any stage before `offered` can move to `rejected` or `withdrawn`.

### RBAC matrix

| Action | Candidate | Employer | Admin |
|--------|-----------|----------|-------|
| Edit own profile | Yes | Yes | Yes |
| Search published opportunities | Yes | Yes | Yes |
| Search candidates | No | Yes | Yes |
| Manage company | No | Own | All |
| Create or edit opportunity | No | Own | Moderate only |
| Apply or withdraw | Own | No | No |
| View applications | Own | For own opportunities | All |
| Change application status | Withdraw only | For own opportunities | No |
| Verify company, suspend user | No | No | Yes |
| View activity logs | No | No | Yes |

Public registration allows only `candidate` or `employer`. Admins are created by a seeder.

## 4. Six-week plan

| Week | Deliverables | Key risk | Mitigation |
|------|--------------|----------|------------|
| 1 | Setup, this design | Scope creep | Mandatory items first |
| 2 | Migrations, models, seeders, roles, policies | Schema changes later | Review ERD early |
| 3 | Profiles, companies, opportunities | Authorization gaps | Policy tests |
| 4 | Search, applications, status history | Slow queries, duplicates | Indexes, unique constraint, tests |
| 5 | REST API, queues, notifications, admin | Failed jobs | Retries, failed jobs table |
| 6 | Testing, UI polish, deployment, docs, stretch items | Running out of time | Feature freeze mid-week |

### Synthetic dataset

Factories and seeders only, no real personal data: 1 admin, 20 employers and companies, 200 candidates, 40 skills, 300 opportunities, 1,000 unique applications with matching status histories. Emails use `example.com`.
