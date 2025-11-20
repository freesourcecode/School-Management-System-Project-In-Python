# School Management System Project in Python with Source Code

The **School Management System Project in Python is written in the Python programming language**. 

In this article, I will teach you how to create and manage the School Management System using Python.

Additionally, this **School Management System code in Python** features a Graphical User Interface (GUI) that is easy for users to understand and manipulate.

About School Management System Python Project
A School Management System In Python contains the admin side only that can manage the information in registration of the student, fee details, and student details.

This School Management System Using Python also includes the downloadable School Management System Code in Python

## Advantages of School Management System Python Project

In the education field, new technologies have been introduced in the past few years. Even more encouraging is the fact that the technology used in education is changing to meet new needs.

School management systems are making it possible for students to attend classes online and get their notes.

It is because of these things, that the pandemic hasn’t stopped students from going to school. They can talk to their teachers just as easily as they did in their regular classes.

## Why School Management System Is Important?

The School Management System is the software that is developed especially for schools or other educational institutions.

It helps to make most of the school activities automatic and simple to conduct.

It not only helps in tracking and attendance.

But it also helps to reduce the chances of errors or omissions during the analysis of answer sheets. The school system management also manages the school’s interaction with the students and parents.

The School Management System tries to make a healthy working environment for staff as well as for students also.

You can easily interact with the parents of students using online meetings or sending SMS alerts. This helps to make them aware of their child’s performance.

This software helps to reduce the chances of bunks by students. This is because it tracks and immediately informs the activity of students to their parents.

>[!NOTE]
> To start creating a **School Management System**, make sure that you have a PyCharm IDE installed on your computer.

By the way, if you are new to Python programming and don’t know what Python IDE to use, I have here a list of the **[Best Python IDE for Windows, Linux, and Mac OS](https://itsourcecode.com/blogs/best-python-ide-for-windows-2021/)** that will suit you.

I also have here How to Download and Install the Latest Version of Python on Windows.


## How to create a School Management System Project in Python?

1. **Create a project name**.

First step open Pycharm IDE and click “file.” After that create a project name and then click the “create” button.

<img width="779" height="459" alt="image" src="https://github.com/user-attachments/assets/8cb7c8de-ee97-4eea-afd4-9c0d00529563" />

2. **Create a python file name**.

“Right-click” your project name folder and choose new and then click “python file“.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/68635dc3-d5fd-4abf-99de-2c3ab487fc05" />

3. **Name your python file**.

Name your python file and click “enter” to start creating a School Management System Project In Python.

4. **Now you can start coding**.

You are free to copy the given code below and paste it into your Python file.

## Main Module

This is the main module of this project.

```
from tkinter import *
from tkinter import ttk
import sqlite3
import tkinter.messagebox
from  datetime import date
from tkinter import filedialog
import shutil
import os
from tkinter import Text,Tk
#import TkTreectrl as treect

today=date.today()
print ('software is runing......')
firstw=Tk()
firstw.title("IT SOURCECODE")
firstw.geometry("1600x1000+0+0")
label=Label(text="SIMPLE SCHOOL MANAGEMENT SYSTEM IN PYTHON",font=("times new roman",35),bg="black",fg="white")
label.pack(side=TOP ,fill=X)
user1=Label(text="USERNAME",font=("arial",23))
user1.place(x=610,y=120)
user=Entry(width=17,bd=5,font=("arial",20))
user.place(x=570,y=200)
label.pack(side=TOP ,fill=X)
user2=Label(text="PASSWORD",font=("arial",23))
user2.place(x=610,y=280)
user3=Entry(width=17,show="*",bd=5,font=("arial",20))
user3.place(x=570,y=360)

def second():
    global secondw
    secondw=Tk()
    secondw.title("IT SOURCECODE")
    secondw.geometry("1600x1000+0+0")
    def distroy4():
        secondw.destroy()
        root()
    def student():
        student1=Tk()
        student1.title("STUDENT DETAILS")
    def studentid():
        rot = Tk()
        rot.title("IT SOURCECODE")
        rot.geometry("1600x1000+0+0")
        mainlabel = Label(rot, text="STUDENT DETAILS", font=("times new roman", 35), bg="black",fg="white")
        mainlabel.pack(side=TOP, fill=X)
        chat1 = ttk.Treeview(rot,height=20, columns=('name','sur','fee'), selectmode="extended")
        chat1.heading('#0', text='ID', anchor=CENTER)
        chat1.heading('#1', text=' NAME', anchor=W)
        chat1.heading('#2', text='FEE', anchor=W)
        chat1.heading('#3', text="LAST NAME", anchor=W)
        chat1.column('#1', stretch=YES, minwidth=50, width=100)
        chat1.column('#3', stretch=YES, minwidth=50, width=100)
        chat1.column('#2', stretch=YES, minwidth=50, width=100)
        chat1.column('#0', stretch=YES, minwidth=50, width=70)
        chat1.place(x=470, y=130)
        ttk.Style().configure("Treeview", background="black", foreground="coral1")
        ttk.Style().configure("Treeview.Heading", background="blue", foreground="palevioletRed1")
        rot.configure(background='white')

        vsb=ttk.Scrollbar(rot, orient="vertical",command=chat1.yview)
        vsb.place(x=827,y=150,height=400+20)
        chat1.configure(yscrollcommand=vsb.set)

        conn = sqlite3.connect("details.db")
        with conn:
            cur = conn.cursor()
            cur.execute('SELECT id ,name, fee ,  sur FROM kistar ')
            for row1 in cur.fetchall():
                chat1.insert('', 0, text=row1[0], values=(row1[1] ,row1[2],row1[3]))


    def viewenquiry2():
        rt = Tk()
        rt.title("IT SOURCECODE")
        rt.geometry("1600x1000+0+0")
        mainlabel =Label(rt, text="VISITOR", font=("times new roman", 35), bg="black",fg="white")
        mainlabel.pack(side=TOP, fill=X)
        chat1 = ttk.Treeview(rt,height=20 , columns=('EMAIL', 'ENQUIRY', 'DATE'), selectmode="extended")
        chat1.heading('#0', text='NAME', anchor=CENTER)
        chat1.heading('#1', text='EMAIL', anchor=CENTER)
        chat1.heading('#2', text='ENQUIRY', anchor=CENTER)
        chat1.heading('#3', text="DATE", anchor=CENTER)
        chat1.column('#1', stretch=YES, minwidth=50, width=100)
        chat1.column('#3', stretch=YES, minwidth=50, width=100)
        chat1.column('#2', stretch=YES, minwidth=50, width=300)
        chat1.column('#0', stretch=YES, minwidth=50, width=70)
        vsb = ttk.Scrollbar(rt, orient="vertical", command=chat1.yview)
        vsb.place(x=955, y=170, height=400 + 20)
        chat1.configure(yscrollcommand=vsb.set)
        chat1.place(x=400, y=170)
        ttk.Style().configure("Treeview", background="#383838", foreground="coral1")
        ttk.Style().configure("Treeview.heading", background="blue", foreground="palevioletRed1")
        rt.configure(background="white")
        conn = sqlite3.connect("details.db")
        with conn:
            cur = conn.cursor()
            cur.execute('SELECT * FROM golu')
            for row in cur.fetchall():
                chat1.insert('', 0, text=row[0], values=(row[1], row[2], row[3]))

    def distroy5():
        secondw.destroy()
        window()
    mainlabel= Label(secondw,text="SIMPLE SCHOOL MANAGEMENT SYSTEM IN PYTHON", font=("times new roman", 35), bg="black",fg="white")
    mainlabel.pack(side=TOP, fill=X)
    button = Button(secondw,width=15, font=("arial", 20), text="REGISTRATION", bg="black",fg="white", command=distroy4)
    button.place(x=10, y=480)
    enquiry = Button(secondw, width=15, font=("arial", 20), text="FEE DETAILS", bg="black",fg="white",command=distroy5)
    enquiry.place(x=280, y=480)
    fee_details = Button(secondw, width=15, font=("arial", 20), text="ENQUIRY", bg="black",fg="white",command=enquiry1)
    fee_details.place(x=560, y=480)
    viewenquiry= Button(secondw, width=15, font=("arial", 20), text="VIEW ENQUIRY", bg="black",fg="white",command=viewenquiry2)
    viewenquiry.place(x=840, y=480)
    viewenquiry1 = Button(secondw, width=15, font=("arial", 20), text="STUDENT DETAILS", bg="black",fg="white",command=studentid)
    viewenquiry1.place(x=1100, y=480)


	
	


def distroy():
    firstw.destroy()
def login():
    if user.get()=="1" and user3.get()=="1":
        second()
        distroy()

    else:
        t = tkinter.messagebox.showinfo("INVALID USERNAME OR PASSWORD ", "YOU HAVE ENTERED INVALID USERNAME OR PASSWORD  ")
        user.delete(0,END)
        user3.delete(0,END)








def root():
    root=Tk()
    root.geometry("1600x1000+0+0")
    root.title("IT SOURCECODE")
    global entry1
    global entry2
    global entry3
    global entry4
    global entry5
    global box
    global name
    global radio1
    global radio2
    name = StringVar()
    global sur
    sur = StringVar()
    global gander
    gander = IntVar()
    global var1
    var1 = IntVar()
    global var2
    var2 = IntVar()
    global branch
    branch = StringVar()
    global rollno
    rollno = StringVar()
    global email
    email = StringVar()
    global course
    course = StringVar()
    global python
    python = IntVar()
    global java
    java = IntVar()
    global c
    c = IntVar()
    global d
    d = IntVar()
    global calculate
    calculate = StringVar()
    id = IntVar()
    search = IntVar()

    NAME = name.get()
    SUR = sur.get()
    EMAIL = email.get()
    BRANCH = branch.get()
    GANDER = gander.get()
    PYTHON = python.get()
    JAVA = java.get()
    C = c.get()
    D = d.get()
    CALCULATE = calculate.get()
    calculation2 = 2000
    label=Label(root,text="REGISTRATION FORM", font=("arial",25), bg="black",fg="white")
    label.pack(side=TOP, fill=X)

    label1 =Label(root,text="NAME:", font=("arial",17))
    label1.place(x=300, y=150)

    label2=Label(root,text="SURNAME:", font=("arial",17))
    label2.place(x=300, y=210)

    label3=Label(root,text="EMAIL:", font=("arial",17))
    label3.place(x=300, y=270)

    label3=Label(root,text="GENDER:", font=("arial",17))
    label3.place(x=300, y=330)

    label4=Label(root,text="COURSE:", font=("arial",17))
    label4.place(x=300, y=390)

    label4=Label(root,text="BRANCH", font=("arial",17))
    label4.place(x=300, y=450)

    label4=Label(root,text="TOTAL FEE", font=("arial",17))
    label4.place(x=300, y=520)

#==============================entryfield========================================


    entry5=Entry( root, textvar=calculate,state="readonly",width=20,font=("arial",15,"bold") ,bd=5)
    entry5.place(x=500, y=515)

    entry1=Entry(root,bd=5, width=20,textvar=name ,font=("arial",15))
    entry1.place(x=500,y=150)

    #entry22=Entry(main,bd=5, width=20,textvar=sam ,font=("arial",15))
	#entry22.place(x=500,y=150)

    entry2=Entry(root,bd=5, width=20, textvar=sur ,font=("arial",15))
    entry2.place(x=500,y=210)

    entry3=Entry(root,bd=5, width=20,textvar=email ,font=("arial",15))
    entry3.place(x=500,y=270)

    entry4=Entry(root,bd=5, text="enter roll no.",width=20,textvar=search ,font=("arial",15))
    entry4.place(x=800,y=150)
    search.set("")

   # entry4=Entry(root,bd=5, text="enter roll no.",width=20,textvar=search ,font=("arial",15))
   # entry4.place(x=800,y=150)

#================================radio buttton=======================================

    radio1=Radiobutton(root,text="MALE", variable=gander, value=1 ,font=("arial",13))
    radio1.place(x=515, y=340)

    radio2=Radiobutton(root,text="FEMALE", variable=gander, padx=20, value=0 ,font=("arial",13))
    radio2.place(x=590, y=340)
    gander.set(3)

#================================droplist======================================

    box=ttk.Combobox(root,textvariable=branch,state="readonly", font=("arial",12,"bold"),width=22)
    box['values']=['SELECT','COMPUTER SCIENCE','MACHENICAL','CIVIL','IT']
    box.current(0)
    box.place(x=503,y=395)

#===============================checkbutton====================================

    checkbutton1=Checkbutton(root,text="JAVA",variable=java)
    checkbutton1.place(x=502,y=455 )

    checkbutton1=Checkbutton(root,text="C",variable=c)
    checkbutton1.place(x=555,y=455 )

    checkbutton1=Checkbutton(root,text="C++",variable=d)
    checkbutton1.place(x=600,y=455 ,)
	 
	 
    checkbutton1=Checkbutton(root,text="PYTHON",variable=python)
    checkbutton1.place(x=650,y=455)
    python.set(0)
    java.set(0)
    c.set(0)
    d.set(0)
    def dis():
        root.destroy()
        second()

        #root.filename=filedialog.askopenfile(initialdir="/",title="select file",filetypes=(("jpeg files","*.jpg"),("all files","*.*")))
        #print(root.filename)
        #os.chdir('c:\\')
        #shutil.move((root.filename),("C:\\Users\\HP\Desktop\\projectgui\\image"))

```

### Output:

* **Login Page**

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/02c88243-d10b-4089-8172-7ae0e692d903" />

* **Dashboard**

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/8a53066b-b1c6-4293-881d-4d7e483e49b5" />

### 📌 Here's the full documentation for the [School Management System Project in Python](https://itsourcecode.com/free-projects/python-projects/school-management-system-project-in-python-with-source-code/)

### Related Articles
* **[School Management System Django](https://itsourcecode.com/free-projects/python-projects/school-management-system-django-with-source-code/)**
* **[School Management System in PHP](https://itsourcecode.com/free-projects/php-project/school-management-system-in-php-open-source/)**
* **[School Management System Project in Java](https://itsourcecode.com/free-projects/java-projects/school-management-system-java-project-with-source-code/)**
* **[School Management System Project in C++](https://itsourcecode.com/free-projects/cplusplus-projects/school-management-system-in-c-with-source-code/)**
* **[School Management System in C#](https://itsourcecode.com/free-projects/csharp/school-management-system-in-c/)**
* **[School Management System in Laravel](https://itsourcecode.com/free-projects/php-project/school-management-system-project-in-laravel-with-source-code/)**
