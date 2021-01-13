# Time Booking App

* Frenk Locmelis
* Marco Dietzig
* Aleksandra Milic

# Intro

Frenk introduced the concept and idea of a time booking app directly in the first meeting of our group. We all agreed that it is going to be a though challenge for all of us. The first idea was too large for a project of this size. Therefore, the requirements had to be defined for firstly simple MVP and we defined the structure of the web application from the scratch

# User Stories

1. As a project manager, I want to have a Webapp so that I can use it on with different devices online (desktop, mobile). 

2. As a project manager, I want to see a consistent visual appearance so that I can navigate easily, and it looks professional. 

3. As a project manager, I want to log-in so that I can authenticate myself. 
  
4. As a project manager, I want to create projects so that I can book the time work on the projects. 

5. As a project manager, I want to be able to change my personal data, password data and login data. 

6. As a project manager, I want to be informed by a 404 Page if a failure occurs. 

7. As a project manager, I want to create an account so that I can get access to the Web app. 
 
8. As a project manager, I want to edit my profile so that my data is stored securely (encrypted) 

9. As a project manager, I want to create a project with correct starting and ending date and time 

10. As a project manager, I want to book spent time on a specific project. 

11. As a project manager, I want to be able to logout by myself. 

12. As a project manager, I want to see all projects I have ever created.  

13. As a project manager, I want to see the effective time spent in an overview (dashboard). 

14. As a superadmin, I want to see all projects of the company so I can evaluate the development of the projects

15. As a superadmin, I don't want that the normal project manager see all projects of the company, but only superadmin, so no political discussions appear

# Architecture

## 3-Tiers
- Client Tier (Browser)
- Server (Paas Heroku)
- Database (Postgres)

## Sensitive data and Security

- Implemented with help of bCryptpasswordEncoder, AuthenticationManagerBuilder
- CSRF implemented

# Frontend

We have chosen the Bootstrap Studio, as recommended, for the design of our app. By choosing the theme that suites our app the best, we made sure that app design is consistent – colors, fonts, size of buttons etc. The bootstrap studio also enables responsive design and viewing the app on various device and screen sizes.

That also improves user experience, since unified design, is more user friendly. We have also payed attention to the pain points in user experience, application is simple and clear. The focus of the app is the Dashboard for overview of booked project and the Project View where a user can choose from available projects and book the timeslot with the calendar and date picker.  

Structure: 

* Login 
* Dashboard 
* Profile 
* Project 
* Modal “Create Project” 
* Modal “Book” 
* Logout 

Most of the final product was implemented with bootstrap studio by Aleksandra. Bootstrap studio offered many design options, but we missed the possibility to be allowed to directly change/ adapt the default code.  

## Challenge

To be able to book a timeslot for a project we tried to implement a date picker with Bootstrap. Unfortunately, we could not succeed. That is why, we had to implement it by coding. Soon, we noted that we need a datetime picker instead of a date picker. It was a big task to find a useful datetime picker online which we could use. Finally, we found a useful picker which we could use and the coded was not locked. The datetime picker, we used, is located online on: Tempus Dominus - Bootstrap 4 (getdatepicker.com). On this basis were able to present a useful option for the create and book buttons on the page Project.


# Backend

* Database layer - Heroku's postgres
* Persistence layer - domains, repositories
* Business logic layer -services
* Web layer - config, apis
* client layer - app.js, html (with script inside), css and other ressources 

# Technologies used overview & reasoning

The backend was written in java since this programming language is the only one we know enough to write understandable & working code. The front-end technology consists of css, html and javascript (in some places jquery), since it is the part of our new learning curve (Internet technologies). 


# List of the discovered bugs (or potential changes for later - due time capacity was not possible to fix)

Link to MS Teams repository: https://teams.microsoft.com/l/file/C5C107A1-1150-4D2F-9F2A-CFD142B75E0F?tenantId=9d1a5fc8-321e-4101-ae63-530730711ac2&fileType=docx&objectUrl=https%3A%2F%2Ffhnw365.sharepoint.com%2Fteams%2FO365_G_IT_2020_Aleksandra_Frenk_Marco%2FFreigegebene%20Dokumente%2FGeneral%2Fdelivery%2FDocumentation%20Notes.docx&baseUrl=https%3A%2F%2Ffhnw365.sharepoint.com%2Fteams%2FO365_G_IT_2020_Aleksandra_Frenk_Marco&serviceName=teams&threadId=19:467fe4e57d764787920141697cbea109@thread.tacv2&groupId=6f56ee6b-3dfd-47b2-9d1f-ff56820c0105

OR

GoogleDrive: https://drive.google.com/file/d/1qM5Gd7lx2nUfrrln7rFY8U6_yt6BLsQi/view?usp=sharing


# Documentation, which is uploaded on moodle:

* https://drive.google.com/drive/folders/1JNuqaMCbvf6LZ2l22nkpkAt6zhVZUTzz?usp=sharing
