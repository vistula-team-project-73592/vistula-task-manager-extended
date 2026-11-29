# Advanced Task Manager (`vistula-task-manager-extended`)

**Student ID:** 73592 
**Live Application:** https://github.com/vistula-team-project-73592/vistula-task-manager-extended

## Database Structure
The application uses a PostgreSQL database hosted on Supabase with two tables:

* **`categories`**: Stores task categories (`id` BIGINT primary key, `name` TEXT required).
* **`tasks`**: Stores tasks (`id` BIGINT primary key, `title` TEXT required, `description` TEXT optional, `completed` BOOLEAN default `false`, `category_id` BIGINT foreign key).

## Relationship Between Tasks and Categories
There is a **one-to-many** relationship between `categories` and `tasks`. Each task belongs to one category via the `category_id` foreign key referencing `categories(id)`, while a single category can contain multiple tasks.

## Example REST API Requests
* **Get all categories:** `GET /rest/v1/categories?select=*`
* **Create a category:** `POST /rest/v1/categories` with JSON body `{"name": "Study"}`
* **Get tasks with category names:** `GET /rest/v1/tasks?select=*,categories(name)`
* **Filter tasks by category:** `GET /rest/v1/tasks?category_id=eq.1`
* **Filter incomplete tasks:** `GET /rest/v1/tasks?completed=eq.false`
* **Update a task and its category:** `PATCH /rest/v1/tasks?id=eq.1` with JSON body `{"title": "Updated", "category_id": 2}`

## Merged Pull Requests
* **Partner's Pull Request in this repository:** https://github.com/vistula-team-project-73592/vistula-task-manager-extended/pull/1
* **My Pull Request in partner's repository:** https://github.com/vistula-team-project-73592/vistula-task-manager-extended/pull/1
