# Daily Word Log

> A mobile-first web application for recording daily QT/meditations, prayers,
> sermons, fellowship gatherings, and reading progress. Built as a practical
> daily habit tracker and an evolving backend/AI engineering portfolio.

**Live service:** [wordlog.linashin.dev](https://wordlog.linashin.dev)

---

## Overview

Recording quiet time (QT), reading, and weekly habits across scattered notes
makes long-term consistency and pattern tracking difficult. Daily Word Log
brings them into one mobile-friendly app with flexible daily entries, weekly
goal tracking, multi-source book search, and timezone-aware reminders.

## Status

| Area | Status |
|---|---|
| Daily QT / prayer / sermon / gathering logs | Implemented |
| Weekly goals and 6-category dashboard | Implemented |
| Book search (Kakao / Google Books) and reviews | Implemented |
| JWT authentication and user-scoped data access | Implemented |
| Docker deployment with HTTPS on a custom domain | Implemented |
| CI/CD (GitHub Actions → GHCR → Lightsail) | Implemented |
| Timezone-aware Web Push reminders | In progress |
| AI book classification and tag recommendation | Planned |
| AI weekly insights | Planned |

## Architecture

```text
React (Vite, Tailwind CSS)
        │  HTTPS (wordlog.linashin.dev)
        ▼
Caddy (TLS termination, automatic certificates)
        ▼
nginx ──▶ Spring Boot (Java 17, MyBatis + JPA)
                    ├──▶ PostgreSQL (Supabase, Singapore)
                    ├──▶ Kakao / Google Books APIs
                    ├──▶ Web Push scheduler (IANA timezones)
                    └──▶ LLM API (planned: classification, tagging)
```

On every push to `main`, GitHub Actions builds the frontend and backend
images, publishes them to GHCR, and deploys them to the Lightsail server
(1 GB), which only pulls images and runs them with Docker Compose — so no
build load lands on the small instance. The deploy step connects with a
dedicated, least-privilege SSH key that is restricted on the server to
running only the deploy script, then smoke-tests the live HTTPS URL.
Caddy terminates TLS with automatically renewed certificates and reverse
proxies to nginx, which serves the frontend and proxies `/api/` requests
to the backend.

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS (mobile-first, PWA-ready)
- **Backend:** Java 17, Spring Boot, Spring Security (JWT), MyBatis,
  Spring Data JPA / Hibernate
- **Database:** PostgreSQL on Supabase (UUID identifiers,
  `TIMESTAMPTZ` / `OffsetDateTime` consistency)
- **Infrastructure:** Docker Compose, Caddy, nginx, AWS Lightsail
  (Singapore), GitHub Actions CI/CD, GHCR

## Key Engineering Decisions

- **MyBatis + JPA together:** JPA for domain persistence, MyBatis for
  tailored aggregation queries behind the weekly dashboard.
- **Timezone-safe reminders:** each push subscription stores its IANA
  timezone, preferred time, and `last_notified_date`, so a 09:00 local
  reminder follows the user across timezones (e.g. Seoul → London) without
  duplicate sends.
- **Small-instance deployment:** JVM heap capped (`-Xmx512m`), Hikari pool
  limited to 5, container log rotation, and pull-only deployment keep the
  service stable on a 1 GB instance.
- **Secrets via environment:** configuration is injected through environment
  variables; no secret files are baked into images or committed.
- **Practical AI integration (planned):** statistics are computed in
  SQL/Java; the LLM is used only for classification, tag recommendation,
  and interpretation, with structured JSON output and fallbacks.

## Key Features

1. **Daily spiritual & routine logging** — QT, meditations, prayers,
   sermons, and gatherings with timestamps and tags.
2. **Weekly goal & habit tracker** — day-by-day completion with upsert
   persistence and week-to-week fallback.
3. **Book curation & search** — internal catalogue first, then Kakao
   (Korean) and Google Books (English) fallback search, with per-user
   status, progress, rating, and reviews.
4. **Weekly 6-category dashboard** — aggregated counts for total activity,
   QT, reading, gatherings, sermons, and prayer.
5. **Timezone-aware push reminders** — per-device schedule with duplicate
   send guards.

## Source Code

The source repository is private because the service stores personal
reflections and prayer records. This page documents the architecture,
engineering decisions, and current status of the live service.

## Roadmap

- AI Christian-book classification (3 categories), then tag recommendation
- AI weekly insights with fallback handling
- Reboot-recovery verification


---

## Database Schema (PostgreSQL DDL)
```mermaid 
erDiagram
    login_user ||--o{ user_detail : references
    category ||--o{ category : references
    category ||--o{ institute : references
    category ||--o{ user_detail : references
    category ||--o{ daily_quotes : references
    category ||--o{ book_item : references
    user_detail ||--o{ user_qt : references
    user_detail ||--o{ daily_log : references
    user_detail ||--o{ weekly_goals : references
    user_detail ||--o{ user_push_subscriptions : references
    institute ||--o{ user_qt : references
    daily_log ||--o{ word_entries : references
    user_detail ||--o{ user_tag : references
    content_tag ||--o{ user_tag : references
    word_entries ||--o{ user_tag : references
    user_detail ||--o| user_setting : references
    user_detail ||--o{ user_book_status : references
    daily_quotes ||--o{ quote_translation : references
    book_item ||--o{ user_book_status : references
    

    
    login_user {
        UUID login_user_code PK
        VARCHAR(255) email
        VARCHAR(255) enc_pw
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
    }

    user_detail {
        UUID user_detail_code PK
        VARCHAR(255) name
        DATE birth_date
        BigInt denomination_code FK "category.category_code"
        int worship_count
        BOOLEAN is_serving
        BOOLEAN do_qt
        BigInt qt_media FK "category.category_code"
        VARCHAR(255) qt_etc
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
        UUID login_user_code FK
    }

    user_setting {
        BigInt user_setting_code PK
        UUID user_detail_code FK
        BOOLEAN ai_book_recommend_yn
        BOOLEAN qt_check_yn
        BOOLEAN daily_prayer_yn
        BOOLEAN examen_prayer_yn
        VARCHAR(10) language_code
        time qt_notify_time
        time daily_prayer_notify_time
        time examen_prayer_notify_time
        timestamp updated_dt
    }

    category {
        BigInt category_code PK
        VARCHAR(255) category_name
        BigInt parent_category_code FK "category.category_code"
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
    }

    institute {
        BigInt institute_code PK
        VARCHAR(255) institute_name
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
        BigInt institute_type_code FK "category.category_code"
    }

    user_qt {
        BigInt user_qt_code PK
        DATE start_dt
        BigInt institute_code FK
        DATE end_dt
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
        UUID user_detail_code FK
    }

    daily_log {
        BigInt daily_log_code PK
        UUID user_detail_code FK
        Varchar(255) type 
        DATE meditation_date
        BOOLEAN is_completed
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
    }

    word_entries {
        UUID word_entry_code PK
        TEXT bible_verse
        TEXT content
        Varchar(20) category
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
        BigInt daily_log_code FK
        BOOLEAN public_yn
    }

    content_tag {
        BigInt content_tag_code PK
        VARCHAR(255) tag_name
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
    }

    user_tag {
        UUID user_detail_code PK, FK
        BigInt content_tag_code PK, FK
        UUID word_entry_code PK, FK
    }

    daily_quotes {
        BigInt daily_quote_code PK
        BigInt category_code
        VARCHAR(255) source
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
    }

    quote_translation {
        BigInt quote_translation_code PK
        BigInt daily_quote_code
        VARCHAR(10) language_code
        TEXT content
        TEXT meditation_guide 
        VARCHAR(255) keyword 
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
        TIMESTAMPTZ delete_dt
    }

    weekly_goals {
        BIGSERIAL weekly_goal_code PK
        UUID user_detail_code 
        DATE start_date 
        VARCHAR(255) goal_content
        BOOLEAN is_sun 
        BOOLEAN is_mon 
        BOOLEAN is_tue 
        BOOLEAN is_wed 
        BOOLEAN is_thu 
        BOOLEAN is_fri 
        BOOLEAN is_sat
        BOOLEAN is_copied
        
        TIMESTAMPTZ insert_dt
        TIMESTAMPTZ update_dt
    }

    book_item {
        BIGSERIAL book_item_code PK
        UUID book_uuid
        varchar(255) title
        varchar(255) author
        varchar(255) publisher
        varchar(50) isbn
        TEXT description
        TEXT cover_image
        BigInt genre_code
        varchar(50) curation_type_code
        varchar(10) language_code
        TIMESTAMPTZ insert_dt
    }

    user_book_status {
        BIGSERIAL status_code PK
        UUID user_detail_code 
        BigInt book_item_code 
        Varchar(20) status 
        Int progress 
        Int rating  
        TEXT review 
        DATE start_date 
        DATE finish_date 
        TIMESTAMPTZ insert_dt 
        TIMESTAMPTZ update_dt 
    }

    user_push_subscriptions {
       BIGSERIAL push_subscription_code  PK
       UUID user_detail_code        
       TEXT endpoint               
       TEXT p256dh_key              
       TEXT auth_key                
       VARCHAR(20) device_type            
       VARCHAR(100) device_name            
       BOOLEAN is_enabled              
       VARCHAR(64)  timezone               
       SMALLINT notify_hour             
       SMALLINT notify_minute           
       DATE last_notified_date     
       INTEGER failure_count           
       TIMESTAMPTZ insert_dt               
       TIMESTAMPTZ update_dt               
       TIMESTAMPTZ delete_dt              
    }


