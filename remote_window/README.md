# Remote Window

Ports LoopKit/LoopWorkspace#594 to patches. A remote bolus or carb command can arrive minutes after it was sent. If someone gave a bolus or entered carbs on the phone in the meantime, the command can double the treatment. With this customization Loop accepts bolus and carb commands for up to 12 minutes and refuses a command that its sender could not have known was safe. A command is never changed: it runs as sent or is refused, and the sender gets the reason.

This is not medical advice. Agree with your care team on how remote commands are used.

## What Loop refuses

- A bolus, when insulin the sender had not seen adds up to 20 % or more of the requested amount. Every bolus counts, automatic or manual, including one still in progress and a remote bolus Loop accepted that the dose history does not show yet.
- Carbs, when any carb entry was added or edited that the sender had not seen.

A treatment is unknown to the sender when it is dated after the command was sent, or, when the command carries `known-through-id`, when its Nightscout `_id` is newer than that id or Loop has not uploaded it yet. Commands run one at a time, so two commands sent together cannot both pass the check.

## The commands

Bolus and carb commands require `sent-at`. They are accepted from 12 minutes before to 2 minutes after the phone's time, and never after their `expiration`. Commands without `sent-at` are rejected. Override and other commands keep their current rules.

`known-through-id` is the Nightscout `_id` of the newest treatment the sender had fetched. LoopFollow sends it with a 12-minute expiration from the version with loopandlearn/LoopFollow#842. Older LoopFollow versions, LoopCaregiver and the Nightscout careportal send no id and a 5-minute expiration, so their commands are accepted for 5 minutes and only treatments dated after the send time count.

To know which treatments the sender had seen, Loop keeps the `_id` Nightscout returns for each uploaded treatment, and looks the `_id` up when the upload response had none. The password check accepts the 25 most recent one-time passwords, which covers the 12 minutes.

Refusals are answered through the existing return push (`encrypted_return_notification`) with `command_status` `failed` and a text such as `Command rejected: 0.4 U of insulin was delivered after the command was sent (or after the newest treatment you had seen).`, worded the same as Trio's. Commands refused by validation (too old, wrong password) also get a reply now, except a password that was already used, which is the same command delivered twice. A remote bolus that the pump refuses is reported as failed; when the pump cannot confirm the bolus, the reply says it may have been delivered.

## Patches

Touches Loop, LoopKit and NightscoutService. Apply from the LoopWorkspace folder:

```
git apply --whitespace=nowarn nextdev_remote_window.patch
```

- `nextdev_remote_window.patch` is for LoopWorkspace `next-dev`. It holds the source of LoopKit/LoopKit#704, LoopKit/NightscoutService#53 and #54, and LoopKit/Loop#2691 and #2692, without their tests and string catalog entries, so the new texts are in English only.
- `dev_remote_window.patch` is for LoopWorkspace `dev` and `main` (3.14.13). The bolus path on `dev` already reports pump errors, so it has no part of LoopKit/Loop#2691, and doses carry no remote request metadata.

## Earlier versions

Earlier versions of remote_window extended the one-time password window to 10 minutes without checking for treatments the sender had not seen. Their patches are in `archive`, so the selector shows an applied earlier version as having an update and replaces it in one step, with or without remote_carb_edit applied.

## Other customizations

It applies before or after every other customization, in any order, and together with all of them, and can be removed on its own. With remote_carb_edit, delete and edit commands keep remote_carb_edit's own validation and replies; the guard checks only bolus and carb commands. With profiles, profile switches keep their own path and the `expiration` sent by the caregiver app.
