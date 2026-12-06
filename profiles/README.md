# Profiles

Named therapy profiles for Loop. A profile is a name plus the four scheduled therapy settings: correction range, carb ratios, basal rates and insulin sensitivities. Overrides, pre-meal and workout ranges are not part of a profile. You can switch profiles by hand, on a weekly schedule, or from a caregiver's phone with LoopFollow.

This customization works the same way as the profiles pull request to Loop (LoopKit/LoopWorkspace#583): profiles are stored in Loop's own settings, and the Nightscout profile document and the remote commands have the same format. If that pull request is merged, Loop reads the profiles this customization stored.

This is not medical advice. Switching a profile changes the settings Loop doses with. Agree on your profiles, and when to use them, with your care team.

## What it does

- Settings → Profiles lists the profiles. Default always exists. The active profile has a checkmark, and while a profile other than Default is active the status screen shows its name in a row under the top status area. Tap that row to open Profiles. While Default is active the status screen looks as it does without profiles.
- Use + to create a profile from the active profile's settings. Tap a profile to review it, edit its settings with the usual Therapy Settings editors, activate, rename or delete it. Press and hold to reorder.
- Editing Therapy Settings edits the active profile, and the editors say which profile that is.
- A switch first checks the profile against the guardrails and the pump's supported basal rates, then writes the basal schedule to the pump, and only then changes the settings. If any step fails, nothing changes. A switch is refused while insulin delivery is suspended.
- A profile can stop fitting after a change elsewhere, for example a lower maximum basal rate, a higher glucose safety limit or a pump with other basal rates. Values are never adjusted to fit. The Profiles screen marks such a profile "Cannot be activated" and gives the reason, and it cannot be activated, by hand, on a schedule or remotely, until its settings are edited. Each of its settings can be fixed on its own: a save checks only the settings that changed. The Delivery Limits and Glucose Safety Limit editors name the profiles a change would affect before saving, and after a pump change Loop alerts you to the profiles that do not fit the new pump. A scheduled switch to such a profile does not run and alerts you.
- Scheduled switches make a profile active at a time each week, for example Weekend on Saturday 07:00 and Default on Monday 06:00. A profile stays active until the next start. A scheduled switch waits for a running bolus, tries again while delivery is suspended, alerts you if it has not run 30 minutes after its time, and tells you when it has switched. Each start can be paused.
- Nightscout gets every profile in one profile document, with the active profile as `defaultProfile`, and each switch as a Profile Switch treatment.
- Caregivers using LoopFollow can switch, create, edit, rename and delete profiles and change the scheduled starts. Every remote command needs the one-time password (OTP) and an expiration. A save or delete carries a fingerprint of the profile the caregiver saw, so a change made on the phone in the meantime is not overwritten. The active profile and Default can never be deleted remotely. Loop shows a notification for every remote change.
- LoopFollow releases without profile editing, such as 8.0.0, can still switch profiles. As with the earlier customization, they do not offer a profile named Default.
- When you set up Loop again and import settings from Nightscout, every profile and the scheduled starts are offered for import, including from a document Trio wrote.

## Moving from the earlier Profiles customization

The earlier version saved profiles as files on the phone, in `Documents/LoopProfile`. The first time the new version runs, it copies those profiles into Loop's settings. Nothing needs to be done by hand. The files stay on the phone unchanged, and each file is copied once: a profile you later edit, rename or delete in the new version stays the way you left it. Loop keeps at most 20 profiles, Default included. Profiles beyond that, with a name that can not be used, or with the name of a profile Loop already has with other values, are not copied, and Loop names them in an alert.

- Names that the new rules do not allow are adjusted: spaces at the start or end are removed, a `.` becomes `,`, a leading `$` is removed, and a profile named Default becomes "Saved Default". If two names end up the same, a number is added.
- The profile that was loaded last stays active only when its values equal the settings Loop doses with. Otherwise Default, holding the current settings, is active. No settings Loop doses with are changed by the copy.
- Check the Profiles screen after the update.

## Going back to an earlier build

A Loop build without this version of Profiles, such as an older TestFlight build with the earlier customization or Loop without customizations, saves Loop's settings without the profiles every time it starts. While it runs, Loop doses with the therapy settings that were active, and those are not changed. The earlier customization still finds its profile files and shows the profiles as they were when you updated.

When the new version runs again, it gets the profiles back from Loop's settings history and shows a "Profiles Restored" alert. Loop keeps that history for 90 days.

- If the therapy settings did not change in the other build, everything comes back as it was: every profile, the active profile and the scheduled switches. Profiles you deleted stay deleted. Scheduled starts that passed while the other build ran are not made up; the next start runs as planned.
- If the therapy settings changed in the other build, for example because you loaded a profile with the earlier customization or edited a setting, Loop keeps the current settings. A restored profile that holds the same values becomes the active profile. Otherwise they are kept as Default, which becomes active, and the earlier Default is kept as "Saved Default". All scheduled switches come back paused, and nothing switches on a schedule until you resume them.
- Profiles you created with the earlier customization while it ran are copied from their files as on the first update. A file whose profile has the name of a restored profile with other values is not copied, and Loop names it in an alert.
- If the new version last ran more than 90 days ago, its profiles and scheduled switches are no longer in the history. Loop then reads the earlier customization's files again and names those profiles in the alert; profiles created only in the new version and scheduled switches have to be set up again.
- If you deleted every profile except Default in the new version before going back, nothing is restored.

Review each profile on the Profiles screen before you activate it, and talk to your care team if you are unsure which settings to use.

If you remove this customization, Loop keeps dosing with the settings of the profile that was active. The other profiles are no longer in Loop's settings after its first start, and the profile files of the earlier customization stay on the phone.

## Patches

| file | LoopWorkspace branch |
|---|---|
| `dev_profiles.patch` | `dev` and `main` (3.14.x) |
| `nextdev_profiles.patch` | `next-dev` |
| `main380_*`, `main382_*` | older main releases, file-based profiles without remote commands |

Both patches touch Loop, LoopKit, LoopOnboarding, NightscoutService and TidepoolService. Apply from the LoopWorkspace folder:

```
git apply --whitespace=nowarn dev_profiles.patch
```

The earlier patches are in `archive/dev_profiles_20261120.patch` and `archive/nextdev_profiles_20261120.patch`, so the selector reports an update for workspaces that have them applied.

## Notes for maintainers

The patches are built from the pull request branches and arranged so they apply cleanly next to every other customization, in any order:

- The NightscoutKit changes of the pull request are not used: the workspace pins NightscoutKit through Swift Package Manager, so the profile document fields, the Profile Switch treatment and the import of a document without Loop's settings are written and read as JSON in `NightscoutService+TherapyProfiles.swift`.
- The remote profile commands are handled apart from the shared remote command code (`Action`, `RemoteNotification`, `RemoteNotificationResponseManager`, `RemoteActionDelegate`), which remote_carb_edit and remote_window change. `RemoteDataServicesManager` hands a profile command to `TherapyProfileRemoteCommandReceiver` before the shared path. The steps are the same: duplicates skipped, then expiration and OTP, then the action, the return push (with `command_type` `profile_switch`, `profile_save`, `profile_delete` or `profile_scheduled_switches_save` and a `result` code) and a Nightscout note on failure. remote_window's longer acceptance window does not apply to profile commands; they keep the expiration LoopFollow sends.
- The accepted commands are listed in the profile document's `remoteCommands`, as in the pull request, once Loop can receive remote notifications and has a pump and a maximum basal rate.
- `profile-switch` is also added to `loop.testingDetails.remoteCommands` of every uploaded device status, keeping commands other customizations list there. LoopFollow versions without profile editing look for it there; newer LoopFollow uses the profile document.
- Strings are English only and the tests of the pull request are not included.
- `next-dev` already has the profile storage, editors and scheduled switches from LoopKit#698, so `nextdev_profiles.patch` changes only what LoopKit still lacks for the remote commands (LoopKit#707) and leaves the LoopKit project file as it is.
- On `dev`, LoopDataManager holds the settings, so the profile code keeps the active profile in step with the live schedules before each read and change. SettingsView gets a Profiles row next to Therapy Settings that opens the profiles in the settings navigation, because basal_lock changes the settings sheets.

Checked on 2026-11-30: each patch applies before and after every other customization for its branch and reverses cleanly, and with all of them together (remote_carb_edit and remote_window, high_carb_limit and low_carb_limit, and meal_days and meal_week, do not apply together with each other, with or without this one; `nextdev_remote_window.patch` does not apply to the current next-dev on its own). Both branches build. Remote switching works from LoopFollow 8.0.0 and from LoopFollow dev with profile editing.

Checked on 2026-12-06 for next-dev at fdd8e9b: `nextdev_profiles.patch` builds, and applies before and after every other next-dev customization and reverses cleanly. `nextdev_meal_week.patch` and `nextdev_remote_window.patch` do not apply to that next-dev on their own.
