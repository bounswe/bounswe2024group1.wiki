# Requirements

## Glossary
* User: Anybody who uses the system through the web or mobile interfaces.
* Registered User: Users who have registered to the system or logged in through Google and whose authentication tokens have not expired.
* Guest: Users who aren't Registered Users.
* Diet: A grouping of food that is related to a special eating routine.
* Dish: A specific food preparation with cooking finished, and ready to eat, or be served. (Q746549) / (Q2095)
* Cuisine: A characteristic style of cooking practices and traditions. (Q1778821)
* Food Type: The categorization of food based on certain characteristics, ingredients, or preparation methods. Instances include, but are not limited to: Salads, desserts, pastas, and drinks. (Q19861951)
* Recipe: A user-created page that contains a list of ingredients, a list of steps, and optionally some photos.
* Dish Page: A curated page that shows Wikidata information about a dish and the recipes that are linked to that dish.
* Profile: A page that shows a Registered User’s recipes, and information and allows others to follow them.
* Rating: A decimal number associated with a dish having 1 decimal place, calculated as the average of Users’ ratings.
* Trending: Recipes shown in a reverse rating order filtered by a minimum of 10 ratings.
* Platform: The operating system of the device that the User accesses the System through.



##  1. Functional Requirements

###  1.1. User Registration and Authentication

####  1.1.1. Registration

#####  1.1.1.1. Guests shall be able to register with a username, email, password, name, surname, and country (required).

1.1.1.1.1. The username must be unique in the system.

1.1.1.1.2. The email must be unique in the system.

1.1.1.1.3. The password must have at least 8 characters, one lowercase letter, one uppercase letter, and one digit.

1.1.1.1.4. E-mail, password, and username may consist of at most 25 characters.

####  1.1.2. E-Mail Verification

#####  1.1.2.1. Upon registration, a verification link will be sent to the user’s given email.

#####  1.1.2.2. Upon clicking the link, the user’s email address will be verified in the system and they will become signed in.

#####  1.1.2.3. The user will not be able to sign in before they verify their email through the aforementioned method.

#####  1.1.2.4. The user will be shown a prompt that they can use to resend the verification email upon trying to sign in before verification.

####  1.1.3. Personal Information

#####  1.1.3.1. Users shall be able to add a short Bio of at most 200 characters, specify their gender (male, female, or neither), and add the labels for the Diet(s) they are following.

####  1.1.4. Sign In

#####  1.1.4.1. Users shall be able to log in with email and password.

#####  1.1.4.2. A user shall be blocked out of their account if they fail to enter their password correctly five times, and the account shall remain blocked until Password Recovery steps are completed.

####  1.1.5. Password Recovery

#####  1.1.5.1. A user shall be sent a link via e-mail when they click on the recover password button and type in their email address.

#####  1.1.5.2. The link shall redirect them to the password reset page and allow them to reset their password.

###  1.2. Profile Page

####  1.2.1. Registered Users shall have a personalized Profile Page.

####  1.2.2. Registered Users shall be able to upload profile pictures.

####  1.2.3. Registered Users shall be able to edit their profile picture and the personal information on their profile page.

####  1.2.4. The Profile Page shall show the followers that the User has.

####  1.2.5. The Profile Page shall show the follower count of the User.

####  1.2.6. The Profile Page shall show the Users that the Profile owner follows.

####  1.2.7. Profile Pages of Registered Users shall be visible to every other User.

####  1.2.8. The Profile Page shall show the number of recipes that the User created.

####  1.2.9. The Profile Page shall show the Recipes that the User has created.

###  1.3. User Interaction

####  1.3.1. Follow

#####  1.3.1.1. Registered Users shall be able to follow other Registered Users through the Profile of the other User.

#####  1.3.1.2. Registered Users shall be able to follow Cuisines and Diets.

####  1.3.2. Pages

#####  1.3.2.1. Users shall be able to view Dish Pages and Cuisine Pages and the listed recipes in them.

####  1.3.3. Search

#####  1.3.3.1. Users shall be able to search for Profiles.

#####  1.3.3.2. Users shall be able to search for Dishes using keywords with semantic search.

####  1.3.4. Bookmark

#####  1.3.4.1. Registered Users shall be able to bookmark Recipes.

#####  1.3.4.2. Registered Users shall be able to view their bookmarks.

####  1.3.5. Blocking

#####  1.3.5.1. Registered Users shall be able to block other Registered Users.

###  1.4. Search

####  1.4.1. Users shall be able to search for Profiles or Dishes.

####  1.4.2. Users shall be able to choose the type of search they want to perform (Profile/Dish).

####  1.4.3. Dish Search

#####  1.4.3.1. Users shall be able to search by keywords that the system does a semantic search for.

#####  1.4.3.2. Users shall see popular recipes for Dishes in the search results.

#####  1.4.3.3. Users shall see information about the Dishes in the search results.

#####  1.4.3.4. Users shall be able to further filter by Cuisine, Diet, or Food Type (e.g., baked, fried) when searching for Dishes

####  1.4.4. Profile Search

#####  1.4.4.1. Users shall be able to search for other users by the following criteria:

1.4.4.1.1. Username

1.4.4.1.2. First name

1.4.4.1.3. Last name

#####  1.4.4.2. The search results shall include the following information for each user:

1.4.4.2.1. Username

1.4.4.2.2. Profile picture

1.4.4.2.3. Number of followers

1.4.4.2.4. Number of recipes published

1.4.4.2.5. Average rating of recipes

1.4.4.2.6. User's biographical information

###  1.5. Feed

####  1.5.1. The Feed shall be shown to a Registered User upon login.

####  1.5.2. Registered Users shall be able to choose between two sections of the Feed: Following, or Trending.

####  1.5.3. In the Trending section, Registered Users shall be able to view Trending Recipes.

####  1.5.4. In the Following section, Registered Users shall be able to view Recipes from the Cuisines, Diets, and Profiles they follow in the Feed in reverse chronological order.

####  1.5.5. Registered Users shall be able to go to the Recipes page from the Feed.

####  1.5.6. Registered Users shall be able to rate Recipes from the Feed.

####  1.5.7. Registered Users shall be able to favorite Recipes from the Feed.

####  1.5.8. Registered Users shall be able to filter the Recipes in their Feed by food type.

###  1.6. Dish Page

####  1.6.1. Users shall be able to view “Trending” recipes for a Dish.

####  1.6.2. Users shall be able to view “Recent” recipes for a Dish.

#####  1.6.2.1. Recent is defined as reverse chronological order.

####  1.6.3. Users shall be able to see which Cuisine a Dish belongs to.

####  1.6.4. Users shall be able to view information about the Dish such as;

#####  1.6.4.1. its description in Wikidata,

#####  1.6.4.2. a link to its Wikipedia page if it exists,

####  1.6.5. Users shall be able to view an image associated with the dish.

####  1.6.6. Users shall be able to create a new Recipe linked to the Dish from the Dish Page

###  1.7. Cuisine Page

####  1.7.1. Users shall be able to view “Trending” recipes for the dishes belonging to a Cuisine.

####  1.7.2. Users shall be able to view “Recent” recipes for the dishes belonging to a Cuisine.

####  1.7.3. Users shall be able to view information about the Cuisine such as;

#####  1.7.3.1. its description in Wikidata,

#####  1.7.3.2. a link to its Wikipedia page if it exists

####  1.7.4. Users shall be able to list all dishes associated with a cuisine.

###  1.8. Recipe Page

####  1.8.1. Creation

#####  1.8.1.1. Registered Users shall be able to create Recipes with:

1.8.1.1.1. a name

1.8.1.1.2. list of instructions

1.8.1.1.3. list of ingredients

1.8.1.1.4. (optional) photos

1.8.1.1.5. time required

1.8.1.1.6. serving size

1.8.1.1.7. (optional) allergens

#####  1.8.1.2. Registered Users shall be able to link a Dish with their Recipe.

####  1.8.2. Deletion

#####  1.8.2.1. Registered Users shall be able to delete their Recipes.

####  1.8.3. Interaction

#####  1.8.3.1. Registered Users shall be able to rate recipes.

1.8.3.1.1. Registered Users shall rate recipes an integer in the range 1-5.

1.8.3.1.2. Users shall see the Rating of a recipe.

#####  1.8.3.2. Registered Users shall be able to comment on other Recipes.

#####  1.8.3.3. Users shall be able to share a Recipe through the Platform’s Share feature.

##  2. System Requirements

###  2.1. Wikidata API

####  2.1.1. The system shall periodically pull data from the Wikidata API to create Dish Pages for all Q746549 instances.

####  2.1.2. The system shall periodically pull data from the WIkidata API to create Cuisine Pages for all Q1778821 instances.

#####  2.1.2.1. A linked data search will be done to link Dishes with their Cuisines.

####  2.1.3. The system shall pull photos from the Wikimedia API for Dishes and Cuisines.

###  2.2. Search

####  2.2.1. The System shall search for the keyword given by the user in food ingredients through Wikidata and will return results that contain the food ingredients that are returned by the previous query.

####  2.2.2. The System shall search for the keyword given by the user in locations through Wikidata, by first querying for the keyword as a label, then querying for all entities that are the subject of a P2341 (indigenous to), P495 (country of origin) with those locations.

###  2.3. Communication

####  2.3.1. Comments

#####  2.3.1.1. Registered Users shall be able to add comments for a Recipe.

#####  2.3.1.2. Registered Users shall be able to upvote a comment.

#####  2.3.1.3. The comments for a Recipe shall be located at the bottom of the Recipe Page.

#####  2.3.1.4. The comments for a Recipe shall be sorted in descending order from the most upvoted to the least.

##  3. Non-Functional Requirements

###  3.1. Security

####  3.1.1. The system shall enforce that the e-mail address used in Registration is unique and valid, as it will be used to activate the account.

####  3.1.2. The system shall enforce that passwords have at least 8 characters, one lowercase letter, one uppercase letter, and one digit.

####  3.1.3. The system shall use the bcrypt algorithm to store hashes of the inputted passwords.

####  3.1.4. The system shall enforce SSL encryption.

####  3.1.5. Password fields shall hide the password as it’s typed in.

#####  3.1.5.1. The user may choose to make the password visible.

####  3.1.6. The database used by the system shall be in a private VPC that restricts access from the public internet.

###  3.2. Compatibility

####  3.2.1. The platform shall be accessed via an Android application or web interface that supports all browser versions listed in the “defaults” Browserlist Query.

####  3.2.2. The platform language shall be English.

####  3.2.3. The platform shall support UTF-8 character encoding.

###  3.3. Versioning

####  3.3.1. The system shall use Semantic Versioning internally to track major, minor, and patch changes.

###  3.4. Accessibility

####  3.4.1. The platform shall provide aria labels for all buttons.

###  3.5. Performance and Reliability

####  3.5.1. The platform shall support at least 200 Registered Users being online simultaneously.

####  3.5.2. The platform shall support at least 1000 Users actively using it at the same time.

####  3.5.3. Any page shall take at most 3 seconds to load, regardless of how many photos are present.

####  3.5.4. The platform shall have at least 99% uptime, i.e. up to 14 minutes of downtime is acceptable in a day.

####  3.5.5. The system shall back up the database in 24-hour intervals.

###  3.6. Legal and Ethical Issues

####  3.6.1. Any usage of personal information shall comply with GDPR and KVKK.

####  3.6.2. Users must agree to “Terms of Use” and “Privacy Policy” to complete the sign-up.


