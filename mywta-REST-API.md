# mywta REST API

## Overview
As a courtesy, a REST API is available for developers that would like to use the trail data that was scraped from the WTA website. The API is read-only, therefore it is only available via the GET http method. The results are returned as a JSON array of objects with each object representing a different trail.

## Endpoints
There are 2 endpoints available for GET requests:
1. https://mywta.glitch.me/api/v1/getHikes
2. https://mywta.glitch.me/api/v1/getHikesWithLocation

### getHikes
getHikes is a non-geolocation endpoint for retrieving hike data. There are no parameter requirements for this endpoint - sending a blank request will retrieve all trails. You can use parameters to filter the returned data. For more info about the available request parameters, see the Request Parameters section below.

### getHikesWithLocation
getHikesWithLocation is a geolocation-based endpoint for retrieving hike data. It allows developers to retrieve trails within a certain range in miles of a location. **There are 3 required parameters** and an error will be returned if they are not included. These parameters are:

* userLat - a value that will be converted to a floating point number (ideally a latitude coordinate)
* userLng - a value that will be converted to a floating point number (ideally a longitude coordinate)
* distance - a value that will be converted to a a floating point number, representing the range in miles that the hikes need to be in

There are no other parameter requirements for this endpoint - beyond the 3 required parameters, sending a blank request will retrieve all trails within the determined range of the location provided. You can use parameters to filter the returned data. For more info about the available request parameters, see the Request Parameters section below.

## Request Parameters 
The following parameters can be set in the request to filter and narrow trail results:


### Range Parameters
Range parameter values will be converted to a floating point number.

* lengthMin - represents the min length in miles of hikes returned
* lengthMax - represents the max length in miles of hikes returned
* elevationMin - represents the min elevation in feet of hikes returned
* elevationMax - represents the max elevation in feet of hikes returned
* elevationGainMax - represents the min elevation gain in feet of hikes returned
* elevationGainMin - represents the max elevation gain in feet of hikes returned
* minRating - represents the minimum rating of hikes returned

### Region Parameters
Region parameter values will be converted to boolean values. Region paramters with a false value will be omitted from the search results. There is no need to set a true value as all regions that are not set to false will be included in the results.

* centralCascades
* easternWashington
* issaquahAlps
* mountRainierArea
* northCascades
* olympicPeninsula
* pugetSoundIslands
* snoqualmieRegion
* southCascades
* centralWashington
* southwestWashington

### Pass Requirement Parameters
Pass parameter values will be converted to boolean values. Pass parameters with a false value will be omitted from the search results. There is no need to set a true value as all passes that are not set to false will be included in the results

* discoverPass
* nationalParkPass
* northwestForestPass
* oregonStateParksDayUse
* snoParksPermit

### Feature Requirement Parameters
Feature parameter values will be converted to boolean values. If a feature is set to true, only trails that include that feature will be returned in the results. If multiple features are set, the trails will have to include all of them in order to be returned.

* coast
* rivers
* lakes
* waterfalls
* oldGrowth
* fallFoliage
* mountainViews
* summits
* wildlife
* ridgesPasses
* establishedCampsites
* kidFriendly
* dogFriendly