Batch Explorer supports connecting to national clouds. 

## Login to a national cloud
You will have to change Batch Explorer environment. To do so, on the top menu bar, change `Environment > Azure environment` to the desired one.

![](images/national-clouds.png)

Batch Explorer should close and show the login window to the specified cloud environemnt.

To revert to public cloud go back to the menu item `Environment > Azure environment` and pick `Azure public`


Please note that national clouds can be a bit behind in Batch api versions and Batch Explorer `insider` version might upgrade for public cloud to get the newest functionalities which would break the national cloud experience. In the time national cloud is out of date user can stay on the `stable` version of Batch Explorer which will always be compatible.