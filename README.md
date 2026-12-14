Ex 03 - CRUD Web Application Development Using Django

DATE:15.10.2026

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM

PROGRAM

1. models.py

from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name

2. views.py

from django.shortcuts import render, redirect
from .models import Student

def home(request):
    students = Student.objects.all()
    return render(request, 'index.html', {'students': students})

def add(request):
    if request.method == 'POST':
        name = request.POST['name']
        email = request.POST['email']
        Student.objects.create(name=name, email=email)
    return redirect('/')

def update(request, id):
    student = Student.objects.get(id=id)

    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()
        return redirect('/')

    return render(request, 'index.html', {
        'students': Student.objects.all(),
        'edit': student
    })

def delete(request, id):
    student = Student.objects.get(id=id)
    student.delete()
    return redirect('/')

3. student/urls.py

from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]

4. crudproject/urls.py

from django.urls import path, include

urlpatterns = [
    path('', include('student.urls')),
]

5. settings.py

Add "'student'" inside INSTALLED_APPS.

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'student',
]

6. index.html

<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD Application</title>
</head>
<body>

<h2>Student Management System</h2>

<form method="POST"
action="{% if edit %}{% url 'update' edit.id %}{% else %}{% url 'add' %}{% endif %}">

    {% csrf_token %}

    <input type="text" name="name"
    placeholder="Enter Name"
    value="{{ edit.name|default:'' }}" required>

    <input type="email" name="email"
    placeholder="Enter Email"
    value="{{ edit.email|default:'' }}" required>

    <button type="submit">Save Student</button>

</form>

<h3>Student Records</h3>

<table border="1">

<tr>
    <th>ID</th>
    <th>Name</th>
    <th>Email</th>
    <th>Actions</th>
</tr>

{% for student in students %}

<tr>
    <td>{{ student.id }}</td>
    <td>{{ student.name }}</td>
    <td>{{ student.email }}</td>

    <td>
        <a href="{% url 'update' student.id %}">Edit</a>

        <a href="{% url 'delete' student.id %}">Delete</a>
    </td>
</tr>

{% endfor %}

</table>

</body>
</html>

7. Database Commands

python manage.py makemigrations
python manage.py migrate

8. Run the Application

python manage.py runserver

Open the browser:

http://127.0.0.1:8000/

OUTPUT

<img width="687" height="535" alt="Screenshot 2026-12-14 193022" src="https://github.com/user-attachments/assets/c375e0d6-531c-4879-a880-229a8bd0e859" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

