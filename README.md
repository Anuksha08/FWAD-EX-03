Ex 03 - CRUD Web Application Development Using Django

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
math.html
```
<html>
    <head>
        <title>Calculator</title>
    </head>
    <body>
        <h1 align="center">Churn Rate Calculator</h1>
        <h2 align="center">shamini (26016698)</h2>
        <form method="POST">
            {%csrf_token%}
            <label>Initial Customer:</label>
            <input type="text" value="{{ic}}" name="Initial_Cust"><br><br>
            <label>Present Customer:</label>
            <input type="text" value="{{pc}}" name="Present_Cust"><br><br>
            <input type="submit" value="Calculate"><br><br>
            <label>Churn Rate:</label>
            <input type="text" value="{{churn}}"><br><br>
        </form>
    </body>
</html>
```
views.py 
```
from django.shortcuts import render
def churn_rate(request):
    ic= float(request.POST.get('Initial_Cust', '0'))
    pc=float(request.POST.get('Present_Cust', '0'))
    churn = ic/pc if request.method=='POST' else 0
    print("Initial Customer =",ic)
    print("Present Customer =",pc)
    print("Churn Rate =",churn)
    return render(request, 'shanu/math.html',{'ic': ic, 'pc': pc, 'churn': churn})
```
urls.py
```
from django.contrib import admin
from django.urls import path
from shanu import views

urlpatterns = [path('', views.churn_rate, name='churn_rate'),]
```


OUTPUT
<img width="1920" height="1080" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/45e28d63-8138-46c7-9e07-7ba63df2b4ed" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

