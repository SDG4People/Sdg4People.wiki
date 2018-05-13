## Stakeholders
* People/Communities
* NGOs - Working for Communities or working directly with Government  
* Government - Government agency representing Government's response team

## Personas & Actions
**People/Community Can**:
* Sign up via email
* Browse nearby issues without requiring to log in
* Can make a report  
  * Report has a title
  * Report has a description
  * Report has an associated Goal number
  * Report has picture(s)
  * Report has impact level (Community, City, State/Province)
  * Report has status (Open, Collaborating, Resolved)
    * ONLY OWNER of the report can change status to Resolved
  * Report can be voted up
  * Report can be shared via social media (later iterations)
* Add comments/pictures to other's reports (optional)
* Watch/Subscribe to self or other's reports, so can be notified if NGO or Government works on it

**NGOs Can:**
* Can subscribe to a region/country of interest to get notification of new issues
* Can search for issues by country, filtered down to:
  * Goal Type (Number)
    * Goal Status
  * Issue impact level (defaults at all level)
  * Goal description and title (should be searchable)
  * Can see those goals/issues listed on map with markers identifying the goal types
* Can change the status of issue/report to "Collaborating" -- but nothing else.
* Can attach a report to an issue with:
  * Brief description on nature of collaboration with local or government to address the issue
  * Link to external resources i.e studies (pdf), video links, etc.
* Can download the aggregate report in either csv or json that contains:
  * Title + (Id)
  * Issue Type (Goal Number)
  * Impact Level (Community, City, State_Province, Region, National)
  * Issue Status (Open, Collaborating, Resolved)
  * Date of initial collaboration status change by Government or NGOs to the issue
  * Issue created date
  * (Optionally) location  

**Government Able To:**
* Subscribe to get new report notification in their country
* Search for issues within their country by:
  * By Goal Type
  * By impact level
  * By location such as city, province/state (future iteration, this might be too hard to break down)
* See Goal clusters in map of their country -- each goal identified by their SDG goal symbols
* Change status of report to "Collaborating" -- nothing else
* Download report for their country containing the same information that NGOs can obtain

***

## Mobile and Web
* The user should be able to do everything through their mobile app. The user does not need to use the web application. 
* Government & NGO should be able to do everything from the web application, specifically searching, visualization and reporting. 

## Authentication
* Should be done using e-mail because report notification can be sent to the e-mail 
* Can optionally use Facebook - if Facebook is allowed in the country
* Can optionally use Gmail - if Gmail is allowed in the country

# Example Report
```json
{
  "id": "1",
  "title": "short title",
  "description": "longer description of the problem affecting community can be multiple lines and formatted with new lines",
  "impact_level": "community", //enumerated options [community,city,state,region,national]
  "goal": "7 - Affordable Clean Energy",
  "status": "open", // {Open, Collaborating, Resolved}
  "external_link": "https://www.youtube.com/watch?v=qegUIkizH5w",
  "timestamp": 152621684000,
  "reporter": "Super_Reporter",
  "location": {
    "country": "United States",
    "state_province": "North Carolina",
    "city_town": "Durham",
    "district": null,
    "village": null,
    "app_geo_data_lat": 36.0200850, //only if user give permission to gather geodata
    "app_geo_data_long": -78.93840460, //only if user give permission to gather geodata
    "user_input_location": "Duke Forest, 800 White Pine Dr, Durham, NC 27705"
  },
  "attached_images": [
    "uri_link1",
    "uri_link2",
    "uri_link3",
    "uri_link4"
  ]
}```