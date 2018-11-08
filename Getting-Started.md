OpenTransit's API uses GraphQL. Read more about GraphQL here: http://graphql.org/

What can I access?

You can access the locations of all Muni (San Francisco), TTC (Toronto), and Marin Transit (Marin County) vehicles during any time interval (December 2017 - now).
How big can the time interval be?

We don't have any set limit, and we also don't have any pagination or streaming set up. If it times out in our database (over 10 seconds), then the response will be empty. For San Francisco, time intervals of up to a few hours will succeed, and will return tens of thousands of vehicles.
How granular can I be?

Currently you can set the transit agency and routes. We plan on adding requesting by vehicle ID and a geofence soon.
Can I get speed and reliability data?

Stay tuned!
Try out a query here: https://bit.ly/2Os81Qv

[October 17, 2018] Try out a query with PointReliability (https://github.com/trynmaps/orion/wiki/%5BArchived%5D-Point-Reliability) and with only one route requested here: https://bit.ly/2QZK5Ro

It returns all Muni buses running on the 14, 14R, and 49 routes between 4pm and 6pm (PST) on March 28, 2018.

You can learn more about our GraphQL types and schema by clicking on Docs at the top-right of the page.