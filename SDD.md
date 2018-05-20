# Mega Reji: A gamified mobile application framework for stage management system
# Software Design Document

* Arzu KAYA 201541411
* İsmail Berkcan GÜLTEN 201311022

# 1.	INTRODUCTION
## 1.1	Purpose

The purpose of this Software Design Document is providing the details of project titled as “Mega Reji: A Gamified Mobile Application Framework for Film Production System”.

The target audience is members of film production team. Mega Reji application provides a coordinated work environment for film production team members with a gamified system. 
The purpose of Mega Reji project is creating an environment in order to make easier synchronization and communication between film production team members. In film prduction process, sometimes conflict can occur in team members in terms of decision making phase. Therefore, Mega Reji assures that all members from each department of film production company will get rid of possible problems while pre- production, production and post production phases. Mega Reji has three main modes: Pre-Production, Production and Post Production. Participants login to the system according to their roles in film production team, and then use the system according to constraints which are determined by admin. Pre-Production mode consists of Producer Group, Director Group and Scenarist Group. In this mode, Scenarist Group writes the script by using Mega Reji application, offers actor for appropriate role, and offer a place to shouting. Producer Group approves the information which comes from Scenarist Group and then Director Group makes a plan according to information which is approved by Producer Group and send notification to all team members about plan. Production mode consists of Stage Group, Producer Group, Director Group, Production Group and Art, Display, Sound, and Light Groups. In Production Mode, Art, Light, Display and Sound Groups create request reports according to their needs, Producer and Production Groups view reports relevant to location and requests, and then Stage Group sends notification about schedule to film production team members according to created plan by Director Group. Lastly, Post Production mode consists of only Post Production Group. In this mode, Post Production Group creates report about how is going on post production phase.

Mega Reji project is designed as an application which is compatible with web, mobile phones and tablets. By this way, all members in film production company can access the application whenever they need.

In order to provide more detailed information about flow of Mega Reji Project, this SDD includes several diagrams such as UML diagram and Activity diagram and explanation about sequences.   

## 1.2	Scope
This document contains a complete description of the design of Mega Reji for Film production system.

The JSP extension is Java Server Pages. JSP technology allows you to easily create web content, both static and dynamic pieces. It allows HTML and server-based Java programs to work together.
Android is an operating system developed by Google and used by millions of people. Android operating systems are available on mobile phones and tablets. Linux operating system kernel is used. It builds the Android base structure. Apk supports the extension. Android-based phones are useful devices in many ways. Especially being a Java supporter is becoming one of the most noticeable features of phone and tablet users. Every Android-based phone and tablet allows many applications to run and use very easily.

The Android operating system consists of five parts.
•	The kernel: The kernel is the Linux kernel. It includes security, memory management, process management, network stacks, and driver models.
•	Android Runtime: Virtual machine.
•	Libraries: Includes database libraries, web browser libraries, graphics and interface libraries.
•	Application Framework: It is the part that provides a broad platform for application developers.
•	Applications: Includes applications developed directly in the Java programming language.
 
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/android.png)

Figure 1: Android architecture
Scripting part of the project is occurred using java in mobile application which is developed for Android and web application. Java is open source code, object oriented,platform-independent, high- performance, multi-functional, high-level, an interpreted language.  We chose the Java programming language because of rich resources and libraries.

	
## 1.3	Glossary
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/glossary.png)

## 1.4	Overview of Document
The remaining part of this document consist of three parts. Section 2 is Architectural Design which describes the project development phases and class diagram of the system and architecture design of Mega Reji application which describes actors, exceptions, basic sequences, priorities, pre-conditions and post conditions. In addition to project development phases and class diagram in section 2, there is an activity diagram. Section 3 is Use Case Realization which includes block diagram of the system. This block diagram is designed according to use cases in SRS document. Section 4 is related to user interface design. In this section we have shown some sample screenshots from Mega Reji application. 

## 1.5	Motivation

We are a group of senior students in computer engineering department who are interested in gamification and mobile platform. As a group, we have taken the course of java programming for a better understanding object oriented programming. We aimed to combine the fields of education, web programming, mobile programming and gamification in this project. When we are researching about gamification, we find out this technology is so popular but nobody knows it is a gamification.it affect on secretly people’s behaviour. Our aim is combining gamification element with web and mobile platform.
# 2.	ARCHITECTURE DESIGN

## 2.1	Architecture Design Approach
In software engineering, during a project is developing, division of labor and working iteratively is crucial in terms of interfere the problems instantly. Because of this, we have planned to use Scrum in our project. In scrum, project proceeds incrementally and iteratively. The projects divided into small sections that is called sprints by Scrum method. Team members make short daily meetings in order to discuss the general situation and new requirements. There are several advantages of Scrum, for instance, developers can adapt easily to changes in requirements. Other advantage of Scrum is convenience for fast improvement. Sprints provide coding, testing and correcting the errors, and taking feedback from the customer and response his/her requests instantly, due to the fact that working with small chunks prevents disruption.

In Gantt chart shown in Figure 2, represents working phases and durations of our senior project. By using Gannt chart we divided our tasks into small pieces and we visualize flow of our project.  

 
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ganttchartweek.png)
Figure 2: Gantt Chart

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ganttChart.png)
Figure 3: Our planned Gannt Chart


## 2.2.	Class Diagram
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/UML%20(3).png)

Figure 4: Class Diagram of Mega Reji Project

Figure 4, shows that information about connection between the systems within Mega Reji. There are three main systems which consist of Pre-Production, Production and Post Production. Pre-Production system includes EnterActor, WriteScenario, MakePlan, OfferActor, Approve, OfferPlace functions. Production System includes MakeAPlan, SendNotification, ViewAllRequestReport, ViewLocationReport and CreateRequestReport functions. MakeAPlan and SendNotification functions are used by both Pre-Production and Production Classes. In PostProduction class there is an function which is callled CreatePostProductionReport. 

## 2.3	Architecture Design of Software
### 2.3.1	Profile Management System

Summary: This system used by participant and admin. Members of film production company, register the system with their name, role, user name and password. Then, login to system with their user name and password. Each type of the participants has different control page because of the contraints.  

Actor: Film production company member, admin

Precondition: User must run the program.

Basic Sequence:
1.	User shall register if he/she doesn’t have an account.
2.	User shall login to the system by entering his/her username and password.
3.	User can update his/her personal information by selecting update button
4.	 from user menu.
5.	Admin can delete a user account by selecting delete button from admin menu.
6.	Admin can approve a user account which is registered recently by selecting approve from admin menu..
7.	User can exit from the system by selecting exit button.

Post Conditions: None

Priority: Low

### 2.3.2	Pre-Production Mode

Summary: In this mode, members of each groups can make changes in the direction of contraints and obligations. 

Actor: Producer Group, Scenarist Group, Director Group

Precondition: Participants shall login to the system and Director and Producer Group shall choose Pre-Production Mode.

Basic Sequence:
1.	Scenarist group can write script.
2.	Producer and Director Groups shall enter actor/actress information.
3.	Producer and Director Groups shall approve place.
4.	Producer and Director Groups shall approve actor/actress.
5.	Director Group shall make a plan for actor/actress, Sound Group, Light Group, Display Group, Art Group, Production Group and Stage Group.
6.	Director Group shall send notification about plan to each members of company.

Post Conditions: Production

Priority: Medium

### 2.3.3	Production Mode
Summary: In this mode, members can create request reports, view some part of reports, make a plan or send notidicaiton according to their obligations in Mega Reji application.

Actor: Sound, Light, Art and Display Groups, Production Group, Producer Group, Director Group and Stage Group

Precondition: Participants shall login to the system and Director and Production Groups shall choose Production Mode.

Basic Sequence:
1.	Sound, Light, Art and Display Groups can create a request report.
2.	Production and Producer Group can view location reports.
3.	Producer Group can view all request reports.
4.	Director Group can make a plan.
5.	Director and Stage Group can send notification about remaining time to other members of film production company.

Exception: Database connection can be failed.

Post Conditions: Post Production

Priority: High

### 2.3.4	Post Production Mode
Summary: In this mode group members creates report abour post production.

Actor: Post Production Group

Precondition: Participants shall login to the system.

Basic Sequence:		
1.	Post Production Group members can create report about post production in order to inform other members.

Exception: Database connection can be failed.	

Post Conditions: None

Priority: High

## 2.4 Activity Diagram

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/activity%20.png)

Figure 5: Activity Diagram of Mega Reji Project

Figure 5 shows the interaction between the system and users. Members of film production company shall login to system. If the user is a member of Producer or Direction Group, they shall choose Pre-Production or Production mode. If the user is not a member of Producer or Direction Group, they do not have to choose a mode, then they work on their own pages.

# 3.	USE CASE REALIZATIONS

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/useCaseRealization.png)

Figure 6: Project Components of Mega Reji Project

## 3.1 Brief Description of Bock Diagram
In Figure 6, components of the Mega Reji Project are shown. There are two main components of the project, and Graphical User Interface part has two sub systems in terms of Mobile Application and Website. The other main component Database Design has three sub systems.

### 3.1.1 GUI
GUI design is responsible for interaction between producer group, director group, scenarist group, sound group, sight group, display group, art group,production group, stage group and post-production group. There are three sub-system in this design which are Mobile Application GUI and Website GUI. These two sub-system are divided into other sub-system. These sub-system consist of Login, Pre-Production Mode, Production Mode and Post-Production Mode. GUI design includes ease of use and simplicity. Also it contains gamification features.

### 3.1.2 Database Design
Database design is responsible for managing data which read and write from the system. There are three type of Database in the system which are Entitites, Relations and Tables. These are about design features. In database, communication information of all members of film production company, physical features and communitcaiton information of actors/actress’, place information, time information will be kept.

# 4. GRAPHICAL INTERFACE DESIGN
## 4.1 Profile Management System
In Profile Management System, user enter the system, and login into system with his/her user name and password, if the user has not an account he/she shall create an account. In order to direct the user to register page, there is a register button in main page. After direction of register page, user shall enter his/her name, surname, email address, user name and password. 

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/login.png)  ![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/register.png)

Figure 7-8: Login and Register Pages

## 4.2. Producer and Director Pages
In this mode user is directed to his/her own page according to his/her role in the film production system. There is an exception for Direction and Producer Groups as it shown in Figure 8 and 9 which needs to choose a mode after the login phase.

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/director.png) ![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/producer.png)        
 
Figure 8-10: Director and Producer Page

## 4.3 Pre- Production Mode
In this mode Direction, Scenarist and Producer Groups are directed thier own pages.

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/pre_scenarist.png)
 
Figure 11: Pre-Production Mode for Scenarist Group

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/pre_producer.png)
 
Figure 12: Pre-Production Mode for Producer Group
 
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/pre_director.png)

Figure 13: Pre-Production Mode for Director Group

## 4.3 Production Mode 
In this mode Production Group, Stage Group, Producer Group, Director Group, Art, Design, Light and Display Groups take part. Production Group page has a button for view location report, Producer Group page has view location report and view all request reports buttons(Figure 14 and 15), Director Group page has a button for making a plan and sending notification, Art,Display,Light and Sound Groups page has a button for creating a request report (Figure 16 and 17). Stage Group page has send notification button (Figure 17).
  
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/prod_production.png) ![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/prod_producer.png)

Figure 14 and 15: Production Mode for Production and Producer Groups

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/prod_director.png) ![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/prod_all.png)
  
Figure 16 and 17: Production Mode for Director and Art,Display,Light and Sound Groups

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/prod_stage.png)
 
Figure 18: Production Mode for Stage Group

## 4.4. Post Production Mode
In this mode is able to access by only Post Production Group members. There is a button for creating a post production report in order to inform other members of film production company.

![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/postProd.png)
 
Figure 19: Post Production Mode for Post Production Group







