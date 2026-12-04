# Flexible doorbell blueprint

Home Assistant automation blueprint for a doorbell:

1. Run an optional script.
2. Notify one or more phones, with an optional snapshot.
3. Show either a live camera or a still image on a Samsung TV via [Samstream](https://github.com/Mrslimon/samstream).
4. Run extra actions, always, only when someone is home, or only when nobody is home.

Phone pictures and high-priority alerts use `notify.mobile_app_...`. `notify.send_message` cannot carry a picture.

Live TV uses `samstream.play_stream` (camera entity, can turn the TV on, then returns to what was playing). A still image uses `samstream.show_notification` and needs an `http://` address the TV can reach.

## Import

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FRunarG3%2Fha-doorbell-blueprint%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcustom%2Fdoorbell_flexible.yaml)

Or paste this URL into **Settings → Automations & scenes → Blueprints → Import blueprint**:

```
https://github.com/RunarG3/ha-doorbell-blueprint/blob/main/blueprints/automation/custom/doorbell_flexible.yaml
```

If you already imported an older copy, import again, open the automation, check the phones and the TV mode, and save.

## Test button

1. **Settings → Devices & services → Helpers → Create helper → Button**.
2. In the automation, open **Test**, turn on **Enable the test button**, and select that helper.
3. Save, then press the helper.

The test sends the phone notification and updates the TV. It does not run the script or the extra actions. The title is prefixed with `Test:`.

## TV notes

- Live camera needs a `camera` entity. An `image` entity can only be a still.
- Still image: set **Address the TV uses to reach Home Assistant** (for example `http://192.168.1.10:8123`). The snapshot must live under `/config/www` so it is available at `/local/...`.
- A still image only shows when the TV is on, and the Samstream app must have been opened once since the TV last restarted. If the TV cannot download the picture, you still get the notification and the doorbell icon.
