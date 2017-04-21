
This is a web application that recommends classes to take at UCLA based on your previous classes and how you felt about them. 

# Application Flow
1. Sign-in using google account (OAuth)
2. If no previous user data, then sign-up
3. Ask if they want to update classes taken, if yes, then display sign-up page

6. Then find a class that is both compatible with their schedule and that they should like. 
7. Display and save predicted classes into db. 


# Sign-up Flow
1. Upload resume -> parse info from resume
2. Display our parsed info and ask them to correct it.
3. Ask them what categories they like and save that as well
4. Save info to database