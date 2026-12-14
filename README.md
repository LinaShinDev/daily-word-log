# Daily Word Log

> **Personal Faith, Habit & Reading Tracking Web Application**  
> A mobile-first web application for recording daily QT/meditations, prayers, sermons, fellowship gatherings, and reading progress—built as a practical daily habit tracker and an evolving backend/AI engineering portfolio.

**[Live Service]** https://daily-word-project.vercel.app/

---

## Overview & Motivation
- **Problem:** Recording quiet time (QT), reading, and weekly habits across scattered notes or rigid apps makes long-term consistency and pattern tracking difficult.
- **Solution:** A unified, mobile-friendly web app supporting flexible daily entries, weekly goal/habit tracking, multi-source book search & reviews, timezone-aware push notifications, and AI-assisted insights.

---

## Architecture & Tech Stack

### System Flow
`React (Vite, Tailwind CSS)` ──▶ `Spring Boot (MyBatis & JPA)` ──▶ `PostgreSQL (Supabase)`  
                                      ├──▶ `Book Search APIs (Kakao / Google Books)`  
                                      ├──▶ `Web Push / Scheduler (IANA Timezone)`  
                                      └──▶ `AI Service / LLM API (Tags, Summary & Book Recommendation)`

### Tech Stack
- **Frontend:** React, Vite, Tailwind CSS (Mobile-first responsive / PWA-ready)
- **Backend:** Java 17+, Spring Boot, Spring Security (JWT), MyBatis, Spring Data JPA / Hibernate
- **Database:** PostgreSQL on Supabase (`UUID` identifiers, `OffsetDateTime` / `TIMESTAMPTZ` consistency)
- **AI & Notifications:** LLM/AI integration for keyword tagging, weekly insights & book recommendations; Web Push subscriptions with IANA timezone (`Asia/Seoul`, `Europe/London`, etc.) scheduling

### Key Engineering Decisions
- **Java / Spring Boot Consolidation:** Consolidated core backend logic onto Java and Spring Boot (combining MyBatis for tailored queries/aggregations with JPA) to leverage production backend experience, strong typing, and consistent domain modeling.
- **Timezone-Safe Daily Push Notifications:** Stores device info, IANA timezone, notification time, and `last_notified_date` so daily 09:00 local notifications adapt across timezones (such as moving between Seoul and London) without duplicate sends.

- ### Security & Architecture Rationale
- **Privacy-First Backend Choice (Java / Spring Boot):** Because personal faith notes, prayers, and reflections contain sensitive personal context, Java and Spring Boot were chosen to prioritize structured domain modeling, security controls, and long-term maintainability.
- **Practical AI Integration:** Rather than over-engineering custom model hosting upfront, external AI API integration was adopted to deliver practical features (keyword extraction, reading recommendations, and user analytics) quickly while keeping room for structured prompts, fallbacks, and future MLOps expansion.


### Access Control & Sharing Model
- **JWT Auth & Ownership Isolation:** Authenticated via JWT, enforcing user-scoped access so private reflections and personal records remain restricted to the owner.
- **Selective Sharing & Future Verse Feed:** Supports public visibility options on reading records, with planned expansion for browsing public reflections filtered by Bible verse.

### Current Status & Upcoming Work
- **In Progress:** Core backend domain stabilization, book search/reviews, weekly activity aggregation, and timezone-aware daily push notifications.
- **Planned:** AI features (book recommendations, weekly insights/summaries) and cloud deployment / CI/CD pipeline refinement.

---

## Key Features
1. **Daily Spiritual & Routine Logging:** Track QT, meditations, prayers, sermons, and gatherings with structured timestamps and tags.
2. **Weekly Goal & Habit Tracker:** Manage weekly goals and day-by-day completion with upsert persistence and smart week-to-week fallback.
3. **Book Curation, Search & Multi-Review:** Prioritize internal `book_item` records with fallback search across Korean (Kakao) and English (Google Books) sources, plus multi-review management per book.
4. **Weekly 6-Category Dashboard:** Aggregates weekly counts across total activity, QT, reading (`bookCount`), gatherings, sermons, and prayer.
5. **Timezone-Aware Push Notifications:** Schedules daily local 09:00 reminders across devices using user timezone and `last_notified_date` guards.
6. **AI Tagging & Planned AI Insights:** Extracts keywords from notes and expands into weekly summaries and personalized book recommendations.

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
        BigInt user_detail_code 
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


