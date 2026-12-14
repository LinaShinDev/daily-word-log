# Daily Word Log 

> **Personal Faith & Daily Meditation Tracking Web Application**  
> A mobile-friendly web application designed to capture daily Scripture verses, personal reflections, and prayer notes—helping users track spiritual growth, manage weekly habits, and explore keyword trends over time.

**[Service Link]** https://daily-word-project.vercel.app/

---

## Background & Motivation
- **The Problem:** Writing quiet time (QT) notes in physical notebooks often leads to forgotten insights and lost momentum. Existing apps often enforce rigid single-entry limits, lack habit tracking, or offer rigid daily devotionals.

- **The Solution:** A flexible, user-driven digital log where users can record **unlimited Scripture entries** per day, attach custom QT sources, manage **weekly faith goals with day-by-day habit tracking (Smart Fallback)**, tag key themes, and leverage **AI-powered tag extraction** for seamless keyword organization.


---

## Tech Stack & Architecture

### Frontend
- **Framework:** React.js (Vite)
- **Styling:** Tailwind CSS (Mobile-first PWA responsive design)
- **State Management & Routing:** React Context API / React Router


### Backend & Database (Polyglot Microservice)
- **Core Main Backend:** Java 17 / Spring Boot (Spring Web, Spring Data JPA, Lombok)
- **AI Execution Microservice:** Python 3.11 / FastAPI (Uvicorn)
- **Database:** PostgreSQL on Supabase (`UUID` primary keys, standard JDBC connection, Spring Data JPA / Hibernate ORM)
- **Authentication & Security:** Spring Security `BCryptPasswordEncoder` & `jjwt` (JWT-based secure authentication & persistent sessions)


### AI / MLOps Features
- **AI Tag Extraction:** Integrated OpenAI (`gpt-4o-mini`) API endpoint (`/api/v1/ai/extract-tags`) with a robust rule-based mock engine fallback.
- **Planned Expansion:** Vector search / RAG for theological book recommendations and weekly AI spiritual reports.


---

## Key Features

1. **Flexible Meditation & Scripture Log**
   - Unlimited daily entry registration with AI-assisted or user-defined custom tag management.

2. **Weekly Goal Tracker & Habit Grid (일~토)**
   - Day-by-day toggle tracking with automated PostgreSQL `ON CONFLICT` Upsert persistence.
   - **Smart Fallback System:** Automatically loads current week goals; if none exist, intelligently fetches the previous week's goal text while resetting habit check states for a fresh start.

3. **AI-Powered Keyword Tagging**
   - Automatically extracts core spiritual keywords and themes from meditation notes.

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
    user_detail ||--{ user_push_subscriptions : references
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

    user_push_subscriptions (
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


