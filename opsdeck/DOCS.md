# OpsDeck

**OpsDeck: a TNG-style home control panel** for Home Assistant, made by a fan for fans.

## Using it
1. Install and start the App, and turn on **Show in sidebar**.
2. Click **OpsDeck** in the sidebar. It signs in with your Home Assistant login automatically.
3. Rooms come from your Home Assistant **areas**, and decks from your **floors**. Rearrange them under **Config** in the app.

## Wall tablets and phones
The sidebar panel needs you to be signed in to Home Assistant. For a wall tablet you can also open the app directly:
1. In the App's **Configuration → Network**, set a port for "Wall panel address", e.g. **8765**, and restart the App.
2. On the tablet, open `http://YOUR-HOME-ASSISTANT:8765`, choose Home Assistant, enter your Home Assistant address and a long-lived access token (your profile → Security → Long-lived access tokens).
3. On an iPad: Share → Add to Home Screen, then turn on Guided Access to lock it to the app.

## Sound effects
No sound clips are included. Put your own MP3s in Home Assistant's `www/sounds` folder (for example with the Samba share App); the app finds them automatically. See **Config → Sound** in the app for the file names it looks for.

## Calendar (Ship's Log)
Add any calendar integration to Home Assistant — CalDAV for iCloud (with an app-specific password from account.apple.com), Google Calendar, Outlook or Local Calendar. Then open **Ship's Log** and press **Reload**.

## Solar forecast
Uses Open-Meteo's free forecast for your Home Assistant home location. For estimated kWh, add the Forecast.Solar integration.

## Not affiliated
This is an unofficial, non-commercial fan project. It is not endorsed by or connected with CBS Studios or Paramount. Star Trek and related marks are trademarks of CBS Studios Inc.
