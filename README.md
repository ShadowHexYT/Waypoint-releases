# Waypoint

Travel with a day-by-day itinerary, then look back at the places you visited. Waypoint keeps plans and a private photo journal on your device. You can connect a Waypoint server later to plan with friends.

## Install

On Windows x64, open **Apps > Waypoint** in FrozenKingdom or OneStop. You can also download the setup executable from the [latest Windows release](https://github.com/ShadowHexYT/Waypoint-releases/releases/latest). Run the installer and open Waypoint from Start. There is no iPhone download in this release.

**Settings > Check for updates** checks for newer versions. The Windows app verifies updates with Waypoint’s public signing key.

## Get started

**Quick setup** appears once on each device, including when you update from an earlier version. Enter a name, home airport, currency, and distance unit if you like. **Show me around** saves your choices and highlights the controls. **Skip setup** leaves your current defaults alone. You can reopen setup or replay the tour from **Getting started**.

On Windows, **My trips** opens first. Choose **Open itinerary** to return to your selected trip, pick another trip from the list, or use **Plan a trip** or **Join a trip**. The checklist tracks your first trip, stop, and visit. Once complete, it stays available under **Getting started**.

- **Itinerary**, **Calendar**, **Discover**, and **Travel Mode** are always in the sidebar.
- **Trip tools** holds **Flights & stays**, **Trip budget**, **Trip organizer**, and **Travelers**.
- **Memories** holds **My journal**, **Places visited**, and **Scrapbook**.

## Try Las Vegas

Open **My trips**, choose the Vegas simulator, and select **Start the simulator**. Begin at 12:40 PM on Saturday, March 13, 2027. In **Travel Mode**, choose **I’m here** to record a test visit, then add a photo. Select the gold simulator clock to run late, jump ahead, or reset. Test changes, check-ins, and pictures stay in memory. Exit to discard them. Real location, account connections, reminders, and exports are disabled for the simulator.

For a sample you can keep, choose **My trips > Save a sample trip**. Saturday puts karting at Grand Prix Plaza, M&M’s Las Vegas, dinner at Best Friend, and the Bellagio fountains on one map. Open a stop for directions, visit details, or its website. The sample times and dollar amounts are illustrative. Karting and tickets to the [Las Vegas Grand Prix](https://www.f1lasvegasgp.com/faqs/) are separate experiences. For race weekend, confirm [the Formula 1 schedule](https://www.formula1.com/en/racing/2027/las-vegas) and your ticketed entrance.

## Plan a trip

- Choose **Plan a trip**. Look up a town or city to set its time zone and map location. Add dates and describe what you want to do. Choose a draft, review each suggestion, or build the itinerary yourself.
- Use **Discover** to find places, revisit favorites, or fill open time. Suggestions use your interests, words in your wish list, and saved visits. Check venue hours, accessibility, and reservations with each provider.
- Open **Adjust route** to compare an order that keeps locked times. Dashed paths and transit times are estimates. You can request street routes for walking and driving or open turn-by-turn directions in Maps.
- **Calendar** shows scheduled stops and a month of trip days and visits. **Flights & stays** covers flights, hotels, and event tickets. Compare prices if your server has provider access, or use the provider links. Enter estimates or booked costs in **Trip budget**. Totals stay separated by currency. Waypoint does not purchase reservations or collect payment details.

### Change a plan

Set a hotel and choose essential, preferred, or optional stops. **Adjust day** previews a delayed schedule before changing anything. Review stops that would move to another day or back to saved ideas. Use **Undo** on that day before making further changes. Check opening hours with the venue, especially around holidays. **Weather** uses a short-range forecast when available. Saved indoor ideas can replace an outdoor stop if they fit.

**Travel Mode** shows the next stop and free time. Allow local position estimates while this screen is visible, or use a starting point such as your hotel or last visit. An estimate can be off when roads, traffic, entrances, or walking paths differ. **Directions** opens your maps app. Skipping a stop leaves the reservation intact.

## Keep travel documents handy

In **Trip organizer**, paste a confirmation or choose a saved email, text file, calendar file, or text-based PDF. Review the date and time zone, especially for flights. Attach a pass, ticket image, or PDF to the private reservation. The organizer, confirmation codes, packing list, and original attachments stay on this device. **Add a locked stop** shows which details will go on the itinerary. Canceling a reservation still requires contacting the provider.

Use **Packing list > Update for weather** for forecast suggestions, or add your own items offline. The currency converter supports manual rates and saves the last reference rate. Export a printable itinerary for offline use or a calendar file for import. Calendar copies won’t follow subsequent changes. Alerts include the estimated travel time and your chosen buffer. Keep Waypoint open for its own Windows alerts.

## Keep a photo journal

Choose **Visited** at a stop or **My journal > Log visit** for anywhere you’ve been. When adding a stop you can open the journal editor immediately afterward. Include a date, optional time, rating, note, and up to 12 photos. Choose one as the cover. On Windows, drop files, paste, or browse. Waypoint keeps resized JPEG copies, so keep your originals.

Manual check-ins are the default. In **Settings > Visits**, you can turn on nearby prompts or automatic check-ins for scheduled places on the selected trip. Location matching happens on the device. In Windows, keep Waypoint open and visible. Review automatic visits in the journal. Closely spaced venues and poor location accuracy can lead to missed or incorrect check-ins.

**Scrapbook** includes an offline world map, photo timeline, favorites, and personal place rankings. The mileage estimate connects successive mapped visits within a trip and same-day visits outside trips. Photo date and location detection is optional and happens on your device. A downloaded HTML recap is a separate copy. Check the selected photos and captions before sharing it.

## Plan with friends

A server is optional. There is no default hosted account. Open **Travelers** to connect to an HTTPS Waypoint server you trust. Enable sync for a trip and share a one-use invitation that expires after 24 hours. Invited editors can change the itinerary, wish list, shared notes, and costs.

Use the updated server for **Travelers**. Vote on saved places, split a bill equally or enter exact shares, and record a settlement in the same currency. A side plan can replace flexible stops with one activity per traveler per day, with a stop where everyone meets again. Travel Mode and the trip schedule show your personal route.

**Live location** is a separate opt-in during the trip. Share only while its panel is open and visible, for at most 15 minutes. Closing it or leaving the app stops updates. If the stop request can’t get through, the latest pin expires on the server after at most 45 seconds. Existing grants end when another person joins.

Your personal visits, ratings, and photos remain separate. **Share** makes a post containing the place, date, your display name, and only the items you select. Editing or deleting a private entry leaves that post unchanged. You can remove the post in **Travelers**. **Sync my private journal** is a separate opt-in for your account. The server operator controls its storage. Only use a trusted host.

Offline copies stay on the device after sign-out or leaving a trip. Keep the device account private. Back up important memories before removing an app or clearing its storage.

## Data sources

The offline atlas uses [Natural Earth](https://www.naturalearthdata.com/) boundaries. Weather checks send the approximate destination and time zone to [Open-Meteo](https://open-meteo.com/en/docs). Rate lookups send the currency pair to [Frankfurter](https://frankfurter.dev/). Both are optional.

Location search uses [Open-Meteo](https://open-meteo.com/en/docs/geocoding-api), GeoNames, [Photon](https://github.com/komoot/photon), and [Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API). Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the ODbL. Maps use [OpenFreeMap](https://openfreemap.org/), OpenMapTiles, and MapLibre. Requested street routes use [Valhalla](https://github.com/valhalla/valhalla). These online services receive search terms, requested map areas, or the stop coordinates needed for a route. Service coverage and availability vary.

Las Vegas photographs come from [Unsplash](https://unsplash.com/). Venue images and details are linked from [Grand Prix Plaza](https://www.grandprixplaza.com/), [M&M’s](https://www.mms.com/en-us/explore/mms-stores/las-vegas), [Park MGM](https://parkmgm.mgmresorts.com/en/restaurants/best-friend.html), and [Bellagio](https://bellagio.mgmresorts.com/en/entertainment/fountains-of-bellagio.html). Live quotes require configured access to [Google Flights](https://serpapi.com/google-flights-api) and [Google Hotels](https://serpapi.com/google-hotels-api) via SerpApi or [Ticketmaster Discovery](https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/).
