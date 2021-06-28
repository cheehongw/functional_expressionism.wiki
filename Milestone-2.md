**Team functional expressionism - Nguyen Quang Vinh & Wong Chee Hong**

# Background

TinFood is envisioned to be a platform where visitors can easily find detailed information about NUS food stalls. While NUS Office of Campus Amenities (NUS OCA) has a [page dedicated to listing all the food and beverage locations in NUS](https://uci.nus.edu.sg/oca/retail-dining/food-and-beverages/), we find the information provided to be lacking and leaves more to be desired. For example, the page does not list the food stall available at certain locations and does not carry the menu of said stalls.

As such, TinFood aims to provide detailed information about each F&B stall in NUS, including information about the menu and pricing, which hopefully will be a better alternative to the one provided by NUS OCA. 

### ⚠️ Project difficulties ⚠️

In Milestone 2, we had originally planned to implement many features, but we either failed to realise them, or had to reconsider the feasibility of these features. [We elaborate further on the difficulties faced in this section here.](#)

# Prototype

The website's layout is currently designed for mobile use only, so do view the site in mobile.

The prototype of the website can be found at:
> https://functional-expressionism.vercel.app/

## Walkthrough of Web App

Here we provide a walkthrough of the web app, and the purpose of each feature. 
You can just explore the prototype, but come back here if you have questions.

### Landing page
There is no need for visitors to login to use our website, although there are extended features we intend to implement for logged in users.
Visitors can choose between the two features available.

### Stall Information
This feature remains the core of our website. It provides the information visitors want when they visit the website.

1. **Locations Listing page**
    * List of locations in NUS

2. **Stall Listing page (⚠️ Unimplemented)**
    * List of stalls at a particular location
    * Clicking on the stall will bring up a floating preview card of the stall
		* preview card shows stall information such as opening hours, price range, halal info etc.
		* click again to enter menu listing page

3. **Stall-front page (⚠️ Unimplemented)**

   * Landing page associated with the stall 
	    * Display Ratings, comments and description of the stall
	    * Scroll down to view menu of the stall

### Dish suggestion

This page aims to serve suggestions to the user when they have no idea what to each. It offers a Tinder-like layout for users to choose among a set of options presented to them.

1. **A "I am feeling lucky page" - recommend the dish for the user. Users can:**
	* Swipe right/ Click on the right arrow to move to the next recommendation.
	* Swipe left/ Click on the left arrow to move back to the previous recommendation.
	* _Double tap/click to confirm their choice._

### Login/Signup page

Clicking on the login button on the header bar will direct users to a login/signup page. 

Here, users can sign up with their own username and password or with their gmail account.

### User Dashboard

The profile page for a logged in user. A user can control their account from this page. _Other users can also view the profile of this user._

1. **Control account credentials**
   * Change profile pic/ display name/ password
   * Delete account

2. **User interactions(⚠️ unimplemented)**
   * Shows stall visit history
   * Show comments and reviews made by user in timeline 
