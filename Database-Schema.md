# Database Schema

## Users
 - id integer [pk]
 - username string [unique, required]
 - email string [unique, required, email]
 - hashed_password string(binary, 8-20) [required]
 - photo text
 - share_code string(6-20)

## Collections
 - id integer [pk]
 - owner_id integer [fk, Users.id]
 - name string [required]
 - color string
 - status string
 - start_date datetime 
 - deadline datetime
 - estimate datetime
 - lat decimal
 - lng decimal
 - priority integer (0-3)

## Tasks
 - id integer [pk]
 - collection_id integer [fk, Collections.id]
 - owner_id integer [fk, Users.id]
 - name string [required]
 - status string
 - start_date datetime
 - deadline datetime
 - estimate datetime
 - lat decimal
 - lng decimal
 - priority integer (0-3)

## Subtasks
 - id integer [pk]
 - task_id integer [fk, Tasks.id]
 - name string [required]
 - status string
 - start_date datetime
 - deadline datetime
 - estimate datetime
 - lat decimal
 - lng decimal
 - priority integer(0-3) 

## Notes
 - id integer [pk]
 - author_id integer [fk, Users.id]
 - task_id integer [fk, Tasks.id]
 - created_at timestamp
 - updated_at timestamp
 - body text [required] 

## Contacts {
 - id integer [pk]
 - user_id integer [fk, Users.id]
 - contact_id integer [fk, Users.id]
 - status string
 - first_contact datetime
 - last_contact datetime
 - assigned integer
 - on_time integer
 - late integer
 - dnf integer