Just like we could edit a card through the GitHub online editor, we can also add cards to the project. If you haven't already, please read the [Editing a Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial:-Editing-a-Card) and [Making a Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial:-Making-a-Card) tutorials. This tutorial will build on them.

## 1. Forking the Repository

Unlike editing a card, adding a card requires that you work in your own fork of the main project repository. A **fork** is your own copy of the project repository. Any changes you make to your fork do not affect the main repository. But you can make a **pull request** requesting that changes in your fork be incorporated into the main repository. Woo hoo!

### Update Your Fork

If you have edited a card before, you will already have a fork of the repository. :thumbsup: Check out the instructions below to make sure your fork is up to date.

*If you have not edited a card before, skip ahead to the instructions for How to Fork the Repository.*

First, go to your GitHub Profile page. You can get there by clicking your avatar in the upper right hand corner and selecting "Your profile." Click on the **Repositories** tab to see your repositories. You should see something like this:

![](images/add-card1.png)

Look at that! You have your own **aliemcards** repository. Notice that it says *forked from aliemteam/aliemcards* right underneath it. That means just what it sounds like.

Click on the repository title to go that repository page. 

Now, Let's make sure your fork is up to date. The repository page gives you all kinds of information about your repository. Look for a line above the list of files that tells you if you are up to date or not. My demo account is out of date!

![](images/add-card2.png)

Notice that it says **this branch is 5 commits behind master**. That means just what it says. If you recently forked your repository you might be up to date. In which case you are done and can move on to step two. Otherwise, let's continue on.

Click the `Pull Request` button to initiate a pull request to get your fork up to date.

You will see a screen like this:

![](images/add-card3.png)

It says *there isn't anything to compare* because it is trying to create a pull request of changes *from* your repository *to* the main repository. Notice that the `base fork` is **aliemteam/aliemcards** and the `head fork` is your fork. 

We need to reverse those!

Use the little drop down menus to set the `base fork` to your repository, eg **ilovefoamed/aliemcards**, select the appropriate branch, most likely **master**. Then set the `head fork` to **aliemteam/aliemcards**, master branch. 

Now you should see a button allowing you to make a **pull request**.

![](images/add-card4.png)

The rest of the process is just like the pull request we made in the [Editing a Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial:-Editing-a-Card) tutorial.

:tada: That's it! Your fork is now up to date with the main repository. Nice work.

### Create a New Fork





