Welcome to the Cse327-Project wiki!
                                                           


                                                       Software Requirements Specification
                                                                       For
                                                       Learning Management System(LMS)
                         Prepared by Md Ashraful Alam, Jubayer Ahmed, Md  Ariful Islam,  Shah Munemu Islam                                                    
                                                       North South University
                                                 Computer Science and Engineering Dhaka,
                                                          July 27, 2020








Contents

Revision History                                                                                                 1

1 Introduction                                                                                  2

    1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ..2
    1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2
    1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
    1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
    1.5 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .3

2 Overall Description                                                                                        4

    2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .4
    2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ....4
    2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
    2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ..5
    2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . …5

3 Requirements                                                                                 6
   3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
   3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7






Revision History

Revision	Date	Author(s)	Description
1.0	24.07.20	Ashraful	Chapter 1-Introduction
2.0	25.07.20	Ariful+ Munemu	Chapter 2-Overall Description
3.0	25.07.20	Jubayer	Chapter 3-Requirements
4.0	27.07.20		Finale Version


1. Introduction
Learning Management System manages(LMS), tracks and reports on interaction between the learner and the content and learner and the instructor. Perform registration, track learner progress, record test score, and indicate course completions, and finally allow instructor to assess the performance of the learner.  In recent days online web application has acquired a lot of popularity, this document describes the structural properties and software requirements of the Learning Management System. This web application is very important for our education system.

1.1 Purpose
In an era known as the society of technology and knowledge, where lifelong learning is a way of life, it is important that educational institutions have as a priority the goal of finding effective ways of providing new learning opportunities according to their environment, student characteristics, teacher training, economic crisis and advancing technology in an effort to make learning more efficient, equitable and innovative in higher education. The purpose of this web application is to make the functional and non-functional requirements of the Online Education System easy to comprehend. There admin can assign a teacher for a particular section and students can join a section and do class in different time. Teacher can take exam through online, set the particular time for the exam and also do announcement for students. Students can latest update on the system. It also serves the purpose of making the functionality clear to end users. This project is a contribution from Admin side by which it becomes possible that our learning management system that can help student in a much better way.
 
1.2 Intended Audience
•	Developers
•	Project testers
•	 Users(Students and teachers)

1.3 Intended Use
As in once it is completed, it can be used for online education. It would be really beneficial for large amount of people. It is also intended towards other developers as well as testers to come in and join in to make the system even better. Admin and developers can use the system to and manage the functions.  Students can view profile, join a class and admin do assign a teachers for  the particular section.


Developers: Developers is a sector who can review project’s capabilities and more easily understand where their efforts should be targeted to improve or add more features to it such as design and code the application which sets the guidelines for future development of the system.

Project Testers: Here the project testers can use this document as a base for their testing strategy as some bugs are easier to find using a requirements document. This way testing becomes more methodically organized.

Users: In this functions users of this application who wish to read about what this project can do. Basically here students and teachers are main functions and admin can manage then for different purpose.

1.4 Product Scope
 We are building this system to help students. We will keep some dynamic features that will grab users to use our website & it can be also very helpful. From the user point of view, it has 3 types of user. Admin, teacher and student. They have different type of capabilities. Admin can control all of teachers and student activity, their schedule, allow to add/remove and monitoring. Teachers have also some facilities to monitor student, give announcement, exam schedule, course materials and student can read all of this.

1.5 Risk Definitions
The possible risks that could be considered from this project is if there is some weak connection between the database and the system, it might result in connection loss, leading the system to miss out on details. There will another function that student can only view their own profile but can’t see the others. There is another possible risks that if there are two students in same parents they can’t enroll with same number.

2. Overall Description

2.1 User classes and characteristics
 LMS(Learning Management System) application is online platform for learning and habituate to online all of our education system. This application offers an alternative learning methodology that makes education easy and more comfortable. This is a virtual platform where Teachers and students can be in here together at a time. It has 3 kinds of view. Admin, Teacher and Student view. They have different window and accessing constraint.
	Principle
	Teacher
	Student
Principle is the admin of this site. S/he can control all of class, schedule, teachers and edit, delete or make more that has ruled. 
Teachers have some features to take or give announcement, assignment, exam class materials. They can access more classes if admin permit. A teacher can control and monitor easily by using this application.
Student is the main focus and purpose to build this application. Students can learn easily and comfortably. They can cope up and adjust them with the digital world. It will make them influenced and motivated.

2.2 User Needs

Admin: Admin can accept users requests. S/he can see all the requests from notification bar and their profile. In our learning system admin can add, delete and also edit accessing permission at any time. S/he can search any student and teacher by using their class and name. S/he can schedule class time for both teacher and student.

At first Teachers and Students should sign up. It’s mobile number and password. After getting permission from admin they can see same features. Students window cannot edit or add announcement, assignment, exam scheduling but teacher have those right. 


2.3 Operating Environment


Although learning successfully covered within the system, there is another dimension that needs taken care of, so that a teachers’ job becomes easier to handle. The teacher must keep track of students’ attendance at his courses, keep organized folders with exam papers and grades, make statistics for various reasons, etc. There are several modules in Education Management Tool that help do this job more easily, like a module for managing attendance, with various statistics, one that has  an  overview  of  marks  for  every  student,  and  one  on  the  communication  part,  that  facilitates messaging within the system.

Students will be able to access the materials from anywhere by using their own account to log into the system. The learning materials are grouped by teacher and subjects to be easier to find.

2.4 Constraints

Online education of the developed countries are getting popularity day by day, it is still a dream for the less developed countries because of poor ICT infrastructure and other socioeconomic reasons.

•	Reliability of technology: Until technology becomes more reliable, the democratization of e-learning will be difficult. 
•	Stability of technology: The  rapid  evolution  of  the  technology  is  another  source  of  concern  for  both  e-learning providers and learners.   
•	The interface and its ease of use: Today's  best  technology  is  not  up  to  the  level  of  new  users'  expectations.  If keyboard  literacy  remains  fundamental  criterion  for  accessing  e-learning,  only  a small part of humanity will be able to profit from it.

Although e-learning in  the  universities and educational institutes of the  developed 
countries are getting popularity day by day, it is still a dream for the less developed 
countries because of poor ICT infrastructure and other socioeconomic reasons.
Although e-learning in  the  universities and educational institutes of the  developed 
countries are getting popularity day by day, it is still a dream for the less developed 
countries because of poor ICT infrastructure and other socioeconomic reasons.
Although e-learning in  the  universities and educational institutes of the  developed 
countries are getting popularity day by day, it is still a dream for the less developed 
countries because of poor ICT infrastructure and other socioeconomic reasons.

2.5 Assumptions

‘’Will online learning transform education and the traditional academy?’’ The bottom line is that we need new values to support new learners. In fact, the growing complexity of the modern world cannot be ignored.
•	There are substantial gaps in e-learning research, particularly at the institutional and system-wide level.
•	Both e-learning research and practice face inherent challenges. We need to fully understand the benefits and limitations of implementing e-learning, in relation to costs and learning effectiveness, and the potential impact on access and the ability to improve


**3.1 functional requirements **
# Users: there will be three types of role student, teacher, principal as SuperAdmin.

**Dashboard: **There will be a tab dashboard tab available for SuperAdmin. In that dashboard SuperAdmin will manages teacher student, class Admin and new request for joining. By managing I meant create, edit and delete, assigning teacher and student to class.

# Event Calendar & class routine: there will be event calendar for the entire school. The principal will have the create and edit and delete event access to the event calendar &class routine only. But the entire school will able to view the event calendar and the specific class student will able to view to routine for the class.

**Announcement & Assignment:** Inside a certain class teacher will able create Announcement for the student of that class and also on the Assignment teacher will able to upload a file.

# Class material: Teacher will able to upload lecture video, audio, image, file etc on class lecture section on a regular basis with lecture no. student will have only view access.

# Event calendar: there will be event calendar specific for the class which will have the teacher access for event creating. In this event calendar event will be specified for that class only.

# Exam: teacher will able to create a question as creative, multiple, short and poll question by an exam name as date. When the time comes teacher will be able to start the exam and student will able to give the exam. During starting exam teacher had to set exam end time. And on that time exam will be finished. Exam page will be reloading and student will not have access on exam.

# Exam marks: After the exam finished teacher will be able to view the script for the specific student and give marks. And student will able to see their marks.

# Profile: every user will have their own profile page. Student teacher role student class list will be shown on their also.

**3.2 Non-functional requirements **

In order to assess the performance of a system the following must be clearly specified:
1.The database should be normalization. and the database design shouldn’t be complex.
2. the project frontend should be user friendly and easily customizable.
3. the project reload response time should 0.1 second.








