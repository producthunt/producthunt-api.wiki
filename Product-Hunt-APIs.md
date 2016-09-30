# The official Product Hunt API 

![:kitty:](http://i.imgur.com/dtAr7wC.png)

The Product Hunt API is an "as simple as possible" RESTful API. We embed objects if they contextually make sense to be sent together.

You will find examples of requests and responses in the [API Docs](https://api.producthunt.com/v1/docs). 

#### Use case:

Just about anything! It's ideal for deep integrations into Product Hunt's platform. While we can promise to support this API even after the Hackathon, Partner integrations might disappear at any time without warning.

#### We only officially support this official API

Please understand that we cannot make promises the short or long-term reliability of third party APIs. We added their own support links to all of them.

#### Links

* Docs: https://api.producthunt.com/v1/docs
* Issues: http://github.com/producthunt/producthunt-api/issues

***


# Alternate APIs 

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

* Export: *Outdated & Removed*
* Ping [@andreasklinger](http://twitter.com/andreasklinger) and [@producthunt](http://twitter.com/producthunt) for a new version

***

## Algolia Search API

![Algolia](http://media.marketwire.com/attachments/201410/280279_Algolia_logo_bg-white.jpg)

You might have seen our awesome realtime search on www.producthunt.com. This is done w/ www.algolia.com. 

Together with them we decided to release a special API Key to request the same DB directly from your tool.

Use these API Keys:

```
APPLICATION ID: 0H4SMABBSG
SEARCH-ONLY API KEY: 9670d2d619b9d07859448d7628eea5f3
INDEX NAME: Post_production
```

Sample call:
```
HttpGet:
https://0h4smabbsg-dsn.algolia.net/1/indexes/Post_production?query=whatsapp

headers:
X-Algolia-API-Key : 9670d2d619b9d07859448d7628eea5f3
X-Algolia-Application-Id : 0H4SMABBSG
```

#### Usecases

* Blazing fast search for users, posts, taglines
* eg in an extension, app or anywhere you come up with

#### Note

If you want to simply search for existing product submission of a specific url i would recommend you to use the [official API](https://api.producthunt.com/v1/docs) . eg via `/v1/posts?search[url]=http://www.awesome.io`

This is a better way to find reliably the correct post submission for an url.
 
#### Links

* Docs: https://www.algolia.com/doc
* Support: https://www.algolia.com/support

***


## Pusher's Realtime API

![pusher](http://techmeetups.com/wp-content/uploads/2012/07/Pusher-logo.jpg)

Our friends at [Pusher](http://pusher.com) build an awesome Product Hunt channel you can subscribe to using their SDKs. You can then bind to new events - eg new posts - and then simply interact with them.

#### Usecase:

To show new content automatically in your frontend (eg an extension or a widget). Btw technically they still pull new updates from our site every few minutes. So it's not real-realtime but at least you don't have to worry about polling or sending information to the browser.

#### Links

* Docs: http://pusher.com/tutorials/product-hunt
* Issues: https://github.com/pusher/pusher-realtime-producthunt

***

## Zapier's API Triggers

![zapier](http://blog.madmimi.com/files/2014/01/zapier-logo.png)

Zapier offers an awesome trigger for product hunt. We use it to drive our awesome [slack integration](http://cl.ly/image/180q3i1O3G36/Image%202014-10-22%20at%202.49.52%20pm.png) 

#### Usecase

* Post to twitter/slack/facebook/blog when a new posts get submitted.
* Start a cronjob when new post gets submitted
* Create a new ticket in your startup-lead-gen CRM of your investor

#### Links

* Infos: https://zapier.com/zapbook/product-hunt/

***

## FYI: *No* write access via the APIs

Please understand that no API will provide write access for applications unless they are whitelisted. Please **do not expect** this whitelisting to happen during the time of the Hackathon. Please adjust your product ideas accordingly if needed.