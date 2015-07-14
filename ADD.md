# Objective

SJA (acronym for Social Justice Articles) is an app that searches the internet for articles on social justice issues and displays them in a friendly user interface.

# Audience

Hopefully, SJA could be for everyone; however, the main target is social activists, who typically are in or right out of college.

# Experience

There are a few scenarios that a user might have to open this app. They would be the ones that open it. Maybe the user is waiting for a class to start, or a friend to show up for a meal, or are bored, then they could just open up the app and read a random article. 

The other way that the user would use this app is if they are looking to read about a certain social justice issue, which is when they can bring down the hamburger menu to find articles in the issue that they want.

They should feel social justice rage while using the app.

I hope this app kind of has the feel of StumbleUpon.

# Technical
## External Services

I will probably use the WebKit API and definitely use RSS to display the article.

## Screens

First Screen/Home: A random article is displayed. There are two tab bars, one on the top and one on the bottom. The top tool bar has a hamburger button, which pulls over a screen that has the favorite button and a button for each issue. The bottom bar has a favoriting option in the form of a star (left), sharing option (right), and a paper plane icon, which when pressed presents a new random article.

Article list: After the user picks an issue from the hamburger menu, this screen shows a list of articles. There is a top bar, with a back button to the home screen and the hamburger icon to get the menu. There is also a bottom bar that only has the paper airplane, which, when pressed, finds a random article in the issue topic.

Article: The article is displayed using a reader. There is a top bar with a back button (far left), favorite button (second left), share option (second right), and the hamburger icon (far right). The share button brings down a menu of apps that you can share the article to, Messages, Facebook, Mail, and Twitter.

Favorites: Presents a list of the issues that you have favorited articles in.

Favorited issue: Presents a list of favorited articles in that issue. If an article is swiped right, a share option pops up, and if pressed, the share menu from the article page pops down.

Favorited Article: Just like article page but with the star filled in.

##  View/View Controllers/Classes

Top Bar view controller - hamburger menu
   Top bar view controller for articles - favorite button (a star), share, hamburger menu

Share menu view controller - brings down menu of sharing options (message, mail, facebook, twitter)

Hamburger Menu view controller - favorite option, (divider), list of issue categories, (maybe) (divider) about page

Table View controller - list the articles

Random Article/Home View - display random article

List of Articles view - display list of articles in issue (also used for favorited after issue chosen)

Favorites view - display list of issues that articles have been favorited

## Data Models
RSS, Parse (maybe?)

# MVP Milestones
## Week 3
- Finish mock ups: 1 day
- Finish prototypes: 1 day
- Start app: rest of week

## Week 4
- Find sources for articles: a day 
- Set up auto layout screens for all pages: a day
- Add favorite selected button: a day
- Get hamburger screen working: a day
- Work on algorithm to find articles: a week

## Week 5
- Finish algorithm, incorporate into app: a few days
- Incorporate reader to present articles: 2 days
- Add share option: a day
- Test and edit: throughout week, hopefully

## Week 6
- Random button for main page: a day
- Random button for categories: a day
- Toolbar coloring: 1 day

## Week 7
- Add tutorial: 3 days
- Test and edit

## Week 8
- Test and Edit
- Finalize