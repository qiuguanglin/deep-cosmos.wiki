## Introduction Of The Project
Imagine you're in the 22nd century, where humans are able to utilize the public transportation tools to the universe, conducting out-of-space traveling on the planets in the solar system. The website is currently hosted on my cloud at http://120.77.17.197

Like what we're doing today using Apps/Websites to check the routes and buy tickets for train, bus, plane, ferry etc, in the 22nd century you are doing the similar things, only out from the earth.

So the website is to provide tools for searching routes to any of the planets by space shuttles. Also the "imaginary" company has promotions or what you call the "on-sale" products in which the customers can buy tickets or plans in an inexpensive price.

##  Three Projects Are Included
1. deep-cosmos, is the front-end, constructed using React, Webpack helps it easier for developments and packing
2. deep-cosmos-sevice, is the backend, constructed using Node and Express
3. deep-cosmos-shell, is a HTTP server for hosting the page, constructed using Node and Express

## Backend And Frontend
RESTFul APIs, CORS applied, CSURF protected

## Persist Layer
1. Redis, is for storing the Session Token after user has logged in
2. SQLite, is for storing user information such as name and password
3. JSON, is for static data such as Graph(for route search) configuration

## Routs And Public Transportations
Now let's begin to assume that we are in the future of 22nd century.
There are 9 planets(and their orbiting stars) in our solar system, the costs of commuting between them as graph below:
![](https://github.com/qiuguanglin/company-cv/blob/master/planet-routes.png)

### For example, if I would like to travel from the Earth to Mars, the search result gives me the shortest plan as: 
**Earth -> Venus -> Mars**

The public transportations is as the graph below:
![](https://github.com/qiuguanglin/company-cv/blob/master/flights.png)

### Same concept, if I want to travel from Earth to Neptune, the search engine gives me the plan as:
**Earth -> Venus -> Mars by A**
, and then make the transfer of C to Mimas as:
**Mars -> Jupiter -> Saturn -> Mimas**
 ,and then again transfer from Mimas to our destination on D:
**Mimas -> Neptune**
