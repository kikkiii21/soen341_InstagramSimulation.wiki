## Team Members
| **Github ID** |   **Name**     | **ID**  |**Story Points**|
|-------------- |--------------- |---------|:---------------:|
|**kikkiii21**     |**Judith Lombardo** |**29737472** |    **71**      | 
|kilobeaw       |Jason Li        |40135468 |     52          | 
|jacklibb       |Jia Xin Li      |40136094 |     74          | 
|massimolopez11 |Massimo Lopez   |40095372 |     66          | 
|Khairo-kh      |Khairo Khatib   |40071125 |     80          | 
|YiHengYan      |Yi Heng Yan     |40060587 |     52          | 

Sprint presenter: Jia Xin Li and Judith Lombardo

Project presenter: Khairo Khatib and Judith Lombardo

## Project Summary
Wish your social media app had less spam chain messages and more cat pictures? Are you wasting time scrolling through long posts to find the felines? Catsagram is a brand-new social media app that keeps people in the loop through cat picture sharing without the spam and fuss. Explore the world through the adventures of other users with their posts or keep in touch with your loved ones. With our easy sign-up process, you can breezy get posting within seconds and enjoy the clutter-free interface. 

Skip the spam, use Catsagram. 

## Velocity and a list of user stories for each iteration

Total: 7 stories, 395 points over 12 weeks

[Sprint 1](https://github.com/kikkiii21/soen341_InstagramSimulation/milestone/1?closed=1) (0 stories,  0 points) 

 * NS [#3](https://github.com/kikkiii21/soen341_InstagramSimulation/pull/3): Added readme project description

 * NS [#13](https://github.com/kikkiii21/soen341_InstagramSimulation/pull/13) : Created basic registration page and user app

[Sprint 2](https://github.com/kikkiii21/soen341_InstagramSimulation/milestone/2?closed=1) (2 stories, 170 points) 

* US [#1](https://github.com/kikkiii21/soen341_InstagramSimulation/issues/1): As a user,I want to post a picture [100 points][Status: done]

* US [#9](https://github.com/kikkiii21/soen341_InstagramSimulation/issues/9): As a user, I want to register for an account [70 points][Status: done]

[Sprint 3](https://github.com/kikkiii21/soen341_InstagramSimulation/milestone/3?closed=1)(3 stories, 140 points) 

* US [#2](https://github.com/kikkiii21/soen341_InstagramSimulation/issues/2): As a user, I want to follow a user [60 points][Status: done]

* US [#7](https://github.com/kikkiii21/soen341_InstagramSimulation/issues/7): As a user, I want to comment on others' photos [40 points][Status: done]

* US [#60](https://github.com/kikkiii21/soen341_InstagramSimulation/issues/60): As a user, I want to have a personal page where my information is displayed [40 points][Status: done]

[Sprint 4](https://github.com/kikkiii21/soen341_InstagramSimulation/milestone/4?closed=1), Release(2 stories, 85 points)

* US [#61](https://github.com/kikkiii21/soen341_InstagramSimulation/issues/61): As a user, I want to access my settings page [50 points][Status: done]

* US [#36](https://github.com/kikkiii21/soen341_InstagramSimulation/issues/36): As a user, I want to modify my personal information [35 points][Status: done]


## Overall Arch and Design

Block Diagram 
[[images/soen341 Block Diagram.jpg]]
UML Diagram
[[images/UML.jpg]]

## Infrastructure
For each library, framework, database, tool, etc

Name and link

Max 1 paragraph description of why you are using this framework.

Max 1 paragraph description of other alternatives and why you didn’t choose them


## Name Conventions
List your naming conventions or just provide a link to the standard ones used online.

#Code
Key files: top 5 most important files (full path).


|File path with a clickable GitHub link |Purpose (1 line description)|
|---------------------------------------|----------------------------|
|                                       |                            |
|                                       |                            |
|                                       |                            |
|                                       |                            |
|                                       |                            |


## Testing and Continuous Integration

List the 5 most important unit test with links below.
|Test File path with a clickable GitHub link |Purpose (1 line description)|
|--------------------------------------------|----------------------------|
|[/instagram/accounts/tests/test_views.py#L83-L104](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/5c6b7366256f8ac07f4412e123915ed84db2b806/instagram/accounts/tests/test_views.py#L83-L104)|To test if the database is updated correctly when user changes their email|
|[/instagram/accounts/tests/test_views.py#L106-L132](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/5c6b7366256f8ac07f4412e123915ed84db2b806/instagram/accounts/tests/test_views.py#L106-L132)|To test if the database is updated correctly when user changes their password|
|[/instagram/accounts/tests/test_views.py#L169-L210](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/5c6b7366256f8ac07f4412e123915ed84db2b806/instagram/accounts/tests/test_views.py#L169-L210)|To test if the database is updated correctly when user follows another user|
|[/instagram/posts/tests/test_views.py#L44-L81](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/5c6b7366256f8ac07f4412e123915ed84db2b806/instagram/posts/tests/test_views.py#L44-L81)|To test if the database is updated correctly when user uploads a photo while creating a post|
|[/instagram/posts/tests/test_views.py#L12-L41](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/5c6b7366256f8ac07f4412e123915ed84db2b806/instagram/posts/tests/test_views.py#L12-L41)|To test if the database is updated correctly when user uploads a caption while creating a post|


List the 5 most important acceptance tests with links below.
|Test File path with a clickable GitHub link |Purpose (1 line description)|
|--------------------------------------------|----------------------------|
|https://github.com/kikkiii21/soen341_InstagramSimulation/issues/1|To Test the feature of a user can post a picture to the website|
|https://github.com/kikkiii21/soen341_InstagramSimulation/issues/2|To Test the feature of a user can successfully follow someone and have the following page where can see the followed posts|
|https://github.com/kikkiii21/soen341_InstagramSimulation/issues/7|To Test the feature of a user can successfully comment on posts(others and himself) )|
|https://github.com/kikkiii21/soen341_InstagramSimulation/issues/9|To Test the feature of a user can register for an account and login in |
|https://github.com/kikkiii21/soen341_InstagramSimulation/issues/60|To test the user who logged in can have a profile page that display all his posts|

This project used Travis CI as a continuous integration environment. Each commit automatically triggers a build in the environment and performs the developer-defined tests. Each unit test verifies different input groups from different features. Each build will result in either a "passed" or "failed" build, which indicates whether the tests were successfully completed.
[Click here](https://travis-ci.com/github/kikkiii21/soen341_InstagramSimulation) to access the CI.

Describe the choice of the static analysis tool and how do you run it. The static analysis tool should analyze the language that is used in the majority of your source code. 


## Appendix
Attach a report as an appendix (not counted for the 6 pages) from static analysis tools by running the static analysis tool on your source code. Randomly select 10 detected problems and discuss what you see.

