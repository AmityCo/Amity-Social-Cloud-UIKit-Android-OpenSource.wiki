# Custom event handler
UIKit emits events that can be intercepted and processed by custom logic. 

For example, you might want to know when a user taps a user avatar. You can intercept `onClickUserAvatarevent` and define your desired behavior. 

### Supported events

| Event | Parameter | Condition |
| ------------- | ------------- | ------------- |
| onClickUserAvatar | user: AmityUser | community avatar or community display name is tapped |
| onClickMessage | community: AmityCommunity | message button on community page is tapped |
| onClickEditProfile | community: AmityCommunity | edit profile button on community page is tapped |
| onClickEditUserProfile | userId: String | edit user profile button on user profile page is tapped |

# Example

When a user clicks on the user profile avatar at the post creator area, UIKit will open [User profile page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-Android-OpenSource/wiki/User-profile-page).

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-MX71pAG9T-gEF3fYgW3%2F-MX72wGgNwD-PAthRUbZ%2Fimage%20(31)%20(1).png?alt=media&token=96fb21a4-d41f-4eca-8160-471ceb04c051)

However, you can intercept the event and define your own logic.