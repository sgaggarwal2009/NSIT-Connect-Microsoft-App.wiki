### Welcome to NSIT CONNECT APP Wiki

# NSIT Connect APP

NSIT Connect app repository aims to develop an android application for the students of  NSIT(Netaji Subhas Institute ofTechnology) college. It provides students with important college related announcements, professors' directory, college landmarks, timetable etc.

+ **[Getting Started](#getting-started)**
+ **[Privacy Policy](#privacy-policy)**
+ **[Features](#features)**

## Getting Started

This repository is developed on Visual Studio Community 2015.

## Privacy Policy
Our privacy policy will help you understand what information we use in NSIT Connect and what choices you have.

When we talk about “NSIT Connect,” “we,” “our,” or “us” in this policy, we are referring to Netaji Subhas Institute of Technology, the College which provides the Services. When we talk about the “Services” in this policy, we are referring to our online workplace productivity tools and platform. Our Services are currently available for use via a web browser or applications specific to your desktop or mobile device .

### 1. Official Facebook Page Of NSIT Connect
The Facebook graph API (<https://developers.facebook.com/docs/graph-api/using-graph-api/v2.4>) is used to fetch the posts of various Facebook pages.The format of using graph API is :https://graph.facebook.com/_page_id_/feed?access_token=_access_token_
In home page, the posts are fetched from NSITOnline facebook page(<https://www.facebook.com/nsitonline>) with page id : 109315262061
In a similar way, the posts are fetched from other facebook pages of various societies for "My Feed" Section.
These two sections provide information regarding College Notifications. 

### 2.College Video 
This API is used to fetch all the YouTube videos of the channel : Junoon - The Photography Club Of NSIT
https://www.googleapis.com/youtube/v3/playlistItems?part=snippet&playlistId=_play_id_&key=_key_
These Videos are Carefully selected by the official Photography Club Of NSIT and doesn't contain any immoral content.

### 3.Professor Contacts
List of professors along with their departments and contact details as given on the official Website Of [NSIT](http://www.nsit.ac.in/division/ece/faculty/).


### 4. Locations (Google Maps API)
This API is used to get the locations of all the landmarks of college, hangout places near the college and to get the driving and walking time from user's current location to the destination.
<https://developers.google.com/maps/documentation/android/>

### 5.HackerRank api
This api is used to fetch all the running and upcoming coding contests.
https://www.hackerrank.com/calendar/feed.json
 
No Specific Personal Information is Provided , If Users Feel Uncomfortable with any content they can mail us at sgaggarwal2009@gmail.com , Actions will be taken as soon as Possible.
For Further Information Refer To [NSIT Connect](https://github.com/Swati4star/NSIT-Connect)

<br> </br>
Google Play Link <br> </br>
<a href="https://play.google.com/store/apps/details?id=nsit.app.com.nsitapp"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/images/generic/en-play-badge.png" height=50px/></a> 



## Features

The app provides following features -
* Home Page :  includes important college related announcements.
* My Feed : includes various updates, posts, and announcements of the college societies.
* Video : Videos of various college events and fests.
* Professors : list of professors along with their departments and contact details
* Locations : contains various landmarks of colleges, and show their locations on the map and compute estimated time to reach to those places.
