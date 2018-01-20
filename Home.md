Welcome to the roadmap to the Colonial Members' site. This site is constructed from a collection of Django REST API's for a backend, and a React frontend. This will serve as a guide for onboarding future members of the Colonial Development team.

## Frontend

1. assets/js/Pages- This is where the bulk of the app logic lives. It is divided into the different pages or modules that are served on the app. Currently:
* Announcements
* Events
* Members
* Menus
2. assets/js/Statics- constants live here. Any time you want to use a magic number or specific string it should live here.
3. assets/js/Components - Things that could have come from a library should live here. There is only one function here right now, but if you ever find yourself writing the same javascript twice somewhere, it should probably live here.

## Backend