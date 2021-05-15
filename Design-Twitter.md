# What is Twitter
Twitter is an online social networking service where users post and read short 140-character messages called "tweets." Registered users can post and read tweets, but those who are not registered can only read them. Users access Twitter through their website interface, SMS, or mobile app.

# Scenario

## Requirements and Goals of the System
We will be designing a simpler version of Twitter with the following requirements:

**Functional Requirements**

* Users should be able to post new tweets.
* A user should be able to follow other users.
* Users should be able to mark tweets as favorites.
* The service should be able to create and display a user’s timeline consisting of top tweets from all the people the user follows.
* Tweets can contain photos and videos.

**Non-functional Requirements**

* Our service needs to be highly available.
* The acceptable latency of the system is 200ms for timeline generation.
* Consistency can take a hit (in the interest of availability); if a user doesn’t see a tweet for a while, it should be fine.

**Extended Requirements**

* Searching for tweets.
* Replying to a tweet.
* Trending topics – current hot topics/searches.
* Tagging other users.
* Tweet Notification.
* Who to follow? Suggestions?
* Moments.

## Capacity Estimation and Constraints

Let’s assume we have one billion total users with 200 million daily active users (DAU). Also assume we have 100 million new tweets every day and on average each user follows 200 people.

**How many favorites per day?**

If on average, each user favorites five tweets per day we will have:

**200M users * 5 favorites => 1B favorites**

**How many total tweet views will our system generate?**

Let’s assume on average a user visits their timeline two times a day and visits five other people’s pages. On each page if a user sees 20 tweets, then our system will generate 28B/day total tweet-views:

**200M DAU * ((2 + 5) * 20 tweets) => 28B/day**

**Storage Estimates**

Let’s say each tweet has 140 characters and we need two bytes to store a character without compression. Let’s assume we need 30 bytes to store metadata with each tweet (like ID, timestamp, user ID, etc.). Total storage we would need:

**100M * (280 + 30) bytes => 30GB/day**

What would our storage needs be for five years? How much storage we would need for users’ data, follows, favorites? We will leave this for the exercise.

Not all tweets will have media, let’s assume that on average every fifth tweet has a photo and every tenth has a video. Let’s also assume on average a photo is 200KB and a video is 2MB. This will lead us to have 24TB of new media every day.

**(100M/5 photos * 200KB) + (100M/10 videos * 2MB) ~= 24TB/day**

**Bandwidth Estimates**

Since total ingress is 24TB per day, this would translate into 290MB/sec.

Remember that we have 28B tweet views per day. We must show the photo of every tweet (if it has a photo), but let’s assume that the users watch every 3rd video they see in their timeline. So, total egress will be:

**(28B * 280 bytes) / 86400s of text => 93MB/s**

**+ (28B/5 * 200KB ) / 86400s of photos => 13GB/S**

**+ (28B/10/3 * 2MB ) / 86400s of Videos => 22GB/s**

**Total ~= 35GB/s**

# Service

## System APIs

## High-Level System Design

We need a system that can efficiently store all the new tweets, 100M/86400s => 1150 tweets per second, and read 28B/86400s => 325K tweets per second. It is clear from the requirements that this will be a read-heavy system.

At a high level, we need multiple application servers to serve all these requests with load balancers in front of them for traffic distributions. On the backend, we need an efficient database that can store all the new tweets and can support a huge number of reads. We also need some file storage to store photos and videos.

Although our expected daily write load is 100 million and read load is 28 billion tweets. This means on average our system will receive around 1160 new tweets and 325K read requests per second. This traffic will be distributed unevenly throughout the day, though, at peak time we should expect at least a few thousand write requests and around 1M read requests per second. We should keep this in mind while designing the architecture of our system.

# Storage

## Database Schema

## Data Size Estimation

# Scale