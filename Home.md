# SWE Obstacle Course
By Faizaan Christie

I have for you a few small challenges that shouldn't be too difficult to complete!

## Goal
Our goal is to understand the Git workflow we're going to be implementing!

## What you need to do
First, you are going to get acquainted with the CLI.
### Command line

A lot of work that we'll be doing will revolve heavily around the cli (command line). 

Don't be afraid if you haven't really gotten used to it - it's actually very intuitive once you get the hang of things.

Please begin by watching the CLI tutorial corresponding to your OS (even if you know some basics):
* [Windows CLI tutorial](https://www.youtube.com/watch?v=MBBWVgE0ewk)
* [macOS CLI tutorial](https://www.youtube.com/watch?v=aKRYQsKR46I)

> If you use any *nix (excluding mac) OS I'm sure you know your way around a terminal. 🥇 

Once you're done, you can move on to Git.

## Git
**USE YOUR COMMAND LINE FOR THIS ONLY!**

1. Look at [https://github.com/Software-For-Love/obstacle-course/blob/master/swe-put-your-name-here.md](https://github.com/Software-For-Love/obstacle-course/blob/master/swe-put-your-name-here.md)
> You're going to be putting your name here
2. Clone the repo `git clone https://github.com/Software-For-Love/obstacle-course.git`
3. Create a new branch:
```bash
git pull origin master
git checkout -b yourname/purpose-of-branch (i.e. faiz/adding-name)
git branch

// your branch name should show up!
```
4. Modify the file `swe-put-your-name-here.md`
5. Push to **your** branch! 
```bash
git status
git add -A
// ^ use at your own risk
git commit -m "my message that follows the guidelines"
git push -u origin my-guideline-abiding-branch-nam
```
6. Open a Pull Request from your branch to the master!
> Read this [https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)
7. Request review from me @FaizChishtie! (Add me as a reviewer)
> Usually you will request a review from your SWE lead developer!
8. Await approval!
> If there are any issues you'll have to refactor your work! We're all here to help with that so don't be afraid to make mistakes!
9. Once I have approved and merged your branch, you can delete it if you'd like.

Take a look at my Pull Request! [https://github.com/Software-For-Love/obstacle-course/pull/2](https://github.com/Software-For-Love/obstacle-course/pull/2)


This should be completed within *7 days* of you being assigned this task!

Good luck!
