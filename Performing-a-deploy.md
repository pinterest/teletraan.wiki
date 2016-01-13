Deploy board is our UI. It contains features like (but not restricted to):
* Create/Monitor/Abort Deployments 
* Create/Edit/Delete Environments
* View Hosts/Builds

## Create a deploy
1. Go to Teletraan in your web browser.
2. Select the service you want to deploy.
3. Click 'Create a deploy' on the left side, and choose your first stage (example: canary). Alternatively you can click a recently published build from the "Builds to Deploy" tab.
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/CreateDeployButton.png)
4. Choose the build you want to deploy. You can click the "Show commits" button to see a list of commits related to this build. These commits are linked to github and phabricator so you can also view them there.
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/ChooseABuild.png)
5. Click Deploy it, and it's done!  The deploy page tells you the current status of deploy.
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/DeployStatusBar.png)



