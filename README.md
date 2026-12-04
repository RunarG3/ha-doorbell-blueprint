# Flexible doorbell blueprint

Home Assistant automation blueprint. When the doorbell rings:

1. An optional script runs (indoor phone or chime).
2. Selected phones get a notification. A snapshot is optional.
3. A Samsung TV with [Samstream](https://github.com/Mrslimon/samstream) shows the live camera or a still image.
4. Optional extra actions run: always, only when someone is home, or only when nobody is home.

Phone pictures and high-priority alerts use `notify.mobile_app_...`. The plain `notify.send_message` action cannot carry a picture, so picking any other notify entity only sends text.

Live TV uses `samstream.play_stream` (needs a camera). It can turn the TV on, shows the camera in a corner or full screen, then returns to what was playing. A still image uses `samstream.show_notification`. The TV downloads that file itself, so it needs an `http://` address it can reach.

## Import

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FRunarG3%2Fha-doorbell-blueprint%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcustom%2Fdoorbell_flexible.yaml)

Or paste this URL into **Settings → Automations & scenes → Blueprints → Import blueprint**:

```
https://github.com/RunarG3/ha-doorbell-blueprint/blob/main/blueprints/automation/custom/doorbell_flexible.yaml
```

Already imported an older copy? Import again, then open the automation and check the phones, **What to show**, and the TV address. An update does not change settings you already saved.

## Test button

1. **Settings → Devices & services → Helpers → Create helper → Button**.
2. In the automation, open **Test the notification and TV**, turn on **Enable the test button**, and select that helper.
3. Save, then press the helper.

The test sends the phone notification and updates the TV. It does not run the script or the extra actions. The title starts with `Test:`.

Leave the test button disabled until you want it. The placeholder entity does not ring anything.

## TV notes

- Live camera needs a `camera` entity. An `image` entity can only be a still.
- Still image: set **Address the TV uses to reach Home Assistant** (for example `http://192.168.1.10:8123`). The snapshot must live under `/config/www` so it is available at `/local/...`.
- A still image only shows when the TV is on, and the Samstream app must have been opened once since the TV last restarted. If **Only if the TV is already on** is off, the blueprint tries to turn the TV on first and waits 8 seconds.
- If the TV cannot download the picture, Samstream still shows the notification with a doorbell icon.
- If nothing happens, open the automation trace. A failed TV call is marked and does not stop the phones.
