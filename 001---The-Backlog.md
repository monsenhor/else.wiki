# Backlog

The weird thing about a Backlog is it will not be done.

Well, some issues in the Backlog will be done, actually, but we need to focus, and do, what is more valuable, so we must choose the simpler and more valuable Issues, create the next Sprint and define the Epics. The first timebox must be enough to finalize a simple, valuable and functional product, normally 2 weeks. And forget the rest. Review daily all requirements and prepare the next Sprint. Publish the first release early. The MVP (Minimum Valuable Product) don't have all requirements and User Stories. It will have around only 10 features, the most simple and important ones.

In the next lessons we will explain with details what are Epics and Sprints.

On GitHub, the Backlog is made with the Issues list, a Sprint is a Project, and We can think of the Epics as Milestones.

As the first Backlog entries, we have 2 requirements:

![Backlog 001](https://drive.google.com/uc?export=view&id=1GAa7uY23liYws2x1712-_zDrrmH413Rs)

It's the basic requirements, we still need to split it into good user stories, specifying each functionality necessary to implement the features. Indeed we need to use this simple topics as the basements of our new software. It is done daily, beginning with the improvement of the project infra-structure and automation, and finalizing applying the tests, before deployment of the current prototype.

Each user story is developed in a specific Git branch. 

Now we need to write some technical issues, related to the beginning and finalizing the sprint.

* Prepare the Infrastructure
* Check and Deploy

So, our Backlog will be like bellow, for now:

![Backlog 001](https://drive.google.com/uc?export=view&id=1GAa7uY23liYws2x1712-_zDrrmH413Rs)

We will so create a new branch, named __ELSE_001_Prepare_the_Infrastructure__.

Our new software in this moment does not have any code or artifact. It's time to put hands on.

We will begin our first Sprint, but before we still need to define what we will do exactly and have some prevision of the effort necessary to do it. It does not need to be in minutes o hours. It's best if we think in efforts as a unit. It's common to use Fibonacci numbers, so the more simple effort has rate 1, next 2, 3, 5, 8, 13, and so on. It's absolutely necessary to check and compare the effort previsions and realized. It will define the project pace and the Sprints regularity. Remember, the Sprint can't be elongated. The Sprint timebox is fixed. If you realize you are note able to do all jobs scheduled for this Sprint, remove some early. If you realize you will have too much spare time, choose simple and valuable tasks from the Backlog. The Backlog will grow daily, after each revision. Talk to the Project Owner, the Business Analyst, and to the Scrum Master about what you believe must be changed to improve the work.

It's a good practice, one of the foundations of the Agile process, committing and pushing to the repository several times a day. Do the small work possible, only one command, one library installation, one edition, preferably a single file, a single line of code or create a single simple function. Push early, don't accumulate too many commits.

## Infrastructure

__As a developer I need an workbench, so I can create and test prototypes__.

* Prepare an empty __Node.js__ project using __npm__. 

    * __RATE__: 1
    * We could choose __yarn__, Gulp, Grunt, Bower, Webpack or even Browserify. We have many package and build managers.

* Install the basic tools and frameworks we need.
    * __RATE__: 3
    * Jest
    * Express
    * MongoDB
    * React

* Install the Automation, CI/CD, using GitHub actions and AWS instances.
    * __RATE__: 5

* Prepare the first test, to assure the project exists and works.
    * __RATE__: 2

* Setup the AWS instances to be accessible, secure and monitored.
    * __RATE__: 8

As we have all infrastructure installed and had a chance to test and play in the new workbench, we must request a merge of this branch to the main branch. And begin a review, deciding what more will be done in this Sprint.


