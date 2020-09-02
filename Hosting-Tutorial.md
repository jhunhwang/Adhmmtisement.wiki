# Backend

We will be using Heroku.

Why? 
1. Because it is free, 
2. It doesn't require a credit card.
3. It supports NodeJs 
4. It is easy to setup

## Steps 

1. Initialize a Heroku App 
2. Setup Heroku App to connect to your team's repository on GitHub
3. Prepare and run a deployment script to push relevant files to a new branch named `heroku`
4. Go to Heroku to set up an auto-deployment from the new branch `heroku`
5. Deploy
6. Check that backend is hosted
7. (Bonus) Try out automatic deployment

### 1. Initialize Heroku App

1. Go to https://heroku.com
2. Register an account
3. Login to Heroku
4. Click on `new -> Create new App`, a dropdown at the top right corner
5. Give your app a name (probably your team's name)
6. Leave the region as the United States (doesn't matter for our project)
7. Ignore pipeline
8. Click `Create App`
9. If you look at your address bar, you'd see that you have been redirected to `deploy/heroku-git`
10. In this page, you should see 3 sections
    1. Add this app to a pipeline (Which we will ignore)
    2. Deployment method (Which have `Heroku git` selected by default)
    3. Deploy using Heroku Git (Which changes based on what (2) is selected)
11. If you can see the 3 sections, we have successfully created the app.

### 2. Connect Heroku App to Team's Repository

1. In the 2nd section, click on `Github, Connect to Github`
2. You will notice that the 3rd section has changed to `Connect to GitHub`
3. Connect Heroku to your Github account
4. Under `Search for a repository to connect to` select `ADES-FSP`
5. In the text field, `repo-name` enter your team's repo name and hit `Search`
6. Find your repository and click `Connect`
7. You will notice that the 3rd section has changed to `App connected to GitHub` and that your repository is connected by you.
8. You should also notice 2 additional sections has been added
    1. `Automatic deploys` and
    2. `Manual deploy`
9. You should see `Choose a branch to deploy` in the `Automatic deploys` section, currently, we have not set up the branch yet.
10. We will revisit this after setting up the branch. For now, let us move to the next step

### 3. Prepare deployment script

1. Go back to VSCode
2. `cd` to the root folder
3. Create a new file `deployment.txt` just so that you can reference the command in the future. 
4. Open the file `deployment.txt` in VSCode
5. Add the following line to the file 
    ```
    git subtree push -P backend origin heroku --squash
    ```
    > In a nutshell, this command pushes the files in `./backend` onto a new branch in `origin`(Github repository) named `heroku`
6. Run the command. 
7. Head to your repository in Github and check that the branch is created 
8. Once it is all good, head back to https://heroku.com to set up automatic deployment

### 4. & 5. & 6. Set up auto-deployment & Deploy & Check

> Back in heroku.com, if you have exited the page, click on the app name, you would be in the `overview` page, click on `deploy` to be brought back to the `/deploy/github` page.

1. Go to the section titled `Automatic deploys` 
2. Under `Choose a branch to deploy` you should now be able to find the `heroku` branch
3. Leave `Wait for CI to pass before deploy` unchecked
4. Click `Enable Automatic Deploy`
5. After some loading, it should say `Automatic deploys from heroku are enabled`
6. This means that whenever you push some changes to the `heroku` branch, Heroku will automatically deploy the new version.
7. In order to deploy the current branch we need to do a manual deployment 
8. In the next section `Manual deploy`
9. Choose the `heroku` branch and hit `Deploy Branch`
10. After some loading, some logs will display on the deployment process
11. Once everything is done, the app is deployed.
12. Go to the deployed URL to check that your app is deployed
13. On the browser, by default a GET request is sent, so you can probably test your app by testing the `result` API. 

### 7. (Bonus) trying out automatic deployment

1. Go back to VSCode > Backend > app.js 
2. Let us create a new endpoint to tell us which endpoints are available. 
    ```js
    app.get('/', (req, res) => {
        return res.json({
            message: "Welcome to JiBaBoom - <TEAMNAME>",
            availableEndpoints: [
                 'POST /basic/insert { "data": [ {key1: value1, key2: value2, ...} ] }',
                 'POST /advance/insert { "data": [ {key1: value1, key2: value2, ...} ] }',
                 'GET /basic/result?para1=value1&para2=value2',
                 'GET /advance/result?para1=value1&para2=value2',
            ]
        });
    });
    ```
    > replace `key1`, `value1`, `para1`, etc... with respective key, value and parameter of your problem
3. Save the file, stage it, commit with message (`Add welcome message`)
4. cd to root (i.e. `cd ../` if you're in backend folder)
5. Open `deployment.txt` copy the script in the file.
    ```
    git subtree push -P backend origin heroku --squash
    ```
6. Run the command in the terminal.
7. Go back to Heroku to check on the deployment progress
8. Once the deployment is done, enter the URL into your browser to see the welcome JSON message.

## 

# Frontend 

We will be using Github Pages. 

Why? 
1. It is free
2. It is easy to setup
3. We only need to serve Static Content

## Steps

1. Prepare and run a deployment script to push relevant files to a new branch named `gh-pages`
2. Go to Github to check if it is deployed
3. Check the frontend is hosted
4. (Bonus) Try making changes

### 1. Prepare deployment script

1. Go to VSCode
2. `cd` to the root folder
3. Similar to backend deployment, we will put our script in `deployment.txt` so that you can reference the command in the future. 
4. Open the file `deployment.txt` in VSCode
5. Add the following line to the file 
    ```
    git subtree push -P frontend origin gh-pages --squash
    ```
    > In a nutshell, this command pushes the files in `./frontend` onto a new branch in `origin`(Github repository) named `gh-pages`
6. Run the command
7. Head to your repository in Github and check that the branch is created 
8. Once it is all good, we will now head back to GitHub to check the deployment progress

### 2. Check the frontend is hosted

1. Go to your repository on Github
2. On the right side of the page, look for `environments (1)`, it should be above `languages`
3. You should see a `rocket` icon with `github-pages`, click on it.
4. It will lead you to this page `/deployments/activity_log?environment=github-pages` 
5. And you will see a timeline with the latest event being `Deployed by Github Pages XXX minute/seconds ago`
6. Click on `View Deployment` to go to the hosted website.
7. If you see the website, your app has been deployed successfully.
8. If not, you should open the `inspect` to see if there are any error logs. 

### 3. (Bonus) Try making changes

1. Go back to VSCode --> `/frontend`
2. Open the `index.html` file and make some changes somewhere. 
3. Save the file, stage it, commit with message `"Add changes to index.html"`
4. cd to root (i.e. `cd ../` if you're in frontend folder)
5. Open `deployment.txt` copy the script in the file.
    ```
    git subtree push -P frontend origin gh-pages --squash
    ```
    > In a nutshell, this command pushes the files in `./frontend` onto a new branch in `origin`(Github repository) named `gh-pages`
6. Run the command
7. Once it is all good, head back to GitHub to check the deployment progress

# Mobile

1. Open Android Studios
2. Open your project > mobile > android
3. Don't update Gradle or Gradle plugin (I suspect there's a React-native dependency issue)
4. Go to `Build` (On top) > `Generate Signed Bundle / APK`
5. Select `APK` then `Next`
6. Under `Key store path` click `Create New...`
7. For `Key Store Path` look for your project > mobile > android and name it `jibaboom-keystore`
8. Set the password as `jibaboom-keystore`
9. For `Alias` set the value as `jibaboom-mobile`
10. Set the password as `jibaboom-mobile`
11. Keep the validity as the default value 
12. Set the first and last name as `jibaboom`
13. Click `Next`
14. Keep the destination folder as it.
15. For `Build Variant` select on `release`
16. Click `Finish`
17. Once the build has completed. 
18. Go to your github repository 
19. Search for `tags` on the page
20. Click on `Create new release`
21. Set the title as "ADES Mobile Submission"
22. Give it a meaningful description "e.g. FINALLY DONE WITH ADES!"
23. Also, in the description, mention the Sdk version this is compiled for (hint: check your `build.gradle` and search for `compileSdkVersion`)
24. Go to Your project > mobile > android > app > release 
25. Drag and drop `app-release.apk` onto the section that says `Attach binaries by dropping them here or selecting them.`
26. Click "Publish Release"


