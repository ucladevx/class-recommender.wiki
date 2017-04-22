DevX: Class Recommender Project Spec

About the project: This project is a web application that will be used by UCLA students to obtain class recommendations for their upcoming quarter, based off of classing they have taken in the past and how they liked them, as well as Bruinwalk data. The idea is that each student will be able to get personalized recommendations that fit his or her schedule, as well as the classes that they still have to take. 

User Experience Overview

1. Login/Sign up: The user will need to sign up and log in to use the application. This is so that we can store their information (such as classes they've taken) and access them to give individualized recommendations. Authentication will be done through either Google or Facebook. 

2. Initial (first time sign-up) view: similar to Flipboard basically. Users will be asked to upload a PDF of their transcript, and then will be presented with a view for each class they've taken, telling them to rate it as thumbs  up or thumbs down. This will happen only once to the user, and must be done so that we can extract data about which classes they liked and did not like. 

3. Then, the user will receive their recommendations. The class recommendations will be in the form of a list, and be sortable by various keys (like class type). 

Tech stack

- Python/Flask backend. Python is the most useful language for fast data experimentation and analysis, and Flask is a lightweight framework that will let us quickly package up our models into data endpoints. 

- React front-end. 

![](https://github.com/ucladevx/class-recommender/blob/master/Untitled%20Diagram.png)