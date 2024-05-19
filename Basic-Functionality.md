# Basic Functionality of Semantic Cuisines

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/9abaea91-56cc-4838-9f5a-d330d1ee1fd8)

Semantic Cuisines is a semantic cuisine exploration and recipe sharing platform. Users of the application are able to search for dishes using cuisines, types, ingredients and the countries of a dish. We have a simple UI.

Our application supports Guest and Registered Users. Guests are able to browse dishes, recipes and Registered User's profiles. Registered Users are able to bookmark recipes, see who bookmarked recipes, rate recipes, comment on recipes, upvote existing comments, follow other users, create new recipes for any dish, copy links to recipes to share a recipe and delete their own recipes if needed.

## Guest functionality

Guests have access to the Explore feed which show recent recipes shared by users registered on the platform.

Going into a recipe's page will show the recipe's author, its average rating, its linked dish, country, allergens, serving size, cook time, description, steps, ingredients, and the comments made by other users

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/0d5d6d2f-5422-4901-aa33-f707ca1f7591)
![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/15f15652-ff49-4ae1-8c51-657e87d893ed)

### Searching for dishes

A guest user can also search for dishes in certain cuisines by filtering by cuisine and food type. 

Important Note: The search filter has to be confirmed before it's applied. Please make sure to press the `Confirm` button to make sure that your filter applies. You can check if your filter is applied by looking at the color of the filter icon: Red means applied filters exist, white means that there are no filters.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/5c892d38-6f5c-4ae2-ba26-dde135f8c266)
![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/43a768f9-eccb-4249-bcd4-4e9674e94333)

### Dish page

A guest can see dishes in the search results and look at the recipes for a dish by going into that dish's page.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/fdd39c09-4aa6-4ea9-859f-7f93d61c790c)

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/5b7e3831-b5e4-4e32-9c8a-0006d1006ac3)

### Profile page

A guest can see other user's profile pages and also view the recipes that they've published (by clicking on the profile icon/name in the recipe page).

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/937468fe-4d1b-4b58-8cc8-7f59600482b8)

Note that the `Follow` button redirects to the login page if the user is not logged in.

## User functionality

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/c04f6955-0e6e-4576-b459-c1b128645d75)

First, we log in using the login button on the top right and the login page that pops up.

### Following feed
After, we are redirected to the home page, where we now have access to the following feed which shows recipes from the users we follow.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/214e73d7-3434-40cf-8a2e-712c7f0544a9)
![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/3d009423-96c7-4273-ae9b-cf203d128b33)

### Recipe interaction

Registered users are able to create recipes, bookmark recipes, see bookmarkers, rate recipes, comment on recipes, upvote comments, and delete their own recipe.

All of these functionalities appear after a user has logged in.

The delete button on the top right will delete a recipe directly without confirmation.

The bookmark button on the top right will bookmark a recipe.

The stars will rate a recipe when clicked on, they also show the to-be rating when hovered.

The `See bookmarkers` button opens a modal where all the bookmarkers of a recipe is shown.

The dish link can be used to go to the dish page that the recipe is linked to.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/6f0bce09-b0f0-4c31-bb34-43764ed828d8)
![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/d25fe813-1a5b-4237-8aa9-4f8c7ac661e2)

#### Additional info

Bookmarking a recipe can also be done through the recipe card.

### Bookmarks

In the profile dropdown on the top right, a user can access their profile, bookmarks and can log out if needed.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/3d8a6323-cd69-426f-abef-407f40e114e1)

The bookmarks page accessed from this panel lists all the recipes that are bookmarked by the user.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/d737a8ff-f04e-4c07-97f8-026d3cf15e30)

### Recipe creation

A user can create a recipe using two ways:

1. Through the dish page.
2. Through their profile page.

If the user goes to a dish page, they'll see a + icon that will allow them to create a recipe that's *linked to* that dish.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/f3e987ab-9d0f-4dc2-87ef-8d1a165e0646)
![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/971cba5c-247d-4388-9e5d-5f6489787d68)
![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/f746c12f-539f-4e18-95cb-015b6b0be486)


After creation, they'll be redirected to the Recipe Page.

Second way is to use the profile, where they can click on the + icon in their profile to create a recipe that is *not linked to* any dish. This recipe is only accessible through the feed or that user's profile.

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/0d2e4fec-b3f0-4723-89bf-e71374ac8a77)


#### User interaction

A user is able to follow other users, comment on their recipes and upvote comments written by other users.

Following can be done through the profile of another user, which was shown in the Guest section of this guide. Or it can be done through the bookmarkers list available on any recipe (accessed through the see bookmarkers button):

![image](https://github.com/bounswe/bounswe2024group1/assets/13402668/32dd6048-ae24-49a0-b114-9824a1453c40)



