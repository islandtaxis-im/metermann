# Sponsor banner for the other Meter Mann apps

`sponsor.html` is the small rotating sponsor banner used in the weather, flights and taximeter apps.
It shows every live Meter Mann advert from the shared advert system, plus Island Taxis.
`weather.html`, `flights.html` and `taximeter.html` are the app pages with the banner in, as put live on 31 December 2026.

To keep the banner when an app is updated: keep the `<a class="mmad" id="mmad" ...>` line where it is, and the sponsor banner block just before the app's own script.
