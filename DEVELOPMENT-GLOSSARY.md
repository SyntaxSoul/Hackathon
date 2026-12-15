# 🚀 Development Glossary

**Hackathon Preparation · Team Knowledge Base**

> A shared technical vocabulary for our four-member team.

![Git](https://img.shields.io/badge/Git-Version_Control-F05032) ![React](https://img.shields.io/badge/React-Frontend-61DAFB) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-Backend-6DB33F) ![Liquibase](https://img.shields.io/badge/Liquibase-Database-2962FF)

## Contents

1. [Git & GitHub](#section-1)
2. [Naming Conventions](#section-2)
3. [General Development](#section-3)
4. [Frontend — React & Vite](#section-4)
5. [Backend — Java & Spring Boot](#section-5)
6. [API & Communication](#section-6)
7. [Database & Liquibase](#section-7)
8. [Security](#section-8)
9. [Testing & Deployment](#section-9)
10. [Team Collaboration](#section-10)

> [!TIP]
> Start with Git, naming conventions and API communication. Everyone should understand these, regardless of role.

---

<a name="section-1"></a>

## 01 · Git & GitHub

| Term | Meaning |
| :--- | :--- |
| **Repository** | Project files and their version history. |
| **Clone** | Create a local copy of a remote repository. |
| **Origin** | Conventional name for the remote repository. |
| **Branch** | Independent line of development. |
| **Main** | Primary integration branch, intended to remain stable. |
| **Staging** | Selecting changes for the next commit. |
| **Commit** | Record a snapshot of staged changes. |
| **Push** | Upload local commits to a remote. |
| **Pull** | Fetch and integrate remote changes. |
| **Fetch** | Download remote history without integrating it. |
| **Merge** | Combine development histories. |
| **Pull Request (PR)** | Request to review and integrate changes. |
| **Merge conflict** | Changes Git cannot automatically reconcile. |
| **Switch / Checkout** | Change branches; checkout can also restore files or select commits. |
| **Stash** | Temporarily store uncommitted changes. |
| **Revert** | Undo a commit by creating a new commit. |
| **Branch protection** | Rules controlling changes to important branches. |
| **Code review** | Examine another developer's changes. |
| **.gitignore** | Patterns for untracked files Git should ignore. |

### Everyday Git workflow

```bash
git switch main
git pull origin main
git switch -c feature/login
# Make and test changes
git add .
git commit -m "feat: add login"
git push -u origin feature/login
```

Open a pull request on GitHub and request a review before merging.

[↑ Back to contents](#contents)

---

<a name="section-2"></a>

## 02 · Naming Conventions

| Term | Meaning |
| :--- | :--- |
| **setup** | Initial project configuration; branch: `setup/backend`. |
| **feature / feat** | New functionality; branch: `feature/login`, commit: `feat: add login`. |
| **bugfix / fix** | Correct a defect; branch: `bugfix/login`, commit: `fix: handle invalid login`. |
| **hotfix** | Urgent production correction. |
| **docs** | Documentation changes. |
| **refactor** | Restructure code without changing intended behavior. |
| **test** | Add or improve tests. |
| **style** | Formatting changes that do not affect behavior. |
| **chore** | Routine maintenance. |
| **build** | Build system or dependency changes. |
| **ci** | Continuous integration configuration. |
| **perf** | Performance improvement. |

> [!NOTE]
> These prefixes are conventions, not Git keywords. Branches should describe tasks rather than people.

[↑ Back to contents](#contents)

---

<a name="section-3"></a>

## 03 · General Development

| Term | Meaning |
| :--- | :--- |
| **Initialization** | Create the initial project structure and configuration. |
| **Boilerplate** | Standard starter code. |
| **Dependency** | External code required by a project. |
| **Framework** | Structured foundation for building applications. |
| **Library** | Reusable collection of functionality. |
| **Module** | Distinct section of an application. |
| **Configuration** | Settings controlling application behavior. |
| **Environment variable** | Named value supplied by the execution environment. |
| **Build** | Prepare code for execution or distribution. |
| **Runtime** | Environment in which code executes. |
| **Debugging** | Identify and resolve errors. |
| **Hardcoding** | Embed fixed values directly in code. |
| **Integration** | Connect independently developed components. |
| **MVP** | Minimum viable product: smallest useful version. |
| **POC** | Proof of concept: experiment to validate feasibility. |

[↑ Back to contents](#contents)

---

<a name="section-4"></a>

## 04 · Frontend — React & Vite

| Term | Meaning |
| :--- | :--- |
| **UI** | User interface. |
| **UX** | User experience. |
| **DOM** | Document Object Model: browser representation of a document. |
| **Component** | Reusable UI building block. |
| **JSX** | JavaScript syntax extension for describing UI. |
| **Props** | Inputs passed to a React component. |
| **State** | Data managed by a component that can affect rendering. |
| **Hooks** | React functions for accessing features such as state and effects. |
| **Routing** | Navigation between application views. |
| **Rendering** | Producing or updating UI output. |
| **Responsive design** | Adapt UI to different screen sizes. |
| **SPA** | Single-page application. |
| **npm** | JavaScript package management tool. |
| **Vite** | Frontend development and build tool. |
| **package.json** | Project metadata, dependencies and scripts. |
| **node_modules** | Installed dependencies; do not commit this directory. |
| **Dev server** | Local server for development. |

[↑ Back to contents](#contents)

---

<a name="section-5"></a>

## 05 · Backend — Java & Spring Boot

| Term | Meaning |
| :--- | :--- |
| **Controller** | Handles incoming requests. |
| **Service** | Contains application or business logic. |
| **Repository** | Provides data access. |
| **Entity** | Object representing persistent data. |
| **DTO** | Data transfer object used to exchange data. |
| **Bean** | Object managed by Spring. |
| **Dependency injection** | Supply an object's dependencies externally. |
| **ORM** | Object-relational mapping. |
| **JPA** | Java/Jakarta persistence specification. |
| **Hibernate** | ORM framework implementing JPA. |
| **Maven** | Java build and dependency management tool. |
| **pom.xml** | Maven project configuration. |
| **JAR** | Java archive. |
| **Exception handling** | Manage errors during execution. |
| **Transaction** | Group operations into a single unit of work. |

[↑ Back to contents](#contents)

---

<a name="section-6"></a>

## 06 · API & Communication

| Term | Meaning |
| :--- | :--- |
| **API** | Application programming interface. |
| **REST** | Architectural style for network-based services. |
| **Endpoint** | Address and method for accessing an API operation. |
| **Request** | Message sent to a server. |
| **Response** | Message returned by a server. |
| **JSON** | Common structured data exchange format. |
| **Payload** | Data carried in a message. |
| **Header** | Metadata accompanying a request or response. |
| **Path parameter** | Value embedded in a URL path. |
| **Query parameter** | Value in a URL query string. |
| **Request body** | Data carried in an HTTP request body. |
| **CORS** | Browser mechanism controlling cross-origin access. |
| **CRUD** | Create, read, update and delete. |
| **API contract** | Agreed request, response and error formats. |

### HTTP methods

| Method | Purpose |
| --- | --- |
| `GET` | Retrieve data |
| `POST` | Submit data or create a resource |
| `PUT` | Replace a resource |
| `PATCH` | Partially update a resource |
| `DELETE` | Remove a resource |

### HTTP status codes

| Code | Meaning |
| --- | --- |
| `200` | OK |
| `201` | Created |
| `204` | No Content |
| `400` | Bad Request |
| `401` | Unauthenticated / Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `409` | Conflict |
| `500` | Internal Server Error |

Example API contract: `GET /api/users/25` returns `200` with a JSON user object, or `404` if no user exists.

[↑ Back to contents](#contents)

---

<a name="section-7"></a>

## 07 · Database & Liquibase

| Term | Meaning |
| :--- | :--- |
| **Schema** | Database structure. |
| **Primary key** | Unique identifier for a row. |
| **Foreign key** | Reference to a key in a related table or the same table. |
| **Constraint** | Rule enforced on database data. |
| **Relationship** | Association between tables. |
| **Index** | Structure that can improve data retrieval. |
| **Migration** | Controlled database structure or data change. |
| **Changelog** | Collection of database changes. |
| **Changeset** | Individual unit of Liquibase change. |
| **Rollback** | Reverse an applied change when supported. |
| **Checksum** | Value used to detect changes to an executed changeset. |
| **DATABASECHANGELOG** | Tracks executed Liquibase changesets. |
| **DATABASECHANGELOGLOCK** | Coordinates migration execution to prevent concurrent runs. |
| **DDL** | Commands defining database structures. |
| **DML** | Commands manipulating database data. |

> [!IMPORTANT]
> Agree on table and column names with the backend developer. Prefer new changesets over editing already executed changesets.

[↑ Back to contents](#contents)

---

<a name="section-8"></a>

## 08 · Security

| Term | Meaning |
| :--- | :--- |
| **Authentication** | Verify identity. |
| **Authorization** | Check permissions. |
| **Session** | Maintain interaction state across requests. |
| **Cookie** | Small piece of data stored by a browser. |
| **JWT** | JSON Web Token. |
| **Access token** | Credential used to access protected resources. |
| **Refresh token** | Credential used to obtain new access tokens. |
| **Hashing** | One-way transformation of data. |
| **Encryption** | Reversible protection of data using a key. |
| **Validation** | Check whether input meets requirements. |
| **SQL injection** | Attack involving malicious SQL input. |
| **XSS** | Cross-site scripting. |
| **CSRF** | Cross-site request forgery. |
| **Secrets** | Sensitive values such as passwords and API keys. |

> [!WARNING]
> Never commit passwords, tokens, API keys or real `.env` files.

[↑ Back to contents](#contents)

---

<a name="section-9"></a>

## 09 · Testing & Deployment

| Term | Meaning |
| :--- | :--- |
| **Unit testing** | Test individual units of code. |
| **Integration testing** | Test connected components. |
| **End-to-end testing** | Test complete application workflows. |
| **Postman** | API development and testing tool. |
| **Localhost** | The current computer via loopback networking. |
| **Port** | Number identifying a network service endpoint. |
| **Hosting** | Make an application accessible over a network. |
| **Deployment** | Release an application into an environment. |
| **Production** | Live environment for actual users. |
| **Development** | Environment used to build the application. |
| **Staging environment** | Pre-production testing environment. |
| **CI** | Continuous integration. |
| **CD** | Continuous delivery or deployment. |
| **Logs** | Recorded application events. |
| **Health check** | Check whether a service is functioning. |

[↑ Back to contents](#contents)

---

<a name="section-10"></a>

## 10 · Team Collaboration

| Term | Meaning |
| :--- | :--- |
| **Requirement** | What the application needs to accomplish. |
| **Task** | Individual unit of work. |
| **Issue** | Tracked task, problem or request. |
| **Milestone** | Significant project checkpoint. |
| **Blocker** | Problem preventing progress. |
| **Stand-up** | Short team progress discussion. |
| **Codebase** | Collection of project source code. |
| **Technical debt** | Future maintenance cost of current technical compromises. |
| **Documentation** | Written explanation of the project and its usage. |

[↑ Back to contents](#contents)

---

## Team integration at a glance

```mermaid
flowchart LR
    A[React + Vite] <-->|HTTP / JSON| B[Spring Boot]
    B <-->|JPA / Hibernate| C[(MySQL)]
    D[Liquibase] -->|Schema migrations| C
```

**Learn together. Build together. Review together.**

This glossary is a living document. Suggest additions through pull requests as our preparation progresses.
