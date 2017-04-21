The backend of our project will have four main parts. 

# OAuth login and User data
**POST https://localhost:5000/login**

**POST https://localhost:5000/logout**

Need to login and logout, perferably using FB (so we can store who's going to take a class with who). 

Need to use OAuth to do this, maybe OAuth2? To tie this in with Flask, we may use [Flask-OAuth](https://pythonhosted.org/Flask-OAuth/)

# Text Extraction and Transcript Parsing
**POST https://localhost:5000/extract**

# Saving information into the database

# Return Valid Classes that User might like