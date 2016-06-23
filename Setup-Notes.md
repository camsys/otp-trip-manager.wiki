# Configuring Cron Jobs

## Cron Job to Read in Landmarks and Stops

rake oneclick:load_new_landmarks_and_stops

This task should be set to run once per hour.  Each hour the list of landmarks will be examined and the list of stops from OpenTripPlanner will be examined.  If either of those lists has been updated, the contents of those lists will replace the list of landmarks and stops within OTP Trip Manager.

If a new landmarks or stop file is found, a success or error email will be sent to all emails listed in the comma seperated string Oneclick::Application.config.support_emails.  

### Landmarks

This task will look here, Oneclick::Application.config.landmarks_file, for a landmarks file.  

The file should be a CSV.  A sample is pasted below:

    Landmark_Id,Name,Location,City,Zip,X,Y,Public,Category,Synonym,CallnRide,PID,ParentName,Longitude,Latitude
    1,Main Street Library,100 Main Street,Denver,80219,3133667.28,1671292.47,YES,5,ABRAHAM LINCOLN HS,,0,,-105.0251258,39.67553687

Only the following columns are recorded:
* 1 Name
* 2 Location (Street Address)
* 3 City
* 4 Zip
* 8 Category
* 13 Longitude
* 14 Latitude

In addition to these attributes, OTP-TM will query the Google Places API and find the Google Place Id for each of these Landmarks.  

### GTFS Stops

Stops are pulled from the OpenTripPlanner instance.

Oneclick::Application.config.open_trip_planner

Each stop listed in OTP includes a Name and a Lat,Lng.  Each stop is reverse geocoded so that the address and Google Place ID is also be stored.






