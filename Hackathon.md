Welcome to the Product Hunt Hackathon!

This wiki should become one of your main resources of information you might need.


# The official Product Hunt API 

![:kitty:](http://weave-app.s3.amazonaws.com/tags/logos/000/042/612/original/glasshole-kitty-small.png?1407713073)

The Product Hunt API is a "as simple as possible" restful API. We embed objects if they contextually make sense to be sent together.

You will find examples of requests and responses in the [API Docs](https://api.producthunt.com/v1/docs). 

#### Usecase:

Pretty much everything. It's ideal for deep integrations into product hunt's platform.

#### We only officially support this official API

Please understand that we cannot make promises the short or long-term reliability of third party apis. We added their own support links to all of them.

#### Links

* Docs: https://api.producthunt.com/v1/docs
* Issues: http://github.com/producthunt/producthunt-api/issues


# Alternate APIs 

## Pusher's Realtime API

![pusher](http://techmeetups.com/wp-content/uploads/2012/07/Pusher-logo.jpg)

Our friends at [Pusher](http://pusher.com) build an awesome Product Hunt channel you can subscribe to using their SDKs. You can then bind to new events - eg new posts - and then simply interact with them.

#### Usecase:

To show new content automatically in your frontend (eg an extension or a widget). Btw technically they still pull new updates from our site every few minutes. 

#### Links

* Docs: http://pusher.com/tutorials/product-hunt
* Issues: https://github.com/pusher/pusher-realtime-producthunt

## Zapier's API Triggers

![zapier](http://blog.madmimi.com/files/2014/01/zapier-logo.png)

Zapier offers an awesome trigger for product hunt. We use it to drive our awesome [slack integration](http://cl.ly/image/180q3i1O3G36/Image%202014-10-22%20at%202.49.52%20pm.png) 

#### Usecase

* Post to twitter/slack/facebook/blog when a new posts get submitted.
* Start a cronjob when new post gets submitted
* Create a new ticket in your startup-lead-gen CRM of your investor

#### Links

* Infos: https://zapier.com/zapbook/product-hunt/

## CSV Export 

![csv](http://codeatomic.com/wp-content/uploads/2013/05/CSV-Export-Import-Logo.jpg)

There is no point to spend two days scraping our API if you want data for calculations. Let's speed up things. Here is all our data. Go get it

#### Usecase

* Data-science
* Warming up your local database for your hack to be able to show already content
* Implement missing API features through an own server locally
* Machine Learning
* Using excel but calling it data science

#### Links

* Export: TBA


### FYI: No write access via the APIs

Please understand that no API will provide write access for applications unless they are whitelisted. Please **do not expect** this whitelisting to happen during the time of the Hackathon. Please adjust your product ideas accordingly if needed.


