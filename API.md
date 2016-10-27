# General API Notes

## Format of URL

    <base_url>/api/v1/<object>/<method>

## Authentication

In order to make trip requests, save personal POIs and other actions that require a user to be logged in a X-User-Email and X-User-Token must be passed along with the request as a header. 

Example: 

    --header "X-User-Email: dedwards@camsys.com" --header "X-User-Token: vEUuxxx5zH9Z1wgZQ7PU"

If these headers are not provided, then it is assumed that a guest users is making the request.


## Places & POIs

The Google Place format is used to represent all places.

Relevant section of the API document is here: [https://developers.google.com/places/webservice/details#PlaceDetailsResults](https://developers.google.com/places/webservice/details#PlaceDetailsResults)


# API Calls

## 1. Sign In

### Description

Establishes user identity for further interaction with the system.  

### URL
    
    POST /api/v1/sign_in 

### Request

**Include the following Parameters**	

* email 
* password

**Example**

    {
      "session": 
        {
          "email": "dedwards@camsys.com",
          "password": "welcome1"
        }
    }

### Results

**Success**

* email address _string_
* authentication_token _string_
* first_name _string_
* last_name _string_
* last_origin _Google Place_ The origin of the last trip planned by this traveler.  
* last_destination _Google Place_ The destination of the last trip planned for this traveler.  

Email address and an authentication token.  The Authentication token must be passed in all future API requests.

    {"email":"dedwards@camsys.com","authentication_token":"vEUuxxx5zH9Z1wgZQ7PU"}

**Failure**

An error message.

## 2. Sign Out

### Description 

Logout a user.  (Invalidate the authentication token.)

### URL

    POST api/v1/sign_out

### Request

**Include the following Parameters**	

* user_token

**Example**

    {"user_token":"dt8bjR77UV3sP1u7S6U-"}

### Results

**Success**

True

**Failure**

False

## 3. Points of Interest Search

### Description

Returns a list of named locations whose names match the supplied search term.  The semantics of the search (i.e. starts with, contains, wildcard, etc) are abstracted from the client.  Default max results limit is something sensible (10?).  If an authentication token is present in the request and includeUserPois = true, then search user’s POIs as well as global POIs, default is global only. 

### URL

    GET /api/v1/places/search

### Request

**Include the following Parameters in the url**	

* search_string _string_
* maxresults _int_
* includeUserPois _boolean_
* pageSize _int_
* resultsPerPage _int_

Note 1: Use a % sign for wildcards.  Otherwise an exact match will be required.  

Note 2: %25 is the URL code for the % sign.

**Example**

    http://oneclick-pa.herokuapp.com/api/v1/places/search?search_string=%25college%25

### Results

**Success**

* an _array_ of locations, with the name attribute containing the POI name, and scope indicating global or user-defined.
* resultsPerPage _int_
* page _int_
* recordcount _int_ (count of all records matching criteria)

## 4. Get Trip Purposes

### Description

Description: Retrieves a list of trip purposes in presentation order.  The server may silently filter the list based on the user identity.  ‘Selected’ flag is set to true for the purpose that the server has deemed to be most appropriate based on the destination parameter posted.

This service is needed for 1-Click/Ecolane integration in Pennsylvania. 

### URL

    POST /api/v1/trip_purposes/list 

### Request

There are two ways to request this.  

**As a logged-in user, no parameters are needed except for the user's login credentials**	

**As a guest user, pass the following parameter in the header**	

* geometry _google_place_ This location will be used to filter the list of trip purposes

### Results

Returns the follwoing: 

* trip_purposes _array_ Array of JSON trip purposes
* top_trip_purposes _array_ Array of 4 trip purposes that are most likely to be selected by the traveler.  All four of these trip purposes will also be present in the trip_purposes array.
* default_trip_purposes _string_ The String Id of the default trip purposes.  

Each Trip Purpose JSON object present in the trip_purposes and top_trip_purposes arrays contains the following information 
* name _string_ Display name of the trip purpose
* code _string_ Identifier of the trip purpose
* sort_order _int_ Indicates order that the purposes should be shown.  

**Example**

    {
       "top_trip_purposes": [
        {
          "name": "Medical Appointment",
          "code": "Medical",
          "sort_order": 1
        },
        {
          "name": "Grocery Shopping",
          "code": "Grocery",
          "sort_order": 2
        },
        {
          "name": "Dialysis",
          "code": "Dialysis",
          "sort_order": 3
        },    
        {
          "name": "Recreation",
          "code": "Recreation",
          "sort_order": 4
        }         
      ],
      "trip_purposes": [
        {
          "name": "Medical Appointment",
          "code": "Medical",
          "sort_order": 1
        },
        {
          "name": "Other",
          "code": "Other",
          "sort_order": 2
        },
        {
          "name": "Grocery Shopping",
          "code": "Grocery",
          "sort_order": 3
        },
        {
          "name": "Dialysis",
          "code": "Dialysis",
          "sort_order": 4
        }     
        {
          "name": "Senior Center",
          "code": "Senior",
          "sort_order": 5
        },
        {
          "name": "Recreation",
          "code": "Recreation",
          "sort_order": 6
        }         
      ],
      "default_trip_purpose": "Other"
    }

## 5. Plan (Get Itineraries)

### Description

Retrieves a list of itineraries in presentation order.  

### URL

    POST /api/v1/itineraries/plan

### Request

**Include the following Parameters**	

* trip_purpose _string_
* trip_token:_string_
* optimize _string_ can be ‘TIME’, ‘TRANSFERS’, or ‘WALKING’, Set to ‘TIME’ time to minimize total trip time.  Set to ‘TRANSFERS’ to minimize transfers, or set to ‘WALKING’ to minimize time spent walking.  If not included, ‘TIME’ is assumed.
* banned_routes _array_ Contains an array of JSON objects containing the route id (optional: The route_id is used to find the feed id.  If no route_id is specified, the first feed_id is assumed) and route short name for routes that are not allowed to be returned in the result, e.g., [{id: "1:8", short_name: "8"}].  The id and short_name for each route are returned from the Get Routes call.  Note: banned_routes is not a preference, it is a constraint. 
* preferred_routes _array_ Contains an array of JSON objects containing the route id (optional: The route_id is used to find the feed id.  If no route_id is specified, the first feed_id is assumed) and route short name for routes that are preferred, e.g., [{id: "1:8", short_name: "Route 8"}].  The id and short_name for each route are returned from the Get Routes call.  Note: preferred_routes is not a constraint.  Setting preferred_routes makes them more likely to appear in the result, but it is not mandatory.
* itinerary_requests _array of trip requests_ 
* segment_index _int_ (starting with 0)
* start_location _Google Place_
* end_location: _Google Place_
* trip_time _ISO8601 DateTime_
* departure_type _string_ (valid values are ‘arrive’, ‘depart’)
* max_walk_miles (optional) _float_ Maximum distance the traveler is willing to walk. 2 Miles is default.
* max bicycle_miles (optional) _float_ Maximum distance the traveler is willing to bike. 5 miles is default.
* max_walk_seconds (optional) _integer_ Maximum time the traveler is willing to walk. Infinity is default.
* walk_mph (optional) _float_ Traveler's walking speed in MPH (Used to calculate maximum distance when max_walk_seconds is specified.  Also sent to OpenTripPlanner to determine trip times. Default is 3MPH. For travelers with a walking speed set in their profiles, this parameter will overwrite that parameter for the given trip.
* num_itineraries (optional) _integer_ The maximum number of itineraries to be returned from OTP.  The default is 3.
* modes (optional) _array_ an array of strings for the modes that you want returned.  For example ['mode_transit', 'mode_taxi', 'mode_paratransit', 'mode_bicycle', 'mode_bicycle_transit']
* min_transit_time (optional) _integer_ The minimum number of seconds a transfer between two transit legs can be.
* max_transfer_time (optional) _integer_ The maximum number of seconds a transfer between two transit legs can be before giving preference to non-transfers.
* source_tag (optional) _string_ A string that can be used to tag a trip.  This is only used for reporting.  For instance, any trip planned from the customer-facing site can be tagged with 'internal', anything planned from the agent-facing site can be tagged with 'external'
  
Modes Accepted
 
* mode_transit = bus and rail
* mode_taxi = taxi
* mode_paratransit = shared ride / paratransit
* mode_bicycle = bicycle only
* mode_bicycle_transit = bike to transit and being bicycle onto the transit vehicle
* mode_walk = walk only
* mode_park_transit = Drive to a Park&Ride and then take transit

**Example**

    {
      "trip_purpose": trip_purpose_code,
      "trip_token": unique_trip_token (optional),
      "optimize": optimization_code (optional),
      "banned_routes": [{id: "1:8", short_name: "8"},  {short_name: "11"} ],
      "preferred_routes": [{id: "1:10", short_name: "10"}],
      "modes": ['mode_transit', 'mode_taxi', 'mode_paratransit', 'mode_bicycle', 'mode_bicycle_transit'],
      "source_tag": "external",
      "itinerary_request": [
        {
          "segment_index": 1,
          "start_location": location element as shown above,
          "end_location": location element as shown above,
          "trip_time”: "2015-03-25T19:30:00.000-04:00",
          "departure_type": "depart"
        },
        {
          "segment_index": 2,
          "start_location": location element as shown above,
          "end_location": location element as shown above,
          "trip_time": "2015-03-25T20:30:00.000-04:00",
          "departure_type": "depart"
        }
      ]
    }

### Results

Note: This is not a complete list of returned attributes, only the most pertinent ones.

* server_status _integer_ 200 if the itinerary contains a successful trip.  
* origin_in_callnride _boolean_ true if the origin of the trip is in a CallNRide area.
* origin_callnride _string_ If the origin is in a CallNRide area, this is the name of the CallNRide
* destination_in_callnride _boolean_ true if the destination of the trip is in a CallNRide area.
* destination_callnride _string_ If the destination is in a CallNRide area, this is the name of the CallNRide
* server_message _string_ In the event that the server_status is not 200, an error message will be sent here.
* trip_id _integer_
* trip_token _string_ Optionally, if specified on the call to create the trip.
* segment_index indicates which segment of the itinerary request the itinerary is related to.
* legs _array_ the individual trip legs.  E.g., 1) walk to the bus, 2) take bus #12, 3) walk to destination. Each leg is returned exactly as it is delivered by OpenTripPlanner.
* pre-booking questions {code, options, question} For bookable itineraries, defines additional questions that need to be answered by the traveler.
* trip_token _string_ (Optionally, one can be specified in the call)

Note: For realtime results delivered from OpenTripPlanner:

If realtime data is available for a given leg, the starTime and endTime attributes will reflect the estimated time and NOT the scheduled time.  The estimated delay for the start of leg can be found by subtracting the departureDelay from the startTime.  The departureDelay is the number of seconds that the bus is late departing the origin of the leg.

Note: Results from OTP are returned with three exceptions.

1) If the agencyId returned from OTP matches a fixed-route service_id in OTP-Trip-Manager, the service name for that leg will be replaced with the name of the service from OTP-Trip-Manager

2) A specialService boolean field is added to each leg.  If the route_type for a leg is listed in the Oneclick::Application.config.gtfs_special_route_types array, then that boolean is set to true.  In all other cases, that boolean is set to false. 

3) intermediate stops will contains realtime information in addition to scheduled time. Specifically the following 5 fields are returned.

              "realtimeArrival" (int)
              "realtimeDeparture" (int)
              "arrivalDelay" (int)
              "departureDelay" (int)
              "realtime" (boolean)

## 6. Book Itineraries

### Description

Book one or more itineraries

### URL

    POST /api/v1/itineraries/book

### Request

**Include the following Parameters in the request**	

* itinerary_id _int_
* assistant _boolean_ (optional) Are you traveling with a certified assistant?
* children _int_ (optional) How many children are traveling with you?
* companions _int_ (optional) How many companions are traveling with you?
* other_passengers _int_ (optional) How many other passengers are traveling with you?
* comments _string_ (optional) Leave comments for the driver.

**Example**

    {
      "booking_request": [
        {
          "itinerary_id": "3",
          "assistant": true,
          "children": 1,
          "companions": 1,
          "note": "Honk twice.",
        },
        {
          "itinerary_id": "4",
          "assistant": true,
          "other_passengers": 3,
          "note": "I'm in door #3.",
        }   
      ]
    }

### Results

* booking_results _array_ array of itinerary booking results

(each element in the booking_results array contains the following:)

* trip_id _int_ 
* itinerary_id _int_
* booked _boolean_ True: Trip booked, False: Trip failed to book
* confirmation_id _text_ Give this number to the traveler, this is their trip confirmation number.
* wait_start _ISO8601 datetime_ Start of estimated pickup window.
* wait_end _ISO8601 datetime_ End of estimated pickup window.
* arrival _ISO8601 datetime_ Estimated arrival time.
* message _string_ Used when the trip fails to book
* negotiated_duration _float_ Estimated total trip duration in minutes.

**Example**

    {
      "booking_results": [
        {
          "trip_id": "2",
          "itinerary_id": "1",
          "booked": true,
          "confirmation": "12345",
          "wait_start": "ISO8601 Time",
          "wait_end": "ISO8601 TIME",
          "arrival": "ISO8601 Time",
          "message": "Optional Message"
        },
        {
          "trip_id": "2",
          "itinerary_id": "2",
          "booked": true,
          "confirmation": “12346”, 
          "wait_start": "ISO8601 Time",
          "wait_end": "ISO8601 TIME",
          "arrival": "ISO8601 Time",
          "message": "Optional Message"
        }
      ]
    }

## 7. Cancel Booked Itineraries

### Description

Cancel 1 or more booked itineraries

### URL

    POST /api/v1/itineraries/cancel

### Request

**Include the following Parameters in the url**	

* bookingcancellation_request _array_ of itinerary ids or booking_confirmations
* itinerary_id _int_ points to the id of a trip booked through 1-Click
* booking_confirmation _string_ the booking confirmation of a trip that was not necessarily booked through 1-Click.

**Example**

    {
      "bookingcancellation_request": [
        {
          "itinerary_id": "3"
        },
        {
          "itinerary_id": "4"
        } ,
        {
          "booking_confirmation": "3423424"
        }
      ]
    }

### Results

* cancellation_results _array_ Array of results for each requested cancellation
* trip_id _int_
* itinerary_id _int_
* success _boolean_
* confirmation_id _text_ This is the same as the booking confirmation.

## 8. Select Itineraries

### Description

Save itineraries to My Trips

### URL

    POST /api/v1/itineraries/select

### Request

**Include the following Parameters in the request**	

* select_itineraries _array_ Array of itineraries to be selected

**Example**

    {
      "select_itineraries": [
        {
          itinerary_id:"1"
        },
        {
          itinerary_id:"4"
        }
      ]
    }

### Results

**Success**

200

**Failure**

Error Message

## 9. Email Trips

### Description

Send trip emails to the traveler.

NOTE:  To email an itinerary with a map, a map image must be generated for that itinerary.  To see if a map as been created for an itinerary, check [25. Itinerary Map Image Status](#25-itinerary-map-image-status).  If a map has not been created, you can create one by [24. Create Map For Trip Itineraries](#24-create-map-for-trip-itineraries).  

### URL

    POST /api/v1/itineraries/email

### Request

**Include the following Parameters in the request**	

* email_itineraries _array_ Array of trips to email each contains email address and trip id.
* email_address _string_ email address
* trip_id _int_ 

**Example**

    {
      "trip_link": "http://url-to-list-trip.camsys-apps.com/#/trip/",
      "email_itineraries": [
        {
          "from_address": "sender@camsys.com",
          "subject": "email_subject",
          "email_address": "user@camsys.com",
          "itineraries": [
            {
              "trip_id":"1"
            }
          ]
        }
      ]
    }

**Example with Itineraries Specified (Denver Trip Planner)**

    {
      "trip_link": "http://rtd-qa.camsys-apps.com/#/plan/",
      "email_itineraries": [
        {
          "from_address": "user@camsys.com",
          "subject": "test2",
          "email_address": "lcaraballo@camsys.com",
          "trip_id": 38,
          "itinerary_ids": [96]
        }
      ]
    }

### Results

**Success**

200

**Failure**

Error Message

## 10. Trip Status From Token

### Description

Return the status of a Trip.

### URL

    GET api/v1/trips/status_from_token

### Request

**Include the following Parameters in the request**	

* trip_token _string_ 

**Example**

   GET api/v1/trips/status_from_token?trip_token=1234

### Results

* trip_token _string_
* trip_id _int_
* code _string_ Status of the trip

    Codes
    * BOOKED Trip is booked
    * PLANNED Trip has been saved but not booked (only used for non-bookable trips)
    * STARTED Trip started but neither booked or planned/saved

* description _string_ Expanded version of the status

**Example**
    
    {
      "trip_status_report": {
        "trip_token": "abc123",
        "trip_id": 2,
        "code": STARTED,
        "description": "Trip is started but not planned."
      }
    }

## 11. Trip Status From ID

### Description

Return the status of a Trip.

### URL

    GET api/v1/trips/<id>/status

### Request

**Include the following Parameters in the request**	

* id _int_ Internal Trip Id

**Example**

   GET api/v1/trips/3/status

### Results

* trip_token _string_
* trip_id _int_
* code _string_ Status of the trip

    Codes
    * BOOKED Trip is booked
    * PLANNED Trip has been saved but not booked (only used for non-bookable trips)
    * STARTED Trip started but neither booked or planned/saved

* description _string_ Expanded version of the status

**Example**
    
    {
      "trip_status_report": {
        "trip_token": "abc123",
        "trip_id": 2,
        "code": STARTED,
        "description": "Trip is started but not planned."
      }
    }

## 12. Trip Details From Token

### Description

Return the status of a Trip.

### URL

    GET api/v1/trips/status_from_token

### Request

**Include the following Parameters in the request**	

* trip_token _string_ 

**Example**

    GET api/v1/trips/details_from_token?trip_token=1234

### Results

* trip_token _string_
* trip_id _int_
* code _string_ Status of the trip

    Codes
    * BOOKED Trip is booked
    * PLANNED Trip has been saved but not booked (only used for non-bookable trips)
    * STARTED Trip started but neither booked or planned/saved

* description _string_ Expanded version of the status
* trip _trip object_ a full trip object including 

## 13. Trip Details From ID

### Description

Return the status of a Trip.

### URL

    GET api/v1/trips/<id>/details

### Request

**Include the following Parameters in the request**	

* id _int_ Internal Trip Id

**Example**

    GET api/v1/trips/3/details

### Results

* trip_token _string_
* trip_id _int_
* code _string_ Status of the trip

    Codes
    * BOOKED Trip is booked
    * PLANNED Trip has been saved but not booked (only used for non-bookable trips)
    * STARTED Trip started but neither booked or planned/saved

* description _string_ Expanded version of the status
* trip _trip object_ a full trip object including 

## 14. Get Characteristics 

### Description

Get a list of the global characteristics questions.

### URL

    GET api/v1/characteristics/list

### Request

**Example**

    GET http://oneclick-pa.herokuapp.com/api/v1/characteristics/list

### Results

* characteristics_questions _array_ an array of characteristics questions and potential answers
* text _string_ Question Text
* code _string_ Unique code for this question
* type _string_ What type of question is this? Bool, Date, or Integer

**Example**

    {
      "characteristics_questions":
        [
          {
            "text":"Do you have a permanent or temporary disability?",
            "code":"disabled",
            "type":"bool"
          },
          {
            "text":"Are you eligible for ADA paratransit?",
            "code":"ada_eligible",
            "type":"bool"
          }
        ]
     }

## 15. Get Accommodations

### Description

Get a list of the global accommodations questions.

### URL

    GET api/v1/accommodations/list

### Request

**Example**

    GET http://oneclick-pa.herokuapp.com/api/v1/accommodations/list

### Results

* accommodations_questions _array_ an array of characteristics questions and potential answers
* text _string_ Question Text
* code _string_ Unique code for this question
* type _string_ What type of question is this? Bool, Date, or Integer

**Example**

    {
      "accommodations_questions":
        [
          {
            "text":"Do you need a vehicle that has space for a folding wheelchair?",
            "code":"folding_wheelchair",
            "type":"bool"
          },
          {
            "text":"Do you need assistance entering the vehicle?",
            "code":"requires_assistance",
            "type":"bool"
          }
        ]
     }

## 16. Point Within Coverage Area

### Description

Does a given point (lat,lng) reside within the global coverage area.

### URL

    POST /api/v1/places/within_area

### Request

**Include the following Parameters in the request**	

* geometry _Google Place_ 

### Results

**True**

The point lies within the global boundary.

**False**

The point lies outside the global boundary.

## 17. Get the Global Boundary

### Description

Retrieve the global boundary for the system.

### URL

    GET /api/v1/places/boundary

### Request

**Example**

    GET http://oneclick-rtd-qa.herokuapp.com/api/v1/places/boundary

### Results

* _GeoJSON_ representation of the global bounary

**Example**
   
    {
      "type":"MultiPolygon",
      "coordinates":
        [[[[-105.02646235099996,39.52183578300003],[-105.02673495599998,39.52182518700005], etc. . .
    }

## 18. Get a List of Paratransit Service Ids

### Description

Returns a list of all paratransit services. ["paratransit", "volunteer", "nemt", "tap", "dial_a_ride"]. Used mostly for getting a list county names in Pennsylvania.  

### URL

    GET api/v1/services/ids

### Request

**Example**

    GET http://oneclick-pa-qa.herokuapp.com/api/v1/services/ids

### Results

* service_ids _array_ An array of service ids

**Example**
   
    {"service_ids":["lebanon","dauphin","cambria","york","northumberland","franklin"]}

## 19. Get a List of Humanized Paratransit Service Ids

### Description

The same as #18, but the names are humanized e.g., los_angeles would become Los Angeles. Used mostly for getting a list county names in Pennsylvania.

### URL

    GET api/v1/services/ids_humanized

### Request

**Example**

    GET http://oneclick-pa-qa.herokuapp.com/api/v1/services/ids_humanized

### Results

* service_ids _array_ An array of service ids

**Example**
   
    {"service_ids":["Lebanon","Dauphin","Cambria","York","Northumberland","Franklin"]}

## 20. Get Traveler Profile

### Description

Get Traveler profile of the currently logged in user. It's currently customized for FindMyRidePA.  Should be generalized.

### URL

    GET api/v1/users/profile

### Request

**Example**

    GET http://oneclick-pa-qa.herokuapp.com/api/v1/users/profile

### Results

* first_name _string_
* last_name _string_
* email _string_
* walking_speed _string_ [slow = 2mph, average = 3mph, fast = 4mph]
* walking_distance _float_ Maximum distance the traveler is willing to walk on a trip (miles).
* ecolane_id _string_ Ecolane Id of this traveler

**Example**

    {"first_name":"George", "last_name":"Burdell", "email":"GeorgePBurdell@example.com", "walking_speed":"average", "walking_distance":2.0, "ecolane_id":12345}

## 21. Update Traveler Profile

### Description

Update Traveler profile of the currently logged in user. It's currently customized for FindMyRidePA.  Should be generalized.

### URL

    POST api/v1/users/update

### Request

**Include the following Parameters in the request**	

* attributes _json_ Contains the following attributes to be updated
* first_name _string_
* last_name _string_
* email _string_ 
* walking_speed _string_ [slow = 2mph, average = 3mph, fast = 4mph]
* walking_distance _float_ Maximum miles a person is willing to walk.

**Example**

    {
      attributes: 
      {
        email: "dedwards@camsys.com", 
        walking_speed: "average", 
        walking_distance: "2.5"
      }
    }


### Results

* result _boolean_ Did the update complete successfully? 
* message _string_

## 22. Get Future Trips

### Description

Get all the upcoming trips for a traveler.

### URL

    GET api/v1/trips/future_trips

### Request

**Include the following Parameters in the request**	

No parameters should be included, the user is assumed to be the logged in user.

### Results

A trip array will be returned.

Each trip will contain one or two itineraries.

Each itinerary will contain the following

* mode _string _
* booking_confirmation _string_ (optional)
* system _string_ The system the trip was booked with (optional)
* customer_id _string_ (optional)
* status _string_ (optional)
* negotiated_pu_time _iso8601 time_
* negotiated_do_time _iso8601 time_
* fare _float_ (optional)
* assistant _boolean_ is their an assistant booked with this trip? (optional)
* children _int_ how many children are traveling (optional)
* companions _int_ how many additional companions are traveling (optional)
* origin _Google Place_
* destination _Google Place_
* duration _float_ duration of trips in seconds
* walk_time _float_ total walk time of trip in seconds
* transit_time _float_ total time spent traveling in a vehicle in seconds
* wait_time _float_ total time spent waiting in seconds
* walk_distance _float_ total distance walked in meters
* transfers _int_ total number of transfers
* json_legs _hash_ hash of all leg details (walking directions, transit directions, shapes, etc.) from OpenTripPlanner. 

 
## 23. Get Past Trips

### Description

Get past trips for a traveler. This only checks trips that occurred in the past year.  Passing a date will only retrieve orders between 1 year ago and that date.  Passing a max_results=N will limit the results to the N most recent trips planned within the date range.

### URL

    GET api/v1/trips/past_trips

### Request

**Include the following Parameters in the request**	

* max_results _int_ (optional) the maximum number of trips to return.  The default is 10
* end_time _iso8601 time_ (optional) only show trips that occur before this time

### Results

A trip array will be returned.

Each trip will contain one or two itineraries.

Each itinerary will contain the following

* mode _string _
* booking_confirmation _string_ (optional)
* system _string_ The system the trip was booked with (optional)
* customer_id _string_ (optional)
* status _string_ (optional)
* negotiated_pu_time _iso8601 time_
* negotiated_do_time _iso8601 time_
* fare _float_ (optional)
* assistant _boolean_ is their an assistant booked with this trip? (optional)
* children _int_ how many children are traveling (optional)
* companions _int_ how many additional companions are traveling (optional)
* origin _Google Place_
* destination _Google Place_
* duration _float_ duration of trips in seconds
* walk_time _float_ total walk time of trip in seconds
* transit_time _float_ total time spent traveling in a vehicle in seconds
* wait_time _float_ total time spent waiting in seconds
* walk_distance _float_ total distance walked in meters
* transfers _int_ total number of transfers
* json_legs _hash_ hash of all leg details (walking directions, transit directions, shapes, etc.) from OpenTripPlanner.

## 24. Create Map For Trip Itineraries

### Description

Generate images of each itinerary map for the specified trip

### URL

    POST /api/v1/itineraries/request_create_maps

### Request

**Include the following Parameters in the request**	
* trip_id _int_
OR
* itinerary_ids _array_ of integers

**Trip Id Example**
    
    { "trip_id": 100}

**Itinerary Ids Example**

    { "itinerary_ids": [100]}

### Results

**Success**

200

**Failure**

Error Message

## 25. Itinerary Map Image Status

### Description

Checks to see if a rendered map image is available for the specified itineraries

### URL

    POST /api/v1/itineraries/map_status

### Request

**Include the following Parameters in the request**	
* id _int_  Comma separated list of itineraries 

**Example**

    { "id": [100]}

### Results

**Success**

    {
	  "itineraries": [{
		  "id": 100,
		  "has_map": true,
		  "url": "/uploads/itinerary/map_image/100/itinerary_map20160614-4212-1xc3gc1.png"
	  }]
    }

**Failure**

Error Message

## 26. Get Routes

### Description

Get a list of all the routes from OpenTripPlanner.  This call returns exactly what OTP returns when you call index/routes.

### URL

    GET /api/v1/places/routes

### Request

No parameters are passed with the request.

**Example**

[http://oneclick-rtd-dev.camsys-apps.com/api/v1/places/routes](http://oneclick-rtd-dev.camsys-apps.com/api/v1/places/routes)

### Results

The result is a routes object that contains an array of route data. 

Each element in the array contains the following:

* id _string_ Route id
* shortName _string_ Route short name
* longName _string_ Route long name
* mode _string_ Mode of the route (e.g., BUS, SUBWAY, etc.)
* color _string_ Hex representation of the route color
* agencyName _string_ Name of the agency operating the route

## 27. Synonyms

### Description

Get a list of shorthands to use in the autocomplete.  For example, use 'contdiv' as a shorthand for 'Continental Divide'.

### URL

    GET /api/v1/places/synonyms

### Request

No parameters are passed with the request.

**Example**

[http://oneclick-rtd-dev.camsys-apps.com/api/v1/places/synonyms](http://oneclick-rtd-dev.camsys-apps.com/api/v1/places/synonyms)

### Results

The result is a json of shorthands and long names.

**Example** 

    {"contdiv": "Continental Divide", "FOOT":"FOOTHILLS","GARR":"GARRISON","GRWDPL":"GREENWOOD PLAZA BLVD","GRWDPLZ":"GREENWOOD PLAZA BLVD","HAMP":"HAMPDEN","HIMA":"HIMALAYA","HIRNCH":"HIGHLANDS RANCH","INDP":"INDEPENDENCE","INV":"INVERNESS","JOSE":"JOSEPHINE","KENC":"KEN CARYL","KY":"KENTUCKY","LA":"LOUISIANA","LAF":"LAFAYETTE","LAW":"LAWRENCE","LEON":"LEON A WURL","LTN":"LITTLETON","MISS":"MISSISSIPPI","MLK":"MARTIN LUTHER KING","NW":"NORTHWEST","ORC":"ORCHARD","PENN":"PENNSYLVANIA","PHEASRN":"PHEASANT RUN PKWY","PICA":"PICADILLY","PTMC":"POTOMAC","SANGRE":"SANGRE DE CRISTO","SBDR":"SOUTH BOULDER","SMHILL":"SMOKYHILL","STPL":"SAINT PAUL","TENN":"TENNESSEE","TM":"TABLE MESA","TWNTM":"TWENTYMILE","UNIV":"UNIVERSITY","VA":"VIRGINIA","VIAP":"VIAAPPIA","WADS":"WADSWORTH","WASH":"WASHINGTON","XAN":"XANADU","YF":"YOUNGFIELD","YOSE":"YOSEMITE"}

## 28. Blacklisted Places

### Description

Get a list of Google Place ids that are never to be used in autocomplete.

### URL

    GET /api/v1/places/blacklist

### Request

No parameters are passed with the request.

**Example**

[http://oneclick-rtd-dev.camsys-apps.com/api/v1/places/blacklist](http://oneclick-rtd-dev.camsys-apps.com/api/v1/places/blacklist)

### Results

The result is a json of shorthands and long names.

**Example** 

    ["ChIJ_0T_mCp_bIcRapy1NbQ7WEk","ChIJ5cqyBe9nbIcRh31xfGKPJFA","ChIJh0QHfu9nbIcRRMQb_dt1PrU","ChIJtcqwu_FnbIcRFeGEU0z6Ub4"]

