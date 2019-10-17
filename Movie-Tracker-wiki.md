**Cinema´s Movie Tracker**

Article will make an overview how to use cinema´s movie tracker www.kinos.ee, how it will help movie fan to have a quickest way to search desirable movie over the nearby cinemas, without need to open all the cinema websites separately. Article is meant for webpage end-users to understand how it works in user perspective and for cinemas to understand how the algorithm works and how it's possible to integrate it to standalone cinema webpage.

**Context**
Cinema tracker in non-profit and created as a hobby. According to this there is no further obligations and reliabilities which apply to creator. Usage of this website www.kinos.ee is entirely on the user's own risk and responsibility.
Site will help user to navigate among Estonian Cinemas movie schedules. There are 7 cinema brands connected to the site (Apollo Cinemas, Forum Cinemas, Kosmos, Coca-Cola Plaza, Artis, Sõprus, Cinamon). All together there are 18 cinemas connected in 6 main cities in Estonia (Tallinn, Tartu, Pärnu, Viljandi, Narva, Kuressaare).
Web-page can be used through computer or mobile. Web-page is fully mobile compatible. Optimized for devices (iPhone 5/SE, iPhone 6/7/8, iPhone 6/7/8 Plus, iPhone X, iPad, iPad Pro, Galaxy S5, Pixel 2, Pixel 2 XL).
Web-page usage is intuitive and doesn't need any previous experience or training. Can be used in general web user level. Web-page is as simple as possible to get the minimum necessary information. 
Movie Tracker helps to find nearest movie all over the cinemas in Estonia and nearest to you. It will save users time and it's easier and more convenient to remember or store one web-page over 7 different web-pages. It's totally free for the user.

**Overview of the www.kinos.ee**
There are 16 different cinemas in Estonia which all have their own webpages and movie schedules. As a movie fan, it's quite annoying to check different web-pages and find the best choice - meaning cinema location, movie and screening time. Cinemas movie-tracker is designed to solve that problem by gathering necessary information from all separate cinemas to one webpage. You can search for the movie and see all available screening times. You can make searches by date, time, location, movie and cinema. You can even look at the trailer of each movie. If you wish to see the movie, then there is a link to the cinema web-page from where you can purchase the tickets.


**Process**
As www.kinos.ee is a hobby project, designed by the group of interested users, then there is no Software Requirements Specification (SRS) created. Wished features and system behavior to deliver these features, was validated in design process. Fireframes of the features and process description was tested against group. Improvements was implemented and introduced again against group. With these kind of user behaviour testing the final fireframes were prepared.
No Software Project Management Plan (SPMP) was created, because there was only one programmer who delivered the code. So there was no need to create separate document.

**Product Documents**
There is used simple architecture to run the service. Queries of the movie schedules and timetables are done through cinema API and XML feed. For example Forum Cinema XML http://www.forumcinemas.ee/xml/Events/. Queries are done through batch processing and once a day. For ETL the SQL-SSIS is used. 
Raw data is stored in MySQL cloud DB. It's more safe and reliable to use www.kinos.ee own server because XML query time is lagging (up to 2 minutes). It's not suitable for end-users queries. Data is processed and cleaned. For that is used PHP syntax. 
Web-page is written in JavaScript, HTML and CSS. User queries are done against www.kinos.ee database. 

**User Guide**
Explains how to use the software from user's perspective. User functionality is described in separate document. 
