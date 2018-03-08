**Name:** Saketh Garuda
**Class ID:** 16
**E-mail:** sg7kf@mail.umkc.edu

# Objective:

The main objective for this lab assignment is to know the working of sets, dictionaries and ability to create back end web applications in python. By using the above methods we met the following objectives,

* To find the desired information in the given range using dictionaries 
* Able to update and lookup dictionaries
* Usage of classes and OOPS concepts in python
* Using numpy library to  find the most frequent item in the list

# Features:

The code snippets are executed and debugged for purpose of software environment. The code snippets are written in such way that they won’t affect the performance of the system when they are executed in multiple envirmonents.

# Configuration:

•PyCharm IDE
•Python 3.6.4

# Screenshots:

1. To find the books in the range given by the user

**Output:**

• Books which are in the range are printed accordingly,
 
![](https://github.com/sakiii999/Python-and-Deep-Learning-Lab/blob/master/Python%20Lab%20Assignment%202/Documentation/LA2_1.png)


2. Create a list of contacts and prompt the user for following,
a) Display contact by name
b) Display contact by number
c) Edit contact by name
d) Exit

**Output:**

•  When option ‘a’ is entered the contacts by name are displayed,

![](https://github.com/sakiii999/Python-and-Deep-Learning-Lab/blob/master/Python%20Lab%20Assignment%202/Documentation/LA2_2.1.png)

• When option ‘b’ is entered the contacts by numbers are displayed,

![](https://github.com/sakiii999/Python-and-Deep-Learning-Lab/blob/master/Python%20Lab%20Assignment%202/Documentation/LA2_2.2.png)

• When option ‘c’ is entered the user is prompted for contact name and to enter the new number for desired contact

![](https://github.com/sakiii999/Python-and-Deep-Learning-Lab/blob/master/Python%20Lab%20Assignment%202/Documentation/LA2_2.3.png)

3. Write a python program to create any one of the following management systems. You can also pick one of your own,

a.Library Management System (should have classes for Person, Student, Librarian, Book 
etc.) 
b.Airline Booking Reservation System (classes for Flight,Person,Employee,Passenger etc.) 
c.Hotel Reservation System (classes for Room,Occupants,Employee etc.) 
d.Student Enrollment System (classes for Student,System,Grades etc.) 
e.Expense Tracker System (classes for Expense, Transaction Category etc.) 

**Output:**

•

![](https://github.com/sakiii999/Python-and-Deep-Learning-Lab/blob/master/Python%20Lab%20Assignment%202/Documentation/LA2_3.1.png)

•

![](https://github.com/sakiii999/Python-and-Deep-Learning-Lab/blob/master/Python%20Lab%20Assignment%202/Documentation/LA2_3.2.png)

4. Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list.

**Output:**

•  The most frequent item in the vector list is printed using argmax method.
 
![](https://github.com/sakiii999/Python-and-Deep-Learning-Lab/blob/master/Python%20Lab%20Assignment%202/Documentation/LA2_4.png)

# Code Snippets:

**Code Snippet 1:**

`books={"python":50,"web":30,"c":20,"java":40}
finallist=[]
#The starting and ending numbers for the range are taken from user input
start=int(input("Please enter the start number: "))
end=int(input("Please enter the end number: "))
#To iterate inside the dictionary items
for key,value in books.items():
    #The loop is executed if start and end values are equal or greater than the given value
    if value >= start and value <= end:
        #The result are appended to the final list
        finallist.append(key)
#Converts the list to string for the desired output
str1=','.join(finallist)
print("You can purchase these books ("+str1+")")`

**Code Snippet 2:**

`Contact_list=[{"name":"Saketh","number":"1234","email":"sakethgaruda@gmail.com"},{"name":"Sarat","number":"5678","email":"tracesarat@gmail.com"}]
#While loop is used to prompt the menu options until user exits program
while True:
    print("a) Display contact by name")
    print("b) Display contact by number")
    print("c) Edit contact by name")
    print("d) Exit")

    userinput=str(input("Please enter your choice: "))
    #If user enters option 'a' then the below loop is executed
    if userinput=='a':
        input1=(input("Please enter the name: "))
        #Compares the given user input to the dictionary keys for output
        print(next(item for item in Contact_list if item["name"]==input1))
    elif userinput=='b':
        input2=(input("Please enter the number: "))
        # Compares the given user input to the dictionary keys for output
        print(next(item for item in Contact_list if item["number"]==input2))
    elif userinput=='c':
        input3=input("Please enter the contact name you want to edit: ")
        # Compares the given user input to the dictionary keys for output
        for item in Contact_list:
            if item["name"]==input3:
                # The given dictionary is updated with the user input
                item["number"]=input("Please enter the new contact number: ")
        print(Contact_list)
    elif userinput=='d':
        break





`

**Code Snippet 3:**

`#Class Person is defined as class 1
class Person:
    def __init__(self,name,email):
        self.name = name
        self.email = email
    def display(self):
        print("Name: ", self.name)
        print("Email: ", self.email)
#Class student inherits class person by using OOPS concepts
class Student(Person):
    StudentCount = 0
    def __init__(self,name,email,student_id):
        Person.__init__(self,name,email)
        self.student_id = student_id
        Student.StudentCount +=1
    def displayCount(self):
        print("Total Students:", Student.StudentCount)
    def display(self):
        print("Student Details:")
        Person.display(self)
        print("Student Id: ",self.student_id)
#Class library inherits class person by using OOPS concepts
class Librarian(Person):
    StudentCount = 0
    def __init__(self,name,email,employee_id):
        super().__init__(name,email)
        self.employee_id = employee_id
    def display(self):
        print("Employee Details:")
        Person.display(self)
        print("Employee Id: ",self.employee_id)
#Class book has display function and __init__ has taken arguments
class Book():
    def __init__(self, bname, author, book_id):
        self.book_name = bname
        self.author = author
        self.book_id = book_id
    def display(self):
        print("Book Details")
        print("BookName: ", self.book_name)
        print("Author: ", self.author)
        print("BookID: ", self.book_id)
#Class BookCheckout inherits Student and Books class by using multiple inheritance concept
class BookCheckout(Student,Book):
    def __init__(self, name, email, student_id, bname, author, book_id):
        Student.__init__(self,name,email,student_id)
        Book.__init__(self, bname, author, book_id)
    def display(self):
        print("Book details: ")
        Student.display(self)
        Book.display(self)
samplelist= []
#All details are appended in a single list and called
samplelist.append(Student('Saketh', 'sakethgaruda@gmail.com', 1234))
samplelist.append(Student('Pujita', 'pm47c@mail,umkc.edu', 5678))
samplelist.append(Librarian('Veda', 'bvbhaskar92@gmail.com', 1357))
samplelist.append(Librarian('Sudheesha', 'sudheesha@gmail.com', 9987))
samplelist.append(Book('Environmental Science', 'Pujita Mullapudi', 1937492))
samplelist.append(Book('Brain Eating', 'Veda', 938493))
samplelist.append(BookCheckout('Atlas', 'Aditya', 8328, 'History', 'Sarat', 34422))
for obj, a in enumerate(samplelist):
    a.display()
    print("\n")
    if obj == len(samplelist)-1:
        a.displayCount()`

**Code Snippet 4:**

`import numpy as np
#Creates a list of array wit size 15 and range in between 0 to 20
random = np.random.randint(low=0,high=20,size=15)
print("The random vector is",random)
#Total count of each integer are calculated using bincount method
totalcount = np.bincount(random)
#Most occurences of an integer i.e. highest count is returned using argmax method
print("Most frequent item in the list is",np.argmax(totalcount))`

# Deployment:

The code snippets are written using Python IDE and executed with the help of python 3.6.4 interpreter. Outputs are shown in the Python IDE console.

# Limitations:

The given code snippets doesn’t have any limitations as they have met all rules and conditions.

# References:

* https://docs.scipy.org/doc/numpy/reference/generated/numpy.random.randint.html
* https://stackoverflow.com/questions/26823451/prompt-user-for-positive-number-and-continues-to-prompt-the-user-until-they-ent
* https://stackoverflow.com/questions/743164/emulate-a-do-while-loop-in-python
* https://wiki.python.org/moin/SortingListsOfDictionaries