
* Infrastructure: Massimo
* Static Analysis: Khairo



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
[[images/soen341 Block Diagram-2.jpg]]
UML Diagram
[[images/UML.jpg]]

## Infrastructure
For each library, framework, database, tool, etc

Name and link

Max 1 paragraph description of why you are using this framework.

Max 1 paragraph description of other alternatives and why you didn’t choose them

[Django Web Framework](https://www.djangoproject.com/start/overview/)
The Django web framework was used to develop the backside of the application. The Django Framework provides lots of built-in libraries for creating our application. Django uses an MVT (Model View Template) architecture. Django has a pre-build User model, which is a feature built in to Django so that a programmer does not need to create a model for a user. For every feature that we wanted to include in our app, a model class was made for that feature. This way we never had to directly communicate with the SQLite database. By creating a class that extends the Django model class, the attributes in our classes for our features made up the templates of our database. Django makes it easy to automate test cases for Travis CI. We can run test by running the script and Travis will assert if our test is correct. The libraries that Django provides make it very easy to develop the application. 

There are other frameworks for developing web apps like Flask, and Ruby on Rails. We did not use Ruby on rails because it uses Ruby. Django is a python-based web development app and since python was more familiar to us, we went with Django. Flask is also using python to develop applications. But Django has a wider library to chooses from and more functionalities that make it easier to develop apps. Django has tools to communicate with the database without learning any of the code for SQLite. With Flask, however, since it does not have those libraries, we would have had to make the templates for our features directly using SQLite database language, which would have been another learning curve.

[Django rest Framework](https://www.django-rest-framework.org/)
The Django Rest Framework is an API used to transform the data being sent and received by the database into json routes. The Rest Framework is necessary for our website because since we are using React to connect to the frontend of the application, the data must be transformed into a json format so that it can be read by the React components. With the Rest Framework, we create serializer classes for each of our models. These classes are what convert our models in the database into a json route. Then we create the views classes for the models which show are the actual routes for passing in data to our website. The Views classes are the backend routes of the site. These routes are where we either update or add features to the data in the database.

The Django rest Framework is the only way we know how to convert our data into a json format. One way that we were considering creating passing in data was by creating our own forms to pass in data to our models. To do this we would have needed to use some HTML, CSS, and some python scripts to create the forms, as supposed to using the tools provide by the Rest API to create our json forms. Unfortunately, it would have taken a lot of time to create forms this way and would have been difficult to transform our data into something that the frontend can use to display that data. The Rest API was the optimal choice and only took us hours to learn the basics of the framework.

•	Django knox library
[React](https://reactjs.org/)
The React Framework is a JavaScript frontend Framework. We designed components in the JavaScript files so that the components can display that information in the links of the website. We created fields inside our components so that users can enter the information to either post a picture, follow a user, comment on a post and update their profile. There is also code in our components to return to us the data in a JSON format so then we can see the user's posts, number of followers, etc… We used JavaScript to come up with the components for the site, a bit of Html to create the main route of the site, in which all routes will access that Html route, and a bit of CSS for formatting the HTML pages.

There are other frontend frameworks for displaying our web pages such as Angular JS and Vue JS. These are also good options for creating a website. However, the React Framework is the most popular frontend tool according to Google trends in comparison to Vue and Angular. So it is more beneficial for us to learn a framework that more people are using. Also, React is important still to learn for Frontend development since many companies require frontend developers with experience using React JS. 


## Name Conventions
###  Python code
* The styling of python code follows PEP8 documentation. https://www.python.org/dev/peps/pep-0008/#type-variable-names
* Variable name are almost always written in snail case (eg. a variable for the number of followers: number_of_followers)
* Class Names are Capitalized (eg. FollowListAPI)
* Function names are in snail case.

### JavaScript code
* The styling of JavaScript code follows this general guideline. https://www.labkey.org/Documentation/wiki-page.view?name=naming
* variable names/components are in camel case (eg. a variable for the number of followers: numberOfFollowers)

#Code
Key files: top 5 most important files (full path).


|File path with a clickable GitHub link |Purpose (1 line description)|
|---------------------------------------|----------------------------|
|[instagram/posts/models.py](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/main/instagram/posts/models.py)|Post class inside models.py to create post format and return the picture and the caption author.|
|[instagram/posts/views.py](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/main/instagram/posts/views.py)|Contains the PostAPI, PostCommentsAPI and PostDetailAPI required to post a picture, picture details and post comments.|
|[instagram/posts/serializers.py](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/main/instagram/posts/serializers.py)|Set fields for the post ID, caption, picture, author name, comments and date of posting.|
|[instagram/posts/urls.py](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/main/instagram/posts/urls.py)|Contains the paths for the PostAPI, the PostDetailAPI and the PostCommentsAPI to link to the postsEndpoint.|
|[instagram/frontend/src/components/SharedComponents/CreatePost.js](https://github.com/kikkiii21/soen341_InstagramSimulation/blob/main/instagram/frontend/src/components/SharedComponents/CreatePost.js)|Component that creates the post, caption and comments.|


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
|https://github.com/kikkiii21/soen341_InstagramSimulation/issues/36|To test he feature that a user can modify information for his or her user account|

This project used Travis CI as a continuous integration environment. Each commit automatically triggers a build in the environment and performs the developer-defined tests. Each unit test verifies different input groups from different features. Each build will result in either a "passed" or "failed" build, which indicates whether the tests were successfully completed.
[Click here](https://travis-ci.com/github/kikkiii21/soen341_InstagramSimulation) to access the CI.


For static analysis, this project utilized a tool called [Deepsourse](https://deepsource.io/). Deepsource is a static analysis tool that can be used with many programming languages such as Python and JavaScript. Since Deepsource supports both languages and frameworks we are using in this project, it is a perfect choice to use in our case. The tool requires a config file that will be setup automatically based on the user settings. Then after authorizing GitHub repository with Deepsource, static analysis is performed on every commit/pull request. (based on user preferences)

The appendix has a description of 10 issues found in the static analysis report. You can also view the full analysis report by clicking on the Deepsource badge in the README file. Alternatively, click on [this link](https://deepsource.io/gh/kikkiii21/soen341_InstagramSimulation/?ref=repository-badge) to go to the report.


## Appendix

Below we can see 10 selected issues from the static analysis report and some discussion on the reasons for the issue and the possible effects it may have on the project.
---

[[images/static1.png]]

[[images/static11.png]]

From the static analysis, we can see that we have some assigned variables that we are not using anywhere in the code. This can cause many issues related to the readability and maintainability of the code. The most likely cause of these unused variables is incomplete refactoring. Also, this can affect the performance and load time of the code if there are too many unnecessary variables. Refer to the screenshots above for the analysis error message and an example of an occurrence of that error in the code.

---

[[images/static2.png]]

[[images/static22.png]]

The issue here is that we are overriding without ensuring the both overridden method and overriding method accept the same number/type of parameters. While python still allows this, it can result in an unexpected behavior. Specifically, errors can happen when the overriding method is called with a number of parameters that is also acceptable by the overridden method. According to the analysis description, this violates the Liskov substitution principle.

---

[[images/static3.png]]

[[images/static33.png]]

Here we are inherited the abstract class BaseSerializer, but we did not override all the abstract methods in that class. This can cause errors if the methods are used, or it can result in an unexpected behavior.

---

[[images/static4.png]]

[[images/static44.png]]

According to the analysis report, it is recommended to include propsType to avoid runtime errors. Setting propsType for our props ensure that we always have the right type of props, and we always have a value for the props when they are required. It is recommended to always add propsType for a component as it avoids runtime errors. Using this can improve the reliability of the code as the developers can get a warning when invalid props are being passed.

---

[[images/static5.png]]

[[images/static55.png]]

Opening a file using &quot;with&quot; statement is preferred as function open implements the context manager protocol that releases the resource when it is outside of the with block. Not doing so requires you to manually release the resource.

---

[[images/static6.png]]

[[images/static66.png]]

Some props in react adds a lot of complexity to components (such as styling related props). It is a good practice to refrain from using such props on React components. Note that this complexity issue only applies for actual React components and not DOM nodes such as &lt;div&gt;. Therefore, it is better to use DOM nodes for these complex probs rather than adding them directly in react components.

---

[[images/static7.png]]

[[images/static77.png]]

It is not always a good practice to use string literals in JSX expressions. We might need to stay consistent with our naming or implement a translation system which can be a lot easier in we have strings encapsulated in JavaScript or JavaScript variables.

---

[[images/static8.png]]

[[images/static88.png]]

When writing JSX code we need to be careful with the attributes and naming. All DOM properties should be used in camelCase style unlike what we would do if we were writing pure HTML. For instance, in the image above we are using the &quot;for&quot; attribute which is what we would use in a normal HTML document. However, in JSX the same attribute should be called as &quot;htmlFor&quot;.

---

[[images/static9.png]]

[[images/static99.png]]

A bind call or arrow function in a JSX prop will create a brand new function on every single render. This is bad for performance, as it may cause unnecessary re-renders if a brand new function is passed as a prop to a component that uses reference equality check on the prop to determine if it should update.

---

[[images/static10.png]]

[[images/static1010.png]]

As we know, the default value for the HTML attribute &quot;type&quot; in a button element is submit. This implies that if we do not specify the &quot;type&quot; attribute to a button it will take the default value of submit. However, it is a bad practice to omit the type attribute even if we want a submit button. This can cause unwanted behavior and reloads of the page if we omit the attribute somewhere we are not submitting.

