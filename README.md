# 📝 Django Taskboard (Task Manager App)

A simple and clean Task Management Web App built using **Django + Django REST Framework**.  
This project supports both:

✔ Web UI (HTML Templates)  
✔ REST API (Token Authentication)

Perfect for learning CRUD operations, REST APIs, authentication, and Django class-based views.

---

## 🚀 Features

### ✅ Web Interface (HTML Views)
- List tasks
- Create new tasks
- Edit tasks
- Delete tasks  
- Auto attach task to logged-in user

### 🔥 REST API (DRF)
- Login using Token Authentication  
- List tasks of logged-in user
- Create, update, delete tasks via API  
- Secured API endpoints

### 👤 Authentication
- Django session login for web (api-auth/login/)
- Token authentication for mobile/postman

---

## 📂 Project Structure

taskboard_proj/
│── manage.py
│── db.sqlite3
│── requirements.txt
│
├── taskboard_proj/
│ ├── settings.py
│ ├── urls.py
│
└── tasks/
├── models.py
├── views.py
├── views_api.py
├── serializers.py
├── urls.py
├── urls_api.py
└── templates/
└── tasks/
├── task_list.html
├── task_form.html
├── task_confirm_delete.html



---

## 🛠️ Tech Stack

- **Python 3**
- **Django 5**
- **Django REST Framework**
- **SQLite**
- **Bootstrap (Frontend)**

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the project

git clone https://github.com/your-username/taskboard.git

cd taskboard

### 2️⃣ Create virtual environment


python -m venv venv
venv\Scripts\activate # Windows
source venv/bin/activate # Mac/Linux


### 3️⃣ Install dependencies



pip install -r requirements.txt


### 4️⃣ Make migrations




python manage.py makemigrations
python manage.py migrate





### 5️⃣ Create superuser


python manage.py createsuperuser


python manage.py runserver


http://127.0.0.1:8000/



## 🔑 API Usage

### 1️⃣ Login (token create)



POST /api-token-auth/
Body:
{
"username": "admin",
"password": "admin@123"
}






Response:
{
"token": "your_generated_token"
}





---

## 📌 Task Endpoints

### 📍 List Tasks
**GET**





/api/tasks/



### 📍 Create Task
**POST**



Body:
```json
{
  "title": "New Task",
  "description": "Testing API",
  "completed": false
}





PUT

/api/tasks/<id>/







Delete Task

DELETE

/api/tasks/<id>/




🔐 Add token in header:

Authorization: Token your_token_here


🖼️ Screenshots (Add yours)
Page	Screenshot
## 🖼️ Screenshots

### 🏠 Home Page
![Home](./screenshorts/home.png)

### ➕ Add Task Page
![Add Task](./screenshots/add_task.png)

### ✏️ Edit Task Page
![Edit Task](./screenshots/edit_task.png)






🚧 Known Issues

Token not created without superuser

Template folder structure must match: templates/tasks/

Default redirect after login may cause /accounts/profile/ error


🧱 Next Steps (Future Enhancements)

Add user registration page

Add due date, priority field

Add categories / labels

Add JWT authentication

Add React / Vue frontend

Add dark mode

Deploy on Render / Railway




💡 Author

Your Name
📧 sjad702025@gmail.com

🌐 GitHub: https://github.com/dataCrafter2025





















"# django_todo_app" 
