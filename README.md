# My GitHub Repository

Hello Github!

I'm learning Git and GitHub as part of my journey to becoming a Full-Stack Developer.

## Skills I'm Learning

-Git
-Github
-JavaScript
-Python
-C#
-React

## Goals
In todays Lesson I learned how to create a new Branch using git branch "branch_name"
First i created a new branch called (main) and then created second branch called (profile_update)
then used command git switch "branch_name" (in our case : git switch profile_update)
 Well now we jumped from main branch to profile_update

But ????

How do we know if we have switched and how do we check?
use (git status) command to check the list of branch we created and green font indicates which branch we are currently on.

## My Lesson 3 - Pull Request 
Now we are about to learn how to use "Pull Request"
I just created a new branch but this time i didn't use (git branch "branch_name") instead i used (git switch -c "branch_name") which actually creates a new branch and switches to it
So before we created a branch using (git branch "branch_name") and then used (git switch "branch_name") to switch, but if you use (git switch -c "branch_name")  then u don't have to switch.GIT git 

## Lesson 4 - Git Clone

So This basically is that if you are a software engineering who just recently got hired and your team is working on a project, but you don't have that project on your local computer yet to work on.
you use "git clone" to clone that project and strat working on it.

so how to use it :

Remember Your git stays were ur terminal path stays , So any changes that you do make sure that ur git path also follow where u working at
Ex: Now if i want to commit or push any changes u do  on D:\Github-Practice\README file  ur terminal path have to be there too, if its in D:\Github-Clone\github-practice it won't work.

These are the commands u need to keep in mind

cd - change folder to
cd .. - Go back 1 folder
pwd - to see which folder u currently in or path

or you can directly go to a specific directory using (cd D:\Github-Practice)


        "I just created a clone using git Clone command 
        but these details that i'm entering is on original 
        these contents are new,
        making sure i can use git pull to pull those content from this original to clone"

        okay i have added these details on my original file now i will use git pull origin main to get it from original

Once the content is been added it won't show on Visual Studio readme.md file, But it's updated, you might need to exit and reopen orrrrrrrr
you could use git show HEAD:README.md to see the updated version on terminal viewer once you can see it, to go back to ou terminal path Press 'Q'

OR

use git --no pager show HEAD:README.md

This will show the content and also make sure the cursor is on the terminal to type commands
<<<<<<< HEAD
        
        
 ## Lesson 5 -Git Fetch

 Again 
  git pull downloads changes from GitHub and integrates them into your current branch.
  git fetch downloads information about changes from GitHub but doesn't merge those changes into your current branch.       

  Think of it like this 
  Imagine your colleague updates project on Github.

  you want to check what they have changed before bringin those changes into you own project
  That's when git fetch is useful.

  So the content  i'm writing now is in original again now i want to make sure that i can use git fetch and see what collegue has done ;) (Think as if these contents are written by collegue)
=======


        

        
>>>>>>> 0c905d93f2a4499e9876af209eaddb55cebf0122
