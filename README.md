# Okunec2271_database_project

<img width="1051" height="806" alt="image" src="https://github.com/user-attachments/assets/c45b78e8-fc31-403c-a30b-c87ee876d910" />






-- Table: okunec.audit_log

-- DROP TABLE IF EXISTS okunec.audit_log;

CREATE TABLE IF NOT EXISTS okunec.audit_log
(
    log_id integer NOT NULL DEFAULT nextval('okunec.audit_log_log_id_seq'::regclass),
    table_name character varying(50) COLLATE pg_catalog."default" NOT NULL,
    operation character(1) COLLATE pg_catalog."default" NOT NULL,
    old_data jsonb,
    new_data jsonb,
    changed_by character varying(100) COLLATE pg_catalog."default" DEFAULT CURRENT_USER,
    changed_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
    ip_address inet,
    CONSTRAINT audit_log_pkey PRIMARY KEY (log_id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.audit_log
    OWNER to student;






-- Table: okunec.authors

-- DROP TABLE IF EXISTS okunec.authors;

CREATE TABLE IF NOT EXISTS okunec.authors
(
    author_id integer NOT NULL DEFAULT nextval('okunec.authors_author_id_seq'::regclass),
    name character varying(100) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT authors_pkey PRIMARY KEY (author_id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.authors
    OWNER to student;








-- Table: okunec.characters

-- DROP TABLE IF EXISTS okunec.characters;

CREATE TABLE IF NOT EXISTS okunec.characters
(
    character_id integer NOT NULL DEFAULT nextval('okunec.characters_character_id_seq'::regclass),
    name character varying(100) COLLATE pg_catalog."default" NOT NULL,
    description text COLLATE pg_catalog."default",
    gender character varying(20) COLLATE pg_catalog."default",
    race character varying(50) COLLATE pg_catalog."default",
    work_id integer NOT NULL,
    CONSTRAINT characters_pkey PRIMARY KEY (character_id),
    CONSTRAINT characters_work_id_fkey FOREIGN KEY (work_id)
        REFERENCES okunec.works (work_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.characters
    OWNER to student;
-- Index: idx_characters_work_id

-- DROP INDEX IF EXISTS okunec.idx_characters_work_id;

CREATE INDEX IF NOT EXISTS idx_characters_work_id
    ON okunec.characters USING btree
    (work_id ASC NULLS LAST)
    WITH (fillfactor=100, deduplicate_items=True)
    TABLESPACE pg_default;

-- Trigger: audit_characters_changes

-- DROP TRIGGER IF EXISTS audit_characters_changes ON okunec.characters;

CREATE OR REPLACE TRIGGER audit_characters_changes
    AFTER INSERT OR DELETE OR UPDATE 
    ON okunec.characters
    FOR EACH ROW
    EXECUTE FUNCTION okunec.log_audit_changes();






-- Table: okunec.genres

-- DROP TABLE IF EXISTS okunec.genres;

CREATE TABLE IF NOT EXISTS okunec.genres
(
    genre_id integer NOT NULL DEFAULT nextval('okunec.genres_genre_id_seq'::regclass),
    name character varying(50) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT genres_pkey PRIMARY KEY (genre_id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.genres
    OWNER to student;




-- Table: okunec.statuses

-- DROP TABLE IF EXISTS okunec.statuses;

CREATE TABLE IF NOT EXISTS okunec.statuses
(
    status_id integer NOT NULL DEFAULT nextval('okunec.statuses_status_id_seq'::regclass),
    name character varying(50) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT statuses_pkey PRIMARY KEY (status_id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.statuses
    OWNER to student;








  -- Table: okunec.studios

-- DROP TABLE IF EXISTS okunec.studios;

CREATE TABLE IF NOT EXISTS okunec.studios
(
    studio_id integer NOT NULL DEFAULT nextval('okunec.studios_studio_id_seq'::regclass),
    name character varying(100) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT studios_pkey PRIMARY KEY (studio_id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.studios
    OWNER to student;







-- Table: okunec.user_audit

-- DROP TABLE IF EXISTS okunec.user_audit;

CREATE TABLE IF NOT EXISTS okunec.user_audit
(
    audit_id integer NOT NULL DEFAULT nextval('okunec.user_audit_audit_id_seq'::regclass),
    user_id integer NOT NULL,
    action_type character varying(20) COLLATE pg_catalog."default" NOT NULL,
    old_username character varying(50) COLLATE pg_catalog."default",
    new_username character varying(50) COLLATE pg_catalog."default",
    old_email character varying(100) COLLATE pg_catalog."default",
    new_email character varying(100) COLLATE pg_catalog."default",
    changed_by character varying(100) COLLATE pg_catalog."default",
    changed_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT user_audit_pkey PRIMARY KEY (audit_id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.user_audit
    OWNER to student;





-- Table: okunec.user_favorite_works

-- DROP TABLE IF EXISTS okunec.user_favorite_works;

CREATE TABLE IF NOT EXISTS okunec.user_favorite_works
(
    user_id integer NOT NULL,
    work_id integer NOT NULL,
    added_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT user_favorite_works_pkey PRIMARY KEY (user_id, work_id),
    CONSTRAINT user_favorite_works_user_id_fkey FOREIGN KEY (user_id)
        REFERENCES okunec.users (user_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT user_favorite_works_work_id_fkey FOREIGN KEY (work_id)
        REFERENCES okunec.works (work_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.user_favorite_works
    OWNER to student;
-- Index: idx_favorites_cover

-- DROP INDEX IF EXISTS okunec.idx_favorites_cover;

CREATE INDEX IF NOT EXISTS idx_favorites_cover
    ON okunec.user_favorite_works USING btree
    (user_id ASC NULLS LAST, work_id ASC NULLS LAST)
    INCLUDE(added_at)
    WITH (fillfactor=100, deduplicate_items=True)
    TABLESPACE pg_default;







-- Table: okunec.users

-- DROP TABLE IF EXISTS okunec.users;

CREATE TABLE IF NOT EXISTS okunec.users
(
    user_id integer NOT NULL DEFAULT nextval('okunec.users_user_id_seq'::regclass),
    username character varying(50) COLLATE pg_catalog."default" NOT NULL,
    email character varying(255) COLLATE pg_catalog."default" NOT NULL,
    password_hash character varying(255) COLLATE pg_catalog."default" NOT NULL,
    created_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT users_pkey PRIMARY KEY (user_id),
    CONSTRAINT users_email_key UNIQUE (email),
    CONSTRAINT users_username_key UNIQUE (username)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.users
    OWNER to student;
-- Index: idx_users_cover

-- DROP INDEX IF EXISTS okunec.idx_users_cover;

CREATE INDEX IF NOT EXISTS idx_users_cover
    ON okunec.users USING btree
    (user_id ASC NULLS LAST, created_at ASC NULLS LAST)
    INCLUDE(username)
    WITH (fillfactor=100, deduplicate_items=True)
    TABLESPACE pg_default;

-- Trigger: audit_user_details

-- DROP TRIGGER IF EXISTS audit_user_details ON okunec.users;

CREATE OR REPLACE TRIGGER audit_user_details
    AFTER INSERT OR DELETE OR UPDATE 
    ON okunec.users
    FOR EACH ROW
    EXECUTE FUNCTION okunec.log_user_changes();

-- Trigger: audit_users_changes

-- DROP TRIGGER IF EXISTS audit_users_changes ON okunec.users;

CREATE OR REPLACE TRIGGER audit_users_changes
    AFTER INSERT OR DELETE OR UPDATE 
    ON okunec.users
    FOR EACH ROW
    EXECUTE FUNCTION okunec.log_audit_changes();

-- Trigger: cascade_user_favorites_delete

-- DROP TRIGGER IF EXISTS cascade_user_favorites_delete ON okunec.users;

CREATE OR REPLACE TRIGGER cascade_user_favorites_delete
    BEFORE DELETE
    ON okunec.users
    FOR EACH ROW
    EXECUTE FUNCTION okunec.cascade_delete_user_favorites();






-- Table: okunec.work_author

-- DROP TABLE IF EXISTS okunec.work_author;

CREATE TABLE IF NOT EXISTS okunec.work_author
(
    work_id integer NOT NULL,
    author_id integer NOT NULL,
    CONSTRAINT work_author_pkey PRIMARY KEY (work_id, author_id),
    CONSTRAINT work_author_author_id_fkey FOREIGN KEY (author_id)
        REFERENCES okunec.authors (author_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT work_author_work_id_fkey FOREIGN KEY (work_id)
        REFERENCES okunec.works (work_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.work_author
    OWNER to student;






-- Table: okunec.work_studio

-- DROP TABLE IF EXISTS okunec.work_studio;

CREATE TABLE IF NOT EXISTS okunec.work_studio
(
    work_id integer NOT NULL,
    studio_id integer NOT NULL,
    CONSTRAINT work_studio_pkey PRIMARY KEY (work_id, studio_id),
    CONSTRAINT work_studio_studio_id_fkey FOREIGN KEY (studio_id)
        REFERENCES okunec.studios (studio_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT work_studio_work_id_fkey FOREIGN KEY (work_id)
        REFERENCES okunec.works (work_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.work_studio
    OWNER to student;





-- Table: okunec.work_types

-- DROP TABLE IF EXISTS okunec.work_types;

CREATE TABLE IF NOT EXISTS okunec.work_types
(
    type_id integer NOT NULL DEFAULT nextval('okunec.work_types_type_id_seq'::regclass),
    name character varying(50) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT work_types_pkey PRIMARY KEY (type_id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.work_types
    OWNER to student;







-- Table: okunec.works

-- DROP TABLE IF EXISTS okunec.works;

CREATE TABLE IF NOT EXISTS okunec.works
(
    work_id integer NOT NULL DEFAULT nextval('okunec.works_work_id_seq'::regclass),
    original_title character varying(255) COLLATE pg_catalog."default" NOT NULL,
    english_title character varying(255) COLLATE pg_catalog."default",
    synopsis text COLLATE pg_catalog."default",
    n_chapters integer,
    n_volumes integer,
    status_id integer,
    published_from date,
    published_to date,
    age_rating character varying(20) COLLATE pg_catalog."default",
    type_id integer,
    genre_id integer,
    CONSTRAINT works_pkey PRIMARY KEY (work_id),
    CONSTRAINT works_genre_id_fkey FOREIGN KEY (genre_id)
        REFERENCES okunec.genres (genre_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT works_status_id_fkey FOREIGN KEY (status_id)
        REFERENCES okunec.statuses (status_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT works_type_id_fkey FOREIGN KEY (type_id)
        REFERENCES okunec.work_types (type_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS okunec.works
    OWNER to student;
-- Index: idx_works_cover

-- DROP INDEX IF EXISTS okunec.idx_works_cover;

CREATE INDEX IF NOT EXISTS idx_works_cover
    ON okunec.works USING btree
    (work_id ASC NULLS LAST)
    INCLUDE(original_title)
    WITH (fillfactor=100, deduplicate_items=True)
    TABLESPACE pg_default;
-- Index: idx_works_published_from

-- DROP INDEX IF EXISTS okunec.idx_works_published_from;

CREATE INDEX IF NOT EXISTS idx_works_published_from
    ON okunec.works USING btree
    (published_from ASC NULLS LAST)
    WITH (fillfactor=100, deduplicate_items=True)
    TABLESPACE pg_default;
-- Index: idx_works_type_id

-- DROP INDEX IF EXISTS okunec.idx_works_type_id;

CREATE INDEX IF NOT EXISTS idx_works_type_id
    ON okunec.works USING btree
    (type_id ASC NULLS LAST)
    WITH (fillfactor=100, deduplicate_items=True)
    TABLESPACE pg_default;

-- Trigger: audit_works_changes

-- DROP TRIGGER IF EXISTS audit_works_changes ON okunec.works;

CREATE OR REPLACE TRIGGER audit_works_changes
    AFTER INSERT OR DELETE OR UPDATE 
    ON okunec.works
    FOR EACH ROW
    EXECUTE FUNCTION okunec.log_audit_changes();

-- Trigger: cascade_work_favorites_delete

-- DROP TRIGGER IF EXISTS cascade_work_favorites_delete ON okunec.works;

CREATE OR REPLACE TRIGGER cascade_work_favorites_delete
    BEFORE DELETE
    ON okunec.works
    FOR EACH ROW
    EXECUTE FUNCTION okunec.cascade_delete_work_favorites();

-- Trigger: check_work_delete

-- DROP TRIGGER IF EXISTS check_work_delete ON okunec.works;

CREATE OR REPLACE TRIGGER check_work_delete
    BEFORE DELETE
    ON okunec.works
    FOR EACH ROW
    EXECUTE FUNCTION okunec.prevent_work_delete_with_favorites();


  
