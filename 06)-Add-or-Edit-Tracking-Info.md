***
# Purpose
- a) Displays tracking info by delivery Destination
- b) Provide Navigation Links to
  - Add a destination (delivery location)
  - add a donation box for the destination (selected in the previous step)
  - add a delivery photo
  - add/edit Notes
- c) Submit tracking info

# Data displayed on the screen
Tracking info for a destination, such as 
- Destination name
- Destination location
- Total boxes delivered (for the destination)
- Total photos (for the destination)
- Notes

---
# Query: Display tracking info (filter by destination location)
Provide a destination location, display below data
- Destination label
- Destination location (lat/long, name)
- total boxes
- total delivery photos 
  
---
# Add photos
Upload the delivery photo to a publicly accessible URL (e.g AWS S3 bucket) and save the URL.

# Mutation: Submit Box tracking info

Tracking info includes
- Time of delivery
- Destination label
- Destination location (lat/long)
- List of box ids (along with their box status, photos URLs, and optional notes)
- List of delivery photos (for the destination)
- Notes

---
# Screenshot
![Add Tracking info](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg7-addtrackinginfo.jpg?raw=true) 
