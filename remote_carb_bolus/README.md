# Remote carbs with Loop's recommended bolus

Lets a caregiver app (LoopFollow) send carbs that Loop covers with its own recommended bolus, as one remote command. Loop adds the carbs, works out the bolus itself and starts it, so the caregiver's app never sends a bolus amount it calculated.

This is not medical advice. Agree with your care team on how remote commands are used.

For LoopWorkspace `dev` only, and only with the remote_window customization applied first. LoopFollow sends the command from the version with loopandlearn/LoopFollow#885.

## Turning it on

The command is off until the person with the pump turns it on in Loop: Settings → Services → Nightscout → Remote Carbs with Bolus. While it is off, Loop refuses the command and does not list it (see Capability signal), so LoopFollow does not offer it.

## The bolus

The bolus is the smallest of:

- Loop's recommendation with the new carbs counted, the same one the bolus screen would show.
- What the carbs in the command need at the carb ratio, with an active override applied.
- The limit the sender put in the command (LoopFollow sends its Max Bolus).
- Loop's Maximum Bolus.

Earlier carbs and high glucose are not covered by this bolus, even when Loop's recommendation includes them. They are left to later doses. When Loop recommends no bolus, the carbs are added without one and the reply says why.

## What Loop refuses

Loop refuses the command, adding nothing, when:

- The option is off.
- The carbs are outside the limits for remote carb entries (amount, absorption time, start time), or the sender's limit is not above zero.
- No recommendation can be made, no pump is set up, or Loop has no Maximum Bolus.
- Insulin delivery is suspended, or a manual bolus is running.
- remote_window finds a carb entry the sender had not seen. The command runs in its queue as a carb command, one command at a time. Insulin the sender had not seen does not refuse it, as Loop works out the bolus from all the insulin it knows of.

When the pump refuses the bolus after the carbs were added, the carbs stay and the reply says the bolus failed. When the pump cannot confirm the bolus, the reply says it may have been delivered.

## The command

- `carbs-bolus-entry` (g), `carbs-bolus-absorption-time` (hours), `carbs-bolus-start-time` (ISO 8601) and `carbs-bolus-max-units` (U) are required. `carbs-bolus-food-type` is optional.
- `otp` and `sent-at` are required. The command is accepted for the same window as a remote bolus with remote_window, and never after its `expiration`. LoopFollow sends a 5-minute expiration.
- `known-through-id` is optional and used as for a remote carb entry.

The keys are prefixed, so a Loop without this customization rejects the command instead of adding the carbs without the bolus.

Loop answers through the existing return push (`encrypted_return_notification`) with `command_status` `success` / `failed` and `command_type` `bolus`. The text says what happened, for example `Carbs entry of 40.0 g added and bolus of 2.40 U started`, `Carbs entry of 60.0 g added and bolus of 4.50 U started (recommended 6.20 U)` or `Carbs entry of 10.0 g added, no bolus: glucose is predicted to go below the glucose safety limit`. Loop also shows a local notification for both outcomes.

The bolus is stored with a dosing decision of reason `remoteBolus`, which is uploaded to Nightscout like the decisions of other manual boluses.

## Capability signal

While the option is on, every device status upload lists `carbs-bolus-entry` in `loop.testingDetails.remoteCommands`, next to the commands other customizations list there. LoopFollow shows its switch only when it finds the command.

## Patch

Touches Loop, LoopKit and NightscoutService. Apply from the LoopWorkspace folder:

```
git apply --whitespace=nowarn dev_remote_carb_bolus.patch
```

`dev_remote_carb_bolus.patch` is for LoopWorkspace `dev`. It includes its unit tests. The new texts are in English only. There is no patch for `main`.

## Other customizations

- remote_window is required: the patch uses its command queue, its check for carbs the sender had not seen and its reporting of pump errors. One hunk carries extra context lines from remote_window, so the patch does not apply without it. Remove this customization before removing remote_window.
- With remote_window in place, this patch applies before or after remote_carb_edit, profiles and every other customization that applies to `dev`, and gives the same tree. Each of them can still be removed afterwards.

## Known limits

- In Loop, a loop cycle that runs between saving the carbs and recording the bolus can add part of an automatic bolus on top.
- A bolus the pump could not confirm is not counted by remote_window when it checks a later remote bolus.
- Sending the command twice adds the carbs and the bolus twice, unless remote_window refuses the second one because its sender had not seen the first carb entry.
