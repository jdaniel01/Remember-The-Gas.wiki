# Database Schema

## Users
 - id integer [pk]
 - username string [unique, required]
 - email string [unique, required, email]
 - hashed_password string(binary, 8-25) [required]
 - photo text

##Lists
 - id integer [pk]
 - owner_id integer [fk, Users.id]
 - name string [required]
 - color string
 - status string
 - start_date datetime 
 - deadline datetime
 - priority integer (0-3)

## Tasks
 - id integer [pk]
 - list_id integer [fk, Lists.id, required]
 - owner_id integer [fk, Users.id, required]
 - name string [required]
 - status string [required]
 - start_date datetime
 - deadline datetime
 - priority integer (0-3) [required]

## Contacts {
 - id integer [pk]
 - user_id integer [fk, Users.id]
 - contact_id integer [fk, Users.id]
 - status string
 - first_contact datetime
 - last_contact datetime

## Shares {
 - id integer [pk]
 - creator_id integer [pk, fk, Users.id]
 - owner_id integer [pk, fk, Users.id]
 - list_id integer [pk, fk, Lists.id]
 - task_id integer [pk, fk, Tasks.id]

## Comments
 - id integer [pk]
 - author_id integer [fk, Users.id]
 - task_id integer [fk, Tasks.id]
 - list_id integer [fk, Lists.id]
 - created_at timestamp
 - updated_at timestamp
 - body text [required] 
