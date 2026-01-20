# ToDo_List

ToDo_List is a web-based task management application that allows users to organize and keep track of their tasks efficiently.

## Features

   - User Authentication:
    Users can log in if they already have an account. New users can register by clicking on the Register button, which redirects to a registration page where they can create a username and password.

- Task Overview:
    After logging in, users can view a list of their tasks, including the task name and details.

- Add New Tasks:
    Users can add new tasks by clicking the + symbol, which redirects to a form where they can enter the task name, description, and mark it as completed if applicable.

- Delete Tasks:
    Each task has a delete (×) button. Clicking it takes the user to a confirmation page asking if they are sure about deleting the task, with the option to either go back or confirm deletion.

- Search Tasks:
    Users can search for specific tasks by name to quickly find what they need.

## Technology Stack

 - Backend: Django (Python)

 - Frontend: HTML, CSS

 - Database: SQLite3

##  Installation (Run locally)

1. Clone the repository:

```bash
git clone https://github.com/USERNAME/REPO.git
cd REPO 
```

2. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate -> to activate the virtual environment
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Start the server:
```bash
python manage.py runserver
```

Open the browser at: http://127.0.0.1:8000/

## Screenshots
1. Login 

![Login page](Screenshots/Login.png)

2. Register

![Register page](Screenshots/Register.png)

3. Task List

![Tasks list page](Screenshots/TasksList.png)

4. Create Task

![Create task page](Screenshots/CreateTask.png)

5. Edit Task
![Edite task page](Screenshots/EditTask.png)

6. Delete task

![Delete task page](Screenshots/DeleteTask.png)

7. Search task

![Search task ](Screenshots/SearchTask.png)

8. Complete task

![Complete task ](Screenshots/CompleteTask.png)


## What I learned

- Django project structure

- Django templates and static files

- Authentication system

- Git and GitHub workflow

- Creating and managing a virtual environment

- Integrating a database into a Django application
