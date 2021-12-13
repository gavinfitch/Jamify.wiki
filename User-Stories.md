# User Stories

## Sign Up
* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
	* When I'm on the '/register' page:
		* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
		* I would like the website to log me in upon successful completion of the sign-up form.
			* So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
	* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
		* So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
	* When I'm on the `/login` page:
		* I would like to be able to enter my email and password on a clearly laid out form.
		* I would like the website to log me in upon successful completion of the log-in form.
			* So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
	* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
		* So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
	* When I'm on either the `/signup` or `/login` pages:
		* I can click on a Demo User button to log me in and allow me access as a normal user.
			* So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
	* While on any page of the site:
		* I can log out of my account and be redirected to a page displaying recent questions.
			* So that I can easily log out to keep my information secure.

# Posts

## Post Posts
* As a logged in user, I want to be able to post new Posts.
	* When I'm on the `/new_image` page:
		* I can post a new Image and add a caption to the Image.
			* So that I can share Posts with any Users.

## Viewing Posts
* As a logged in or logged out user, I want to be able to view a selection of the most recent Posts.
	* When I'm on the `/posts` page:
		* I can view all Posts posted by Users.
			* So that I can view and interact with the Posts that were posted by other users.
* As a logged out user, I want to be able to view a specific Image and its associated Comments and Likes.
	* When I'm on the `/posts/:id` page:
		* I can view the content Image, as well as the associated Comments and Likes.
		* So that I can view the Image and Comments/Likes.
		
* As a logged in user, I want to be able to view a specific Image and its associated Comments and Likes.
	* When I'm on the `/posts/:id` page:
		* I can view the content of the Image, as well as the associated Posts and Likes.
			* So that I can view and interact with the Image by adding my own Comments or Liking an Image.

## Updating Posts
* As a logged in user, I want to be able to edit my Posts by clicking an Edit button associated with the Image anywhere that Image appears.
	* When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
		* I can click "Edit" to make permanent changes to captions on Posts that I have posted.
			* So that I can fix any errors I make in my caption.

## Deleting Posts
* As a logged in user, I want to be able to delete my Posts by clicking a Delete button associated with the Image anywhere that Image appears.
	* When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
		* I can click "Delete" to permanently delete an Image I have posted.
			* So that when I realize I shouldn't have publicly said something, I can easily remove it.
			
# Comments

## Create Comments

* As a logged in user, I want to be able to post new Comments on Posts.
	* When I'm on the `/posts/:id` page:
		* I can write and submit a new Comment.
			* So that I can post a Comment on a specific Image.

## Viewing Comments

* As a logged out user, I want to be able to view a specific Image and its associated Comments.
	* When I'm on the `/posts/:id` page:
		* I can view the Image, as well as the associated Comments.
			* So that I can read the Comments from other users.
* As a logged in user, I want to be able to view a specific Image and its associated Comments.
	* When I'm on the `/posts/:id` page:
		* I can view the content of the Image, as well as the associated Comments.
			* So that I can read the Comments from other users, and add my own Comment.

## Updating Comments
* As a logged in user, I want to be able to edit my Comments by clicking an Edit button associated with the Comment.
	* When I'm on the `/posts/:id` or `/users/:id/posts` pages:
		* I can click "Edit" to make permanent changes to the Comment I have posted.
			* So that I can fix any errors I make in my Comments.

## Deleting Comments
* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comment.
	* When I'm on the `/posts/:id` or `/users/:id/posts` pages:
		* I can click "Delete" to permanently delete a Comment I have posted.
			* So that when I realize I shouldn't have publicly said something, I can easily remove it.
# Likes

## Create Likes
* As a logged in user, I want to be able to submit a Like on an Image.
	* When I'm on the `/posts/:id` page:
		* I can click a "Like" button to Like a certain Image.
			* So that I can show a User that I Like their Image.

## Deleting/Updating Likes
* As a logged in user, I want to be able to delete my Likes by clicking the Like button associated with the Image that I have previously Liked.
	* When I'm on the `/posts/:id` page:
		* I can click "Like" again to permanently delete/update a Like previously submitted.
			* So that when I realize I shouldn't have publicly Liked something, I can easily remove it.

# Following

## View Follows
* As a logged in user, I want to be able to view other Users that I am Following and their Posts.
	* When I'm on the `/users/:id` page:
		* I can see a list of other Users that I am Following.
			* So that I can see all the Users that I am Following, and a feed of their Posts.

## Create a Follow (Follow a User)
* As a logged in user, I want to be able to Follow a User to stay up-to-date with them and the Posts they post.
	* I can click a "Follow" button to Follow a certain User.
		* So that I can show a User that I am Following them, and see a feed of their Posts.

## Delete a Follow
* As a logged in user, I want to be able to un-Follow a User to stop seeing Posts they post.
	* I can click a "Follow" button again to un-Follow a certain User that I am currently Following.