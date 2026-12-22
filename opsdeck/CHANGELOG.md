# Changelog

## 1.3.0
Power Systems now lines up with the FoxESS app:
- **Battery** shows charge % plus what it's doing right now: "Discharging 487 W", "Charging 1.2 kW" or "Idle" (new Battery charging / discharging sensors, picked automatically).
- **House** is worked out as solar + grid import − export + battery discharge − charge when there's no house-load sensor, or when it reads nothing. It's marked "calc.".
- House never picks grid, battery or solar sensors by mistake.
- **Today so far** uses your inverter's energy meters, including lifetime totals: today's figure is the rise since midnight. Weekly, monthly and yearly meters are never used.
- Energy-meter buttons on the decks show **today's kWh** instead of a lifetime total.

## 1.2.6
- Pick lists fixed on older iPad Safari: dark console pads with peach text and blue readings (TNG colours), no more white tiles or overlapping text. The selected item is lit with an orange lamp.
- Pick lists use the simple keystroke beep when opening, choosing and closing.
- Console buttons have a fallback colour for browsers that don't support colour mixing.

## 1.2.5
- All drop-down menus are replaced by LCARS pick lists: a big button opens a full-screen list with large tap targets, a search box for long lists, and Close (or tap outside).
- Power Systems sensor lists show each sensor's live reading and entity ID, only list sensors of the right kind first (power, % or energy), and put likely matches at the top.

## 1.2.4
- Power Systems' House reading now prefers the inverter's own load sensor (for example FoxESS "Load Power", from the same integration as your solar) over smart plugs, EPS/backup outputs and energy totals.

## 1.2.3
- Power Systems picks the home battery's charge (for example FoxESS "Bat SoC") instead of a gadget's battery level such as a thermometer, remote or phone. It prefers state-of-charge sensors from the same integration as your solar.
- You can still choose any sensor yourself in Config → Power Systems sensors → Battery.

## 1.2.2
- Choosing a deck now plays the same sound as opening a device's controls (the "Open controls" sound, input_ok_1_clean.mp3 or panel.mp3 in your sounds folder).

## 1.2.1
- Standby dimming for wall panels: after a quiet spell (2, 5, 10 or 30 minutes; default 5) the screen fades to dark with a small drifting clock and stardate, to help prevent screen burn. Tap to wake; the waking tap never presses anything underneath.
- Red Alert, Yellow Alert, doorbell hails and (optionally) motion wake the screen automatically.
- Pixel shift: the whole display moves a few pixels every few minutes so fixed bars don't burn in.
- Settings in Config → Standby dimming: delay, darkness (Dim, Dark, Near black), drifting clock, pixel shift, wake on motion, and a Test button.

## 1.2.0
- Rebuilt doorbell hail: live doorbell video right in the hail (snapshots until it connects), the time of the ring, and buttons for Open channel (sound on), On screen (camera panel), Red alert and Close channel. The feed stops when the hail closes.
- New "Test doorbell" button in Config to try the hail.
- Cameras with no Home Assistant area now sit in "Unassigned Cameras" on the Transporter Room deck.

## 1.1.2
- The app checks for a newer version of itself and reloads into it, so browsers and wall tablets no longer get stuck on an old copy.

## 1.1.1
- Fix: rooms piling up on "Main Deck". Rooms not yet placed (including new Home Assistant areas) are now matched to the deck plan by name.
- Rooms left on the old default "Main Deck" are re-sorted automatically once.
- Apply Enterprise-D deck plan now keeps unmatched rooms on the deck you gave them.

## 1.1.0
- Commands moved onto the decks: Engage, Shore Leave and Ship's Log on the Main Bridge; Edit, Config and Disconnect in Main Engineering; Red and Yellow Alert in Tactical.
- The side bar is now just Tactical, Computer, Comms and the decks. Stand Down, Done editing and End Shore Leave appear there while active.
- If you don't use the Main Bridge or Main Engineering decks, their commands stay in the side bar.

## 1.0.0
- First release as a Home Assistant App, under the OpsDeck name.
- Opens in the Home Assistant sidebar and signs in with your Home Assistant login: no token to copy.
- Decks and rooms from your Home Assistant floors and areas; lights (including Hue room groups), switches, heating, hot water, locks, covers, cameras and sensors.
- Power Systems: live solar, house, grid and battery, a 24-hour chart, today's running totals and a 7-day sun forecast.
- Ship's Log: your Home Assistant calendars (iCloud via CalDAV, Google, Outlook, Local), with sun hours on each day.
- Replicator orders (shopping list), voice commands, hails, red and yellow alert, Shore Leave, wall-panel mode.
