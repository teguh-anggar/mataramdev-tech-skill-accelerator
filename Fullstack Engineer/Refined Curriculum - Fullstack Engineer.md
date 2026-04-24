# Tech Skills Accelerator: Refined Curriculum & Learning Schedule
## Track: Fullstack Engineer — Q2-Q3 2026 Cohort

---

## Program Overview

| Item | Details |
|------|---------|
| Duration | 16 Weeks (4 Months) |
| Commitment | 10-12 hours/week per participant |
| Class Schedule | Friday 20:00 - 21:00 & Saturday 18:30 - 19:30 (WITA) |
| Self-Study | ~8-10 hours/week (assignments, projects, reading) |
| Group Size | 5-10 participants |
| Output | Portfolio projects + Industry readiness |
| Target Cert | AWS Developer Associate |

**Market Context:** Demand for fullstack developers with AI integration skills is growing 30% YoY, driven by the need for intelligent web applications.

---

## Session Time Block

Each weekly session (1 hour) is structured as:

| Block | Duration | Activity |
|-------|----------|----------|
| Review & Q&A | 10 min | Discuss previous week's assignment, troubleshoot blockers |
| Lecture & Demo | 30 min | Core concepts with live coding/demo |
| Lab Kickoff | 15 min | Start hands-on exercise, get initial guidance |
| Wrap-up | 5 min | Assignment briefing, resources for self-study |

Remaining 8-10 hours/week: self-study, project work, and practice.

---

## Phase I: Frontend Mastery (Week 1-4)

### Week 1 — Modern JavaScript/TypeScript Deep Dive

**Learning Objectives:**
- Write production-quality TypeScript with proper type annotations
- Master ES6+ features (destructuring, spread, async/await, modules)
- Build reusable utility functions with type safety

**Materials:**
1. ES6+ features: let/const, arrow functions, template literals, destructuring, spread/rest
2. Promises, async/await, error handling with try/catch
3. Modules: ES modules (import/export), CommonJS, tree shaking concepts
4. TypeScript: types, interfaces, generics, utility types, enums
5. TypeScript config: `tsconfig.json`, strict mode, path aliases
6. Array methods: map, filter, reduce, find, some, every
7. Closures, hoisting, event loop, and execution context

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: TS fundamentals + live utility function coding |
| Saturday | 18:30 - 19:30 | Lab: build a TypeScript utility library with tests |

**Self-Study Assignments:**
- Build a TypeScript utility library (10+ functions with full type coverage)
- Write unit tests using Vitest or Jest
- Set up ESLint + Prettier configuration

**Recommended Resources:**
- Free: [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- Free: [JavaScript.info](https://javascript.info/)
- Free: [Total TypeScript (Matt Pocock)](https://www.totaltypescript.com/)
- Free: [Fireship YouTube - TypeScript](https://www.youtube.com/@Fireship)
- Paid: [Frontend Masters - TypeScript Fundamentals](https://frontendmasters.com/)

**Weekly Milestone:**
- [ ] Can write TypeScript with proper interfaces, generics, and type guards
- [ ] Can explain closures, the event loop, and async behavior
- [ ] Can set up a TS project with linting and testing
- [ ] Submitted: TypeScript utility library with tests

**Deliverable:** TypeScript utility library (GitHub repo)

---

### Week 2 — React 18+ & Next.js 14

**Learning Objectives:**
- Build React components using hooks and modern patterns
- Implement server-side rendering and routing with Next.js 14
- Create responsive layouts with Tailwind CSS

**Materials:**
1. React 18: components, JSX, props, state, hooks (useState, useEffect, useRef, useMemo, useCallback)
2. Custom hooks: extracting logic, reusable patterns
3. React patterns: compound components, render props, HOCs
4. Next.js 14: App Router, server components, client components, layouts
5. File-based routing: dynamic routes, parallel routes, intercepting routes
6. Data fetching: Server Components, `fetch` caching, ISR, streaming
7. Tailwind CSS: utility classes, responsive design, custom theme
8. Styling in Next.js: CSS Modules, Tailwind, CSS-in-JS tradeoffs

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: React hooks + Next.js App Router demo |
| Saturday | 18:30 - 19:30 | Lab: build responsive dashboard with Next.js + Tailwind |

**Self-Study Assignments:**
- Build a responsive dashboard with 3+ pages using Next.js App Router
- Implement server components for data fetching
- Add loading states, error boundaries, and not-found pages

**Recommended Resources:**
- Free: [React Official Docs (react.dev)](https://react.dev/)
- Free: [Next.js Docs](https://nextjs.org/docs)
- Free: [Tailwind CSS Docs](https://tailwindcss.com/docs)
- Free: [Lee Robinson - Next.js YouTube](https://www.youtube.com/@leeerob31)
- Paid: [Epic Web - Kent C. Dodds](https://www.epicweb.dev/)

**Weekly Milestone:**
- [ ] Can build React components with multiple hooks
- [ ] Can create a Next.js app with App Router and server components
- [ ] Can implement responsive layouts with Tailwind
- [ ] Submitted: responsive dashboard with Next.js

**Deliverable:** Responsive dashboard with Next.js (GitHub repo)

---

### Week 3 — State Management & Performance

**Learning Objectives:**
- Implement state management with Zustand or Redux Toolkit
- Optimize React app performance (memoization, code splitting, lazy loading)
- Handle complex state patterns (forms, async state, caching)

**Materials:**
1. State management landscape: local state, context, Zustand, Redux Toolkit, Jotai
2. Zustand: store creation, actions, middleware (persist, devtools, immer)
3. Redux Toolkit: slices, createAsyncThunk, RTK Query
4. Server state: React Query / SWR for data fetching and caching
5. Performance: React.memo, useMemo, useCallback, code splitting, Suspense
6. Bundle analysis: webpack-bundle-analyzer, dynamic imports
7. Form management: React Hook Form + Zod validation
8. Error handling patterns: error boundaries, toast notifications

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: state management patterns + performance profiling demo |
| Saturday | 18:30 - 19:30 | Lab: add state management to dashboard, optimize rendering |

**Self-Study Assignments:**
- Refactor dashboard to use Zustand or Redux Toolkit
- Add React Query for data fetching with caching
- Profile and optimize: reduce unnecessary re-renders, implement lazy loading

**Recommended Resources:**
- Free: [Zustand Docs](https://zustand-demo.pmnd.rs/)
- Free: [Redux Toolkit Docs](https://redux-toolkit.js.org/)
- Free: [React Query (TanStack Query) Docs](https://tanstack.com/query/latest)
- Free: [React Performance - web.dev](https://web.dev/react-performance/)

**Weekly Milestone:**
- [ ] Can implement global state management with Zustand or Redux Toolkit
- [ ] Can use React Query for server state with caching
- [ ] Can profile React performance and fix re-render issues
- [ ] Submitted: optimized app with state management

**Deliverable:** Optimized app with Zustand/Redux (GitHub repo)

---

### Week 4 — AI-Integrated UI (Vercel AI SDK)

**Learning Objectives:**
- Build AI-powered UI components with streaming responses
- Implement chat interfaces and AI-driven interactions
- Handle real-time data streaming in React

**Materials:**
1. Vercel AI SDK: `useChat`, `useCompletion`, `useAssistant` hooks
2. Streaming Server-Sent Events (SSE) in Next.js
3. Building chat UI: message list, input, typing indicators, markdown rendering
4. AI patterns: auto-complete, smart search, content generation, summarization
5. UX considerations: loading states, error handling, fallbacks, rate limiting UI
6. Responsive AI UI: mobile-friendly chat, accessibility
7. Integrating with OpenAI, Anthropic, or local LLM APIs

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: AI SDK + streaming demo with chat interface |
| Saturday | 18:30 - 19:30 | Lab: build chat interface with streaming AI responses |

**Self-Study Assignments:**
- Build a full chat interface with streaming responses
- Add markdown rendering for AI responses (code blocks, links)
- Implement conversation history and persistence

**Recommended Resources:**
- Free: [Vercel AI SDK Docs](https://sdk.vercel.ai/docs)
- Free: [Next.js AI Chatbot Template](https://github.com/vercel/ai-chatbot)
- Free: [Vercel - AI SDK Examples](https://github.com/vercel/ai/tree/main/examples)
- Paid: [Frontend Masters - AI-Assisted Development](https://frontendmasters.com/)

**Weekly Milestone:**
- [ ] Can build a chat interface with streaming AI responses
- [ ] Can use Vercel AI SDK hooks in a Next.js app
- [ ] Understand SSE and real-time streaming patterns
- [ ] Submitted: chat interface with streaming responses

**Deliverable:** Chat interface with streaming responses (GitHub repo)

---

## Phase II: Backend & DevOps (Week 5-8)

### Week 5 — Node.js/Python Backend & APIs

**Learning Objectives:**
- Build production-ready REST APIs with proper error handling
- Implement authentication and authorization (JWT, sessions)
- Design API schemas with input validation

**Materials:**
1. Node.js with Express/Fastify or Python with FastAPI
2. REST API design: resource naming, HTTP methods, status codes, pagination
3. Input validation: Zod (Node) or Pydantic (Python)
4. Authentication: JWT tokens, refresh tokens, session management
5. Authorization: role-based access control (RBAC), middleware
6. Error handling: centralized error middleware, custom error classes
7. Database integration: ORM setup (Prisma/Drizzle or SQLAlchemy)
8. API documentation: OpenAPI/Swagger auto-generation

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: REST API architecture + auth implementation demo |
| Saturday | 18:30 - 19:30 | Lab: build API with auth, validation, and error handling |

**Self-Study Assignments:**
- Build a REST API with CRUD operations for a resource
- Implement JWT authentication with refresh tokens
- Add input validation and comprehensive error handling
- Generate OpenAPI documentation

**Recommended Resources:**
- Free: [FastAPI Docs](https://fastapi.tiangolo.com/)
- Free: [Express.js Docs](https://expressjs.com/)
- Free: [Prisma Docs](https://www.prisma.io/docs)
- Free: [REST API Design Best Practices](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)

**Weekly Milestone:**
- [ ] Can build a REST API with CRUD + auth
- [ ] Can implement JWT authentication with proper token management
- [ ] Can validate input and handle errors consistently
- [ ] Submitted: production-ready API

**Deliverable:** Production-ready API (GitHub repo + API docs)

---

### Week 6 — Serverless & Edge Functions

**Learning Objectives:**
- Deploy serverless functions on Vercel, AWS Lambda, or Cloudflare Workers
- Understand serverless architecture tradeoffs and patterns
- Build event-driven applications

**Materials:**
1. Serverless concepts: FaaS, cold starts, execution limits, pricing models
2. Vercel Serverless Functions / API Routes
3. AWS Lambda with API Gateway
4. Cloudflare Workers for edge computing
5. Event-driven patterns: webhooks, queues (SQS, Upstash)
6. Serverless databases: PlanetScale, Neon, Turso, DynamoDB
7. Edge middleware: authentication, redirects, A/B testing at the edge
8. Serverless limitations and when NOT to use it

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: serverless architecture + deployment demo |
| Saturday | 18:30 - 19:30 | Lab: convert API routes to serverless, deploy to cloud |

**Self-Study Assignments:**
- Deploy an API as serverless functions on Vercel or AWS Lambda
- Implement an edge middleware for auth
- Build an event-driven webhook handler

**Recommended Resources:**
- Free: [Vercel Functions Docs](https://vercel.com/docs/functions)
- Free: [AWS Lambda Docs](https://docs.aws.amazon.com/lambda/)
- Free: [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- Book: *Serverless Architectures on AWS* (Peter Sbarski)

**Weekly Milestone:**
- [ ] Can deploy a serverless function to a cloud platform
- [ ] Understand cold starts, limits, and pricing
- [ ] Can build an edge middleware
- [ ] Submitted: serverless app

**Deliverable:** Serverless app (deployed + GitHub repo)

---

### Week 7 — Databases (SQL + NoSQL) & Caching

**Learning Objectives:**
- Design database schemas for relational and document-based data
- Implement caching strategies for performance
- Handle database migrations and schema evolution

**Materials:**
1. PostgreSQL: schema design, indexes, constraints, transactions, JSON columns
2. MySQL vs PostgreSQL comparison and when to use each
3. NoSQL: MongoDB document modeling, embedding vs referencing
4. Redis: caching patterns (cache-aside, write-through), session storage, rate limiting
5. ORM usage: Prisma (Node.js), SQLAlchemy (Python), Drizzle
6. Database migrations: versioning, rollback strategies
7. Query optimization: EXPLAIN, indexing strategies, N+1 problem
8. Connection pooling and scaling considerations

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: database design + caching patterns demo |
| Saturday | 18:30 - 19:30 | Lab: set up Postgres + Redis, implement caching layer |

**Self-Study Assignments:**
- Design and implement a database schema for a SaaS application
- Add Redis caching to frequently accessed endpoints
- Write and run database migrations
- Analyze slow queries and add appropriate indexes

**Recommended Resources:**
- Free: [PostgreSQL Docs](https://www.postgresql.org/docs/)
- Free: [Prisma - Database Guide](https://www.prisma.io/docs/guides/database)
- Free: [Redis University (free courses)](https://university.redis.com/)
- Free: [Use The Index, Luke](https://use-the-index-luke.com/)

**Weekly Milestone:**
- [ ] Can design a normalized database schema
- [ ] Can implement caching with Redis
- [ ] Can write and run database migrations
- [ ] Can optimize slow queries with indexes
- [ ] Submitted: multi-database architecture

**Deliverable:** Multi-database architecture (GitHub repo + schema docs)

---

### Week 8 — Platform Engineering & Internal DevOps

**Learning Objectives:**
- Set up CI/CD pipelines for automated testing and deployment
- Implement infrastructure-as-code basics
- Configure monitoring and logging for production systems

**Materials:**
1. CI/CD: GitHub Actions workflows, automated testing, deployment pipelines
2. Docker: multi-stage builds, docker-compose for local development
3. Infrastructure-as-Code: Terraform basics or Pulumi
4. Monitoring: application logging, error tracking (Sentry), uptime monitoring
5. Deployment strategies: blue-green, canary, rolling updates
6. Environment management: dev, staging, production configuration
7. Secrets management: environment variables, vault concepts
8. GitHub Actions: workflows, actions, secrets, matrix builds

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: CI/CD pipeline design + GitHub Actions demo |
| Saturday | 18:30 - 19:30 | Lab: build CI/CD pipeline for your project |

**Self-Study Assignments:**
- Set up GitHub Actions for automated testing and deployment
- Create Docker configuration for your application
- Add error tracking with Sentry and structured logging
- Implement deployment to staging environment

**Recommended Resources:**
- Free: [GitHub Actions Docs](https://docs.github.com/en/actions)
- Free: [Docker Docs](https://docs.docker.com/)
- Free: [GitHub Skills - CI/CD](https://skills.github.com/)
- Paid: [Coursera - DevOps on AWS](https://www.coursera.org/professional-certificates/aws-devops-engineering)

**Weekly Milestone:**
- [ ] CI/CD pipeline runs on every PR with tests
- [ ] Docker configuration builds and runs correctly
- [ ] Monitoring and logging are in place
- [ ] Submitted: CI/CD pipeline

**Deliverable:** CI/CD pipeline (GitHub repo + pipeline config)

---

## Phase III: Full Integration (Week 9-12)

### Week 9 — Application Architecture Planning

**Learning Objectives:**
- Design system architecture for a full-stack SaaS application
- Plan API contracts between frontend and backend
- Document architectural decisions

**Materials:**
1. Architecture patterns: monolith, microservices, serverless-first
2. System design: load balancing, CDN, API gateway, message queues
3. API contract design: OpenAPI spec, shared types
4. Database strategy: read replicas, sharding, connection pooling
5. Authentication flow: OAuth 2.0, session management across services
6. Architecture Decision Records (ADR)
7. C4 model for architecture diagrams

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Workshop: architecture design session for capstone |
| Saturday | 18:30 - 19:30 | Review: present architecture, get feedback |

**Self-Study Assignments:**
- Create system architecture diagram using C4 model
- Define API contracts (OpenAPI spec or shared TypeScript types)
- Write Architecture Decision Records for key choices
- Set up project repository with initial structure

**Weekly Milestone:**
- [ ] System architecture diagram is complete
- [ ] API contracts are defined
- [ ] Key architectural decisions are documented
- [ ] Submitted: system architecture diagram

**Deliverable:** System architecture diagram + ADRs

---

### Week 10 — AI Features Integration

**Learning Objectives:**
- Integrate AI features into the full-stack application
- Build backend endpoints that interact with LLM APIs
- Implement streaming AI responses end-to-end

**Materials:**
1. Backend AI integration: API routes calling LLM services
2. Streaming from backend to frontend: SSE, websockets
3. Prompt management: templates, versioning, testing
4. Rate limiting and cost control for AI API calls
5. AI feature UX: loading states, streaming, error fallbacks
6. Background processing for long-running AI tasks

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Workshop: wire up AI backend + streaming endpoints |
| Saturday | 18:30 - 19:30 | Lab: implement 2+ AI features end-to-end |

**Self-Study Assignments:**
- Build backend API routes for AI features
- Implement streaming from LLM API through backend to frontend
- Add rate limiting and error handling for AI endpoints

**Weekly Milestone:**
- [ ] Backend serves AI endpoints with streaming
- [ ] Rate limiting and error handling in place
- [ ] At least 2 AI features are functional
- [ ] Submitted: feature-complete backend

**Deliverable:** Feature-complete backend (GitHub repo)

---

### Week 11 — Frontend/Backend Wiring

**Learning Objectives:**
- Connect frontend to backend with proper error handling
- Implement end-to-end type safety
- Handle real-time features and state synchronization

**Materials:**
1. End-to-end type safety: shared TypeScript types, tRPC or Zod validation
2. Error handling: network errors, API errors, graceful degradation
3. Real-time features: websockets, SSE, optimistic updates
4. Loading patterns: skeletons, progress indicators, streaming UI
5. Testing: unit tests, integration tests, E2E with Playwright
6. Accessibility basics: ARIA, keyboard navigation, screen readers

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Workshop: wire frontend to backend, handle edge cases |
| Saturday | 18:30 - 19:30 | Lab: end-to-end testing, fix integration issues |

**Self-Study Assignments:**
- Wire all frontend pages to backend APIs
- Implement comprehensive error handling on both ends
- Write E2E tests for critical user flows
- Add loading states and optimistic updates

**Weekly Milestone:**
- [ ] All pages are connected to backend APIs
- [ ] Error handling works gracefully on both frontend and backend
- [ ] E2E tests cover critical flows
- [ ] Submitted: end-to-end functionality

**Deliverable:** End-to-end functionality (GitHub repo)

---

### Week 12 — MVP Readiness

**Learning Objectives:**
- Prepare the application for production deployment
- Implement security best practices
- Optimize performance and user experience

**Materials:**
1. Production checklist: env vars, secrets, CORS, CSP headers
2. SEO basics: meta tags, Open Graph, sitemap, robots.txt
3. Performance: Lighthouse audit, image optimization, bundle analysis
4. Security: XSS prevention, CSRF protection, SQL injection prevention, rate limiting
5. Analytics: privacy-friendly analytics (Plausible, Umami)
6. Error monitoring in production: Sentry setup
7. Documentation: README, API docs, deployment guide

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Workshop: production readiness review |
| Saturday | 18:30 - 19:30 | Lab: deploy to production, run final checks |

**Self-Study Assignments:**
- Run Lighthouse audit and fix top issues
- Implement security headers and CORS configuration
- Deploy to production (Vercel, Railway, or AWS)
- Write comprehensive documentation

**Weekly Milestone:**
- [ ] Application passes Lighthouse audit (90+ on all categories)
- [ ] Security headers and CORS are properly configured
- [ ] Application is deployed and accessible
- [ ] Submitted: production-ready SaaS app

**Deliverable:** Production-ready SaaS app (live URL + GitHub repo) — Target: AWS Developer Associate readiness

---

## Phase IV: Launch (Week 13-16)

### Week 13 — Security Hardening Implementation

**Learning Objectives:**
- Identify and fix security vulnerabilities in the application
- Implement OWASP top 10 protections
- Set up security monitoring

**Materials:**
1. OWASP Top 10 for web applications
2. Authentication security: session management, password hashing, MFA
3. Input validation and output encoding
4. Security headers: CSP, HSTS, X-Frame-Options, CORS
5. Dependency auditing: npm audit, Dependabot, Snyk
6. Penetration testing basics for your own app
7. Security logging and incident response

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: web security threats + hardening walkthrough |
| Saturday | 18:30 - 19:30 | Lab: audit and harden your application |

**Weekly Milestone:**
- [ ] Security audit completed with all critical issues fixed
- [ ] Security headers are properly configured
- [ ] Dependencies are audited and up to date
- [ ] Submitted: secure application release

**Deliverable:** Secure application release + security audit report

---

### Week 14 — Load Testing & QA

**Learning Objectives:**
- Perform load testing and identify performance bottlenecks
- Implement automated testing strategy (unit, integration, E2E)
- Optimize application for production traffic

**Materials:**
1. Load testing tools: k6, Artillery, Locust
2. Performance profiling: CPU, memory, database queries
3. Testing strategy: unit tests (Vitest), integration tests, E2E (Playwright)
4. Performance optimization: caching, database queries, CDN
5. Stress testing and capacity planning
6. Bug triage and prioritization

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Lecture: load testing methodology + k6 demo |
| Saturday | 18:30 - 19:30 | Lab: load test your app, identify and fix bottlenecks |

**Weekly Milestone:**
- [ ] Load test completed with baseline metrics
- [ ] Top 3 performance bottlenecks identified and fixed
- [ ] Test suite covers critical paths
- [ ] Submitted: performance report

**Deliverable:** Performance report + optimized application

---

### Week 15 — Interview & Cert Prep

**Learning Objectives:**
- Prepare for fullstack engineering technical interviews
- Study for AWS Developer Associate certification
- Practice system design interviews

**Materials:**
1. Common interview topics: JavaScript, React, Node.js, databases, system design
2. System design interview practice: design Twitter, URL shortener, chat app
3. AWS Developer Associate exam topics: compute, storage, databases, security, deployment
4. Coding interview practice: LeetCode patterns (arrays, trees, graphs)
5. Behavioral interview prep: STAR method for engineering projects
6. Portfolio presentation practice

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Mock technical interview session |
| Saturday | 18:30 - 19:30 | AWS cert practice exam + system design walkthrough |

**Recommended Resources:**
- Free: [AWS Developer Associate Exam Guide](https://aws.amazon.com/certification/certified-developer-associate/)
- Free: [The Odin Project - Interview Prep](https://www.theodinproject.com/paths/full-stack-javascript)
- Paid: [Exercism - Interview Prep Track](https://exercism.org/)
- Book: *System Design Interview* by Alex Xu
- Paid: [A Cloud Guru - AWS Developer Associate](https://acloudguru.com/)

**Weekly Milestone:**
- [ ] Completed 2+ mock interviews
- [ ] Can design a system for common interview questions
- [ ] AWS cert practice exam score 70%+
- [ ] Submitted: practice materials & readiness check

**Deliverable:** Practice exams & readiness check

---

### Week 16 — Demo Day & Graduation

**Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 20:00 - 21:00 | Final demo presentations |
| Saturday | 18:30 - 19:30 | Feedback, career guidance, graduation |

**Requirements:**
- 10-minute live demo of your SaaS application
- Q&A from panel
- Published portfolio (GitHub, blog post, or personal site)

**Deliverable:** Live application demo + published portfolio

---

## Appendix: Recommended Tools & Setup

### Development Environment
- **Node.js 20 LTS** + npm/pnpm
- **VS Code** with extensions: ESLint, Prettier, Tailwind CSS IntelliSense, Prisma
- **Git & GitHub** for version control

### Key Technologies
- Frontend: React 18, Next.js 14, Tailwind CSS, Zustand/Redux Toolkit
- Backend: FastAPI (Python) or Express/Fastify (Node.js)
- Database: PostgreSQL, Redis, Prisma ORM
- AI: Vercel AI SDK, OpenAI/Anthropic APIs
- DevOps: Docker, GitHub Actions, Vercel/AWS

### Certifications (Target)
| Cert | Provider | Cost | Focus |
|------|----------|------|-------|
| AWS Certified Developer - Associate | AWS | ~$300 | Cloud development |
| Meta Frontend Developer | Meta/Coursera | ~$49/mo | Frontend mastery |

### Weekly Time Budget (10-12 hours)
| Activity | Hours |
|----------|-------|
| Class sessions (Fri + Sat) | 2 |
| Reading & tutorials | 2-3 |
| Hands-on coding & labs | 3-4 |
| Project work | 3 |
