***
# Purpose
- a) Displays tracking info for a destination
- b) Provide Navigation Links to
  - Add a destination (delivery location)
  - add a donation box for the destination (selected in the previous step)
  - add a delivery photo
  - add/edit Notes

# Data displayed on the screen
Tracking info for a destination, such as 
- destination name
- destination location
- total boxes delivered (for the destination)
- total photos (for the destination)
- Notes

---
# Query: Display tracking info (filter by destination location)

---
# Add photos
Upload delivery photo to a publicly accessible URL (e.g AWS S3 bucket)

# Mutation: Submit Box tracking info

Tracking info includes
- time of delivery
- a destination location
- a box id 
- list of delivery photos urls (for the box id/destination)
- notes

---
# Screenshot
![Add Tracking info](https://github.com/helpaidafrica/HelpAidAfrica_App/blob/master/screenshots/Figma/pg7-addtrackinginfo.jpg?raw=true) 
