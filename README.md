# django-full-project0001
from django.db import models 
class Student(models.Model):  
name = models.CharField(max_length=100)  
email = models.EmailField()    
age = models.IntegerField()   
department = models.CharField(max_length=100)  
def __str__(self):       
return self.name 
from django import forms
from .models import Student
class StudentForm(forms.ModelForm):  
class Meta:      
model = Student     
fields = ['name', 'email', 'age', 'department'] 
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student from .forms import StudentForm
# View all students 
def student_list(request):   
students = Student.objects.all() 
return render(request, 'students/student_list.html',   
{'students': students}) 
# Create a new student 
def student_create(request):  
if request.method == 'POST':    
form = StudentForm(request.POST)     
if form.is_valid():        
form.save()        
return redirect('student_list')  
else:       
form = StudentForm()   
return render(request,'students/student_form.html',    
{'form': form, 'title': 'Add Student'})
# Update student information
def student_update(request, id):   
student = get_object_or_404(Student, id=id)    
if request.method == 'POST':      
form = StudentForm(request.POST, instance=student)    
if form.is_valid():       
form.save()       
return redirect('student_list')   
else:      
form = StudentForm(instance=student)   
return render(request, 'students/student_form.html',        
{'form': form, 'title': 'Update Student'}) 
# Delete a student
def student_delete(request, id):  
student = get_object_or_404(Student, id=id)    
if request.method == 'POST':     
student.delete()    
return redirect('student_list')   
return render(request, 'students/student_confirm_delete.html',             
{'student': student}) 
from django.urls import path
from . import views 
urlpatterns = [   
path('', views.student_list, name='student_list'),  
path('add/', views.student_create, name='student_create'),   
path('edit/<int:id>/', views.student_update, name='student_update'),   
path('delete/<int:id>/', views.student_delete, name='student_delete'),
]
from django.contrib import admin 
from django.urls import path, include 

urlpatterns = [ 
path('admin/', admin.site.urls),    
path('', include('students.urls')),
]
#html

<!DOCTYPE html> 
<html> 
  <head>   
    <title>Student Management System</title>    
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css"       
      rel="stylesheet">
  </head> 
  <body class="container mt-5"> 
    <h2 class="text-center mb-4">Student Management System</h2> 
    
    {% block content %}
    {% endblock %}
    </body>
    </html> 
    
    {% extends 'students/base.html' %} 
    {% block content %} 
    <a href="{% url 'student_create' %}"  
    class="btn btn-primary mb-3">Add Student</a> 
    <table class="table table-bordered">    
    <thead>       
    <tr>        
    <th>Name</th>        
    <th>Email</th>          
    <th>Age</th>          
    <th>Department</th>       
    <th>Actions</th>   
    </tr>   
    </thead> 
    
    <tbody>     
    {% for student in students %}    
    <tr>         
    <td>{{ student.name }}</td>   
    <td>{{ student.email }}</td>          
    <td>{{ student.age }}</td>      
    <td>{{ student.department }}
    </td>       
    
    <td>              
    <a href="{% url 'student_update' student.id %}"            
    class="btn btn-warning btn-sm">Edit</a>     
    <a href="{% url 'student_delete' student.id %}"                
    class="btn btn-danger btn-sm">Delete</a>      
    </td>       
    </tr>      
    {% empty %}       
    <tr>           
    <td colspan="5" class="text-center">        
    No students found.     
    </td>    
    </tr>     
    {% endfor %}    
    </tbody>
    </table> 
    
    {% endblock %} 
    
    {% extends 'students/base.html' %}
    {% block content %}  
    <h3>{{ title }}</h3> 
    <form method="POST">  
    {% csrf_token %}  
    {{ form.as_p }}  
    <button type="submit" class="btn btn-success">    
    Save   
    </button>   
    <a href="{% url 'student_list' %}"  
    class="btn btn-secondary">Back</a>
    </form>
    {% endblock %} 
    {% extends 'students/base.html' %} 
    {% block content %} 
    <h3>Delete Student</h3> 
    <p>Are you sure you want to delete   
    <strong>{{ student.name }}</strong>?
    </p>
    <form method="POST"> 
    {% csrf_token %}  
    <button type="submit" class="btn btn-danger">  
    Yes, Delete   
    </button>   
    
    <a href="{% url 'student_list' %}"    
    class="btn btn-secondary">Cancel</a> 
    
    </form> 
    
    {% endblock %} 
    
    #html 
    
    from django.contrib import admin
    from .models import Student
    admin.site.register(Student)     
