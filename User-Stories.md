# Users

## Sign Up
* As a guest on the website, I want to be able to able to sign up through a sign-up form.
  * When I'm on the `/signup` page:
    * I would Like to enter my email, username, and a password on a neatly presented form.
    * I would like the website to log me in upon completion of the sign-up form.
      * So I know the creation of my account was successful, and so I can immediately access the site's functionality.

  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of any validations I have failed to pass, and repopulate the form with my valid entries (except my password).
      * So I can try again without needing to refill the form where my entries were valid.

## Log in
* As a registered and authorized user, I want to be able to log in to the site through a log-in form.
  * When I'm on the `/login` Page:
    * I would like to be able to enter my email and password on a neatly presented form.
    * I would like the site to log me in upon successful completion of the log-in form.
      * So I can seamlessly access the functionality of the website.

  * When I enter invalid data on the log-in form:
    * I would like the site to inform me of the validations I have failed, and to repopulate the form with my valid entries (except my password).
      * So I can try again without needing to refill the form where my entries were valid.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find button on both the `/signup` or `/login` pages. This button would allow me to visit the site as a guest without having to sign-up or log-in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button that logs me in and allows me to navigate the site as any other user would.
      * So that I can test the site's features and functionality without needing to enter credentials.

## Log out
* As a logged in user, I want to be able to easily log out through a button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing/home page.
      * So I can easily log out and keep my information secure.

# 1. Blogs
## Creating Blogs
* As a logged in user, I would like to have a clearly displayed button that will allow me to create a new blog.
  * When I'm logged in on any page of the site:
    * I can create a new blog with a title, profile picture and background image.
      * So I can share my interests in a creative and customizable way.

## Viewing Blogs
* As a logged out _or_ logged in user, I want to view blogs that I or other users have created.
  * When I'm on the `/blogs` page:
    * I can view any public blogs that I find interesting.
      * So I can find and interact with people who share similar interests as me.

## Updating Blogs
* As a logged in user, I want to be able to edit any of the blogs I have created by clicking a button on the desired blog.
  * When I'm on the `/blogs/:blogName` page:
    * I can click the "Edit" button to make changes to my blog.
      * So that when I make a mistake, I can easily fix it. If I also decide to change the aesthetic of my blog, it will be simple to change.

## Deleting Blogs
* As a logged in user, I want to be able to delete a blog that I own by clicking a button on the desired blog.
  * When I'm on the `/blogs/:blogName` page:
    * I can click "Delete" to permanently delete the blog I created.
      * So when I get canceled because of a really bad typo or other reasons... I can quickly remove the blog.

# 2. Posts
## Creating Posts
* As a logged in user, I want to be able to create a new post on my blog, _or_ on another users blog if I have permission.
  * When I'm on the `/blogs/:blogName` page:
    * I can click on "Create a post"
    * I can create a post that can include an image or just text.
      * So that I can share my thoughts or ideas with friends or like minded people.

## Viewing Posts 
* As a logged out _or_ logged in user, I want to be able to see my posts or other users posts on public blogs.
  * When I'm on the `/blogs` page:
    * I can view posts made by myself or any other user on public blogs.
      * So I can read and interact with posts made by friends or future friends.

## Updating Posts
* As a logged in user, I want to be able to edit my posts by clicking a button on the post I made.
  * When I'm on `/blogs` or the `/blogs/:blogName` pages:
    * I can click "Edit" and make changes on any post I have created.
      * So I can fix any errors or typos that I have made.

## Deleting Posts
* As a logged in user, I want to be able to delete any of my posts by clicking a button in the post I made.
  * When I'm on `/blogs` or the `/blogs/:blogName` pages:
    * I can click "Delete" to permanently delete a post I have made.
      * So that when I say the wrong thing OR post on the wrong blog, I can easily remove it.