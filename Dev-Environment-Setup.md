### Required Tools to download locally
* Docker
* Git
* ESLint extension in VSCode

### Environment Setup
1. Clone the repository 
In your VScode, open a bash terminal and paste the command 'git clone https://github.com/Garycheng92/PromptMail.git'

2. Docker Setup

In your root directory of your project, run the command 'docker-compose up --build'

In your browser, visit: http://localhost:3000/ and ensure you see the VITE + React logo, our local front end will be hosted on this port

Also visit: http://localhost:3000/ and confirm you see a message that says 'Backend is running!' this will be our backend port for our local development

If you encounter any error or are finished developing for the day, Press CTRL + C a couple times in the bash terminal where the docker container is running. After exiting the container, paste the command 'docker-compose down -v'

Currently the only dependencies are react and nodejs, if there are any future libraries or tools needed, message the team and we can add it as a dependency to our docker container.

## Any updates made to the front end or back end will automatically be rendered in the local environment. 

### Git Practices
For every new issue that is created, create a new branch that addresses that issue for example:
![Screenshot 2025-07-08 142327](https://github.com/user-attachments/assets/bbf289ae-17aa-46d7-b779-eacaef9f3c75)

Click create a branch and the menu will appear:
![Screenshot 2025-07-08 143638](https://github.com/user-attachments/assets/b4e3661d-f493-42d5-aaf1-0adb7b1064d0)

Click create branch

In your IDE open a bash terminal and paste these commands:

git fetch origin

git checkout 'Your branch name'

The branch assigned to that issue will be named 7-test-base-case-api-calls
## git checkout ensures your current branch you are working on is not the main branch

Once you completed your work for that issue, run the following commands:

git add .

git commit -m "Your commit message"

On your first commit you will run into this message:
![Screenshot 2025-07-08 143926](https://github.com/user-attachments/assets/a5b9a713-5b22-4263-bfbe-c5d091fdf1b6)

Simply run the commands stated with your email for the first command and your name for the second

Once that's done run 'git push'
Your work will be pushed for review

Navigate to https://github.com/Garycheng92/PromptMail/pulls and open a new pull request, a notification will be sent to #project-status in discord where someone on the team will review your code.

Once it is approved, merge into main

## Only the local dev environment is configured, I haven't figured out google cloud deployment yet
## Always remember to run 'git pull' when you start working to pull in changes that were made to the main branch from other team members.



