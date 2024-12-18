# Procedures for updating the iPad at WAM 

1. Log in to GitHub.
2. Go to the main wam-ipad project page
3. Create a new branch for your changes
4. Change to that branch.
5. Make all your changes in your new branch. 
6. Edit localversion.xml and change the integer to one mare than you see there. This will tell the iPad to update. 
7. When you're done making changes, create a Pull Request.

From there, an admin or moderator will review your changes and if all looks good, will merge your changes into the "main" branch. 
At the completion of the merge, the iPad will update automatically.  
The admin or moderator should then deploy the code to the test site so you can see your changes. 