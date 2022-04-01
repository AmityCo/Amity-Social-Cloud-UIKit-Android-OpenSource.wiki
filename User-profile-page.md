This page shows user profile information as well as user feed.

There are two views for the user profile page.

## 1. User's own profile

This view allows the user to see his own user profile detail and his own user feed. There are two  states user can see.

**Default state :** Allows user to see his own following user counter and Follower user counter.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McyGv-g4WgnkxqSPeDO%2F-McyIrE1r-Qqc6UySGsn%2Fimage.png?alt=media&token=01cfaeaa-6345-4ecb-9129-dde6aea97ef4)


**Request pending state :** Allows user to see his own following user counter, Follower user counter, and also the follow request he received.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McyGv-g4WgnkxqSPeDO%2F-McyIxY1270OGsYmFiom%2Fimage.png?alt=media&token=406e1dcd-a520-4886-8209-100aef55163f)

# Features

| Feature | Description |
| ------------- | ------------- |
| Follower counter | Shows the total count of followers. It will redirect to Following / Follower user list page when tapped. |
| Following counter | Shows the total count of users that you're following. It will redirect to Following / Follower user list page when tapped. |
| Pending follow request section | If you have pending follow requests from other users, you will see the pending request section. It will redirect to Follow request page when tapped. |
| Edit user profile | It will redirect to User profile edit page when tapped. |
| 3 dot button | It will redirect to User setting page (2.2) when tapped. |

## Components
* [User feed](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-Android-OpenSource/wiki/User-feed) 

## 2. Other user's profile

This view allows the user to see other user's profile detail and their user feed. There are two states user can see.

In the other user view , UIKIT has two main views that support the Follow user connection and the User privacy view.

**Default state:** Allows user to see the connection between the current user and the target user profile.

**If the current user is NOT connected to the viewing user and Private setting is Public**

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McyGv-g4WgnkxqSPeDO%2F-McyJ3MsgRZ-_MWokM6L%2Fimage.png?alt=media&token=aedebd26-7451-4220-ad86-74ef86f0ac19)

**If the current user is connected to the viewing user and Private setting is Public**

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McyGv-g4WgnkxqSPeDO%2F-McyJRjtXclYcuc1dhA7%2Fimage.png?alt=media&token=c7560776-f836-4b6e-82f3-104ecd23b104)

**If the current user is NOT connected to the viewing user and Private setting is Private**

User feed is not shown since the current user is not connected and private setting is private.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McyGv-g4WgnkxqSPeDO%2F-McyJgXQPwPDGQclQyHE%2Fimage.png?alt=media&token=bcc70349-894a-4a33-9e82-a803c50bd6a5)

**If the current user has send request to the viewing user and Private setting is Private**

Cancel request is shown if user has pending request and waiting for the request to be accepted.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McyGv-g4WgnkxqSPeDO%2F-McyJpG0dIXX0w9mHcxK%2Fimage.png?alt=media&token=595c18b9-d44a-4104-9b10-fbd594689265)

## Components
* [User feed](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-Android-OpenSource/wiki/User-feed) 

# Features

| Feature | Description |
| ------------- | ------------- |
| Follow button | When tapped, the system will make a connection with the User. <br> If the Connection method = with request, system will change to cancel pending state. |
| Cancel request button | When tapped, follow request will be canceled |
| Follower counter | Shows the total count of followers. It will redirect to Following / Follower user list page when tapped. |
| Following counter | Shows the total count of users that you're following. It will redirect to to Following / Follower user list page when tapped. |
| Pending follow request section | If you have pending follow requests from other users, you will see the pending request section. It will redirect to Follow request page when tapped. |
| Edit user profile | It will redirect to User profile page when tapped. |
| User feed (Private view) | If a connection was not established, the user profile and the Private setting is Private. |
| 3 dot button | It will redirect to User setting page (2.2) when tapped. |

