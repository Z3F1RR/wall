[Русский](PRIVACY.md)

# Data and permissions for wall. and wall. Icons

Version 1.1.0 · December 30, 2026

## Where data is processed

wall. processes data on your device. It does not request internet access. Android, your home screen launcher, your photo provider and your calendar app may process and sync data under their own policies.

## What wall. uses

**Wallpapers and clocks.** wall. stores appearance settings, your selected city and the app that opens when you tap a clock. It uses the system time zone. Animations use touch input and the gravity sensor or accelerometer. The app does not record a history of touches or movement.

**Photos.** You select an individual image in the system picker. The app can store separate processed copies and thumbnails for the home and lock screens in its internal storage. A new photo replaces the copy for that screen. Switching to another wallpaper style keeps those files. The original does not change.

**Calendar.** You can browse dates and open an event editor without read access. With permission, wall. reads local Android calendar names, accounts, colors and access levels. Visible calendars are selected by default. To display events, the app uses event IDs, times, colors, status and all-day flags. The day view also reads titles. The app saves the IDs of selected calendars, the date you are viewing and widget settings. It does not maintain its own event database.

Your launcher receives the contents of the widget. Anyone who can see your home screen may see event titles. Adding or opening an event launches Google Calendar or another compatible calendar app. wall. passes the event times and, for existing events, the event ID. The calendar app handles changes.

**Icons.** To create the pack, wall. reads visible app names, icons and identifiers. Cache keys also use app versions and device settings. The separate wall. Icons package stores icon images and mappings to app components. These can reveal some of the apps on this device. When you use a photo, the pack uses average colors from nine regions of that photo. Android installs this pack as a separate app. It stays installed until you remove it.

When you tap Update icons, Android may update your existing local pack without a second prompt. wall. checks the installer, the signing certificate and, on Android 14 and later, the update owner.

**Optional cache refresh using root.** On a supported device, if you turn on this feature and grant KernelSU access, the app checks the launcher version and selected pack. To refresh icons, it temporarily moves the icon cache file and restarts the launcher. Root access applies to the whole app.

## Storage and removal

Settings, cache keys and photo copies remain until they are replaced, you clear app storage or you uninstall the app. A local diagnostic file stores the time, thread name, exception type and stack trace of the most recent unhandled error. Android backup is disabled for app files and preferences.

- Revoke calendar access or permission to install packages in Android settings. Revoking calendar access stops new reads. Remove the widget to immediately hide previously displayed events.
- Turn off cache refresh in wall. and revoke root in KernelSU to disable the optional refresh.
- To remove local data, clear wall. storage or uninstall wall. To remove the icon pack, choose a different pack in your launcher, then uninstall wall. Icons separately. Your calendar events and original photos are unaffected.

## Supporting development

If you tap Open CloudTips, wall. passes the public recipient URL and the selected amount to an external app. The link does not include user or device IDs or your app list. Your browser and CloudTips handle the payment. wall. does not receive card details or confirmation of a completed payment. All features are available without donating.
