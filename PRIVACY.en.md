[Русский](PRIVACY.md)

# Data and permissions for wall. and wall. Icons

Version 1.1.15 · December 31, 2026

## Where data is processed

wall. processes data on your device. It does not request internet access. Android, your home screen launcher, your media provider and your calendar app may process and sync data under their own policies.

## What wall. uses

**Wallpapers and clocks.** wall. stores appearance settings, your selected city and the app that opens when you tap a clock. Clocks use the system time zone and the time zone of your home city. Animations use touch input and the gravity sensor or accelerometer. The app does not record a history of touches or movement.

**Widget timing.** wall. uses Android alarms for minute changes on the clock and for date or event changes on the calendar. If exact alarms are unavailable, updates can arrive late.

**Photos and videos.** You choose one item through the system picker. wall. stores a cropped image and a thumbnail in app storage for each screen you configure. For video it also saves a silent loop of up to six seconds. The clock can store a small grid of color samples from the image or from up to ten frames of the loop. Choosing another file replaces that screen’s media. Switching to another wallpaper style keeps it. The original stays unchanged.

**Calendar.** You can browse dates and open an event editor without read access. With permission, wall. reads local Android calendar names, accounts, colors and access levels. Visible calendars are selected by default. To display events, the app uses event IDs, times, colors, status and all-day flags. The day view also reads titles. The app saves the IDs of selected calendars, the date you are viewing and widget settings. It does not maintain its own event database.

Your launcher receives the contents of the widget. Anyone who can see your home screen may see event titles. Adding or opening an event launches Google Calendar or another compatible calendar app. wall. passes the event times and, for existing events, the event ID. The calendar app handles changes.

**Icons and shortcuts.** wall. reads visible app names, icons and identifiers. Cache keys also use app versions and device settings. The separate wall. Icons package contains generated icons and mappings to app components. These can reveal which apps are installed. Icons may include colors and textures from your photo or video cover. The launcher receives the icon, app label and launch action when you pin a shortcut.

Android handles installation and confirmation of icon pack updates. Android Keystore stores the signing key on your device. The icon pack remains installed until removed separately. This version does not use root or restart the launcher. If you granted access to an earlier version, you can revoke it in KernelSU.

## Storage and removal

Settings, cache keys, color samples and copies of photos and video loops remain until they are replaced, you clear app storage or you uninstall the app. A local diagnostic file stores the time, thread name, exception type and stack trace of the most recent unhandled error. Android backup is disabled for app files and preferences.

- Revoke calendar access or permission to install packages in Android settings. Revoking calendar access stops new reads. Remove the widget to immediately hide previously displayed events.
- To remove local data, clear wall. storage or uninstall wall. To remove the icon pack, choose a different pack in your launcher, then uninstall wall. Icons separately. Your calendar events and original photos and videos are unaffected.

## Supporting development

Tapping “Support wall.” opens CloudTips in your browser. The link contains no amount, user or device identifiers, or list of installed apps. You choose the amount on CloudTips. The app receives no card details or payment information. All features are free.
