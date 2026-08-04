# Cascade Technologies — Tech Hub & Forum: Architecture

This prototype is a fully designed, clickable front-end (static HTML/CSS/JS,
mock data, no real backend yet). This document covers the pieces that need
real server-side work before launch: the sitemap, database schema, and API
structure, plus notes on what a production build would add.

## 1. Sitemap / Information Architecture

```
/                      Home
/about                 About (mission, vision, team, partners)
/tech-hub              Articles, tutorials, research, whitepapers
/learning               Learning paths, courses, downloads
/forum                 Category list + thread list
/forum/thread/:id       Single thread, replies, best answer
/events                 Event list + featured/countdown
/projects               Project showcase
/contact                Contact form + FAQ
/login                  Login / register
/dashboard              User dashboard (activity, learning, events)
/admin                  Admin dashboard (users, moderation, analytics)
```

## 2. User journeys (high level)

- **Visitor → Member**: browses tech hub or forum → hits a content gate
  (e.g. "reply" or "download") → prompted to register → verified email →
  lands on dashboard.
- **Member → Verified contributor**: applies for verification (professional
  proof) → admin approves → gains "verified" badge → resources they post
  carry that badge.
- **Member asks a question**: posts thread → community replies → OP marks
  a reply as "best answer" → reputation awarded to both OP and answerer.
- **Admin moderation**: flagged post appears in queue → admin reviews →
  approve, edit, or remove + warn/ban the poster.

## 3. Database schema (relational, e.g. PostgreSQL)

```sql
users (
  id, username, email, password_hash, role ENUM('visitor','member','verified','admin'),
  reputation INT DEFAULT 0, avatar_url, bio, created_at
)

badges (id, name, description, icon)
user_badges (user_id, badge_id, awarded_at)

categories (id, name, slug, description, parent_id NULL) -- supports subcategories

threads (
  id, category_id, user_id, title, body, view_count DEFAULT 0,
  is_pinned BOOLEAN, is_locked BOOLEAN, created_at, updated_at
)

replies (
  id, thread_id, user_id, parent_reply_id NULL, body,
  is_best_answer BOOLEAN DEFAULT false, created_at
)

votes (id, user_id, votable_type ENUM('thread','reply'), votable_id, value SMALLINT) -- +1/-1

tags (id, name)
thread_tags (thread_id, tag_id)

mentions (id, reply_id, mentioned_user_id)

notifications (id, user_id, type, payload JSONB, is_read BOOLEAN, created_at)

articles (id, author_id, title, slug, body, category ENUM('article','tutorial','research','whitepaper','news'), published_at)

courses (id, title, description, path_id NULL)
learning_paths (id, title, description)
course_progress (user_id, course_id, percent_complete, completed_at)

resources ( -- downloadable files (checklists, templates, slides)
  id, uploader_id, title, file_url, resource_type, download_count DEFAULT 0
)

events (id, title, description, type ENUM('hackathon','workshop','conference','meetup'),
  starts_at, ends_at, location, is_online BOOLEAN)
event_registrations (event_id, user_id, registered_at)

projects (id, submitter_id, title, description, category ENUM('community','startup','research'), repo_url, created_at)

reports (id, reporter_id, reportable_type, reportable_id, reason, status ENUM('pending','resolved','dismissed'), created_at)
```

## 4. API structure (REST)

```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/users/:id
PATCH  /api/users/:id

GET    /api/categories
GET    /api/categories/:id/threads
POST   /api/threads
GET    /api/threads/:id
POST   /api/threads/:id/replies
POST   /api/replies/:id/best-answer
POST   /api/votes                      { votable_type, votable_id, value }

GET    /api/articles?category=&q=
GET    /api/learning/paths
GET    /api/learning/courses/:id/progress
GET    /api/resources
POST   /api/resources                   (verified members only)

GET    /api/events
POST   /api/events/:id/register

GET    /api/projects
POST   /api/projects

POST   /api/reports
GET    /api/admin/reports?status=pending
PATCH  /api/admin/reports/:id
GET    /api/admin/analytics/overview
```

Auth: JWT access + refresh token pair, role-based middleware
(`visitor < member < verified < admin`) gating routes like resource uploads
and moderation actions.

## 5. What's built vs. what's next

**Built (this prototype):** every page listed in the sitemap, fully
responsive, dark/light theme, working client-side interactions (search
filtering, vote counters, tab switching, countdown timer) against mock
data that resets on page reload.

**Needed for a real launch:**
1. A backend service (Node/Express, Django, or similar) implementing the
   API above against the schema above.
2. Real authentication (password hashing, session/JWT handling, email
   verification for the "verified" badge flow).
3. A rich text editor library (e.g. TipTap or Quill) wired to the reply
   form for real formatting, mentions, and code blocks.
4. File storage (e.g. S3-compatible bucket) for resource downloads and
   project submissions.
5. Moderation tooling with real flag/ban/warn actions and an audit log.
6. Search — either database full-text search or a dedicated index
   (e.g. Meilisearch) once content volume grows past what `LIKE` queries
   handle well.
