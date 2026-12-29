# Remote carbs with Loop's recommended bolus

Lets a caregiver app (LoopFollow) send carbs that Loop covers with its own recommended bolus, as one remote command. Loop adds the carbs, works out the bolus itself and starts it, so the caregiver's app never sends a bolus amount it calculated.

This is not medical advice. Agree with your care team on how remote commands are used.

For LoopWorkspace `dev` only. The patch includes the remote_window customization, so remote_window is not applied separately: if it is applied, remove it first. LoopFollow sends the command from the version with loopandlearn/LoopFollow#885.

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
- No recommendation can be made (for example with no glucose value, or one that is too old), no pump is set up, or Loop has no Maximum Bolus.
- Insulin delivery is suspended, or a manual bolus is running.
- There is a carb entry the sender had not seen. This is the remote_window check for a carb command, and the command runs in its queue, one command at a time. Insulin the sender had not seen does not refuse it, as Loop works out the bolus from all the insulin it knows of.
- The command fails validation: it is too old, has no `sent-at`, or its password is not accepted.

Every one of these replies ends with `Nothing was added.`, except the validation replies, which are the same as for a remote bolus (`Expired`, `The password was not accepted.`).

When the pump refuses the bolus after the carbs were added, the carbs stay and the reply says the bolus failed. When the pump cannot confirm the bolus, the reply says it may have been delivered. In both cases, and after a bolus that started, the bolus is counted when a later remote bolus is checked, also while the dose history does not show it yet.

An automatic bolus that is running does not refuse the command. Loop counts all of it in the recommendation and stops it when the new bolus starts, so the new bolus can be small. The reply says so.

## The command

- `carbs-bolus-entry` (g), `carbs-bolus-absorption-time` (hours), `carbs-bolus-start-time` (ISO 8601) and `carbs-bolus-max-units` (U) are required. `carbs-bolus-food-type` is optional.
- `otp` and `sent-at` are required. The command is accepted for the same window as a remote bolus, and never after its `expiration`. LoopFollow sends a 5-minute expiration.
- `known-through-id` is optional and used as for a remote carb entry.

The keys are prefixed, so a Loop without this customization rejects the command instead of adding the carbs without the bolus.

Loop answers through the existing return push (`encrypted_return_notification`) with `command_status` `success` / `failed` and `command_type` `bolus`. The text says what happened, for example `Carbs entry of 40.0 g added and bolus of 2.40 U started`, `Carbs entry of 60.0 g added and bolus of 4.50 U started (recommended 6.20 U)` or `Carbs entry of 10.0 g added, no bolus: glucose is predicted to go below the glucose safety limit`. Loop also shows a local notification for both outcomes. Carbs are shown with one decimal when they have one.

The bolus is stored with a dosing decision of reason `remoteBolus`, which is uploaded to Nightscout like the decisions of other manual boluses.

## Capability signal

While the option is on, every device status upload lists `carbs-bolus-entry` in `loop.testingDetails.remoteCommands`, next to the commands other customizations list there. LoopFollow shows its switch only when it finds the command.

## Patch

Touches Loop, LoopKit and NightscoutService. Apply from the LoopWorkspace folder:

```
git apply --whitespace=nowarn dev_remote_carb_bolus.patch
```

`dev_remote_carb_bolus.patch` is for LoopWorkspace `dev`. It holds `remote_window/dev_remote_window.patch` as it is in this repository, the command, and the unit tests of the command. It creates `remote_carb_bolus.loopcustomization` and not `remote_window.loopcustomization`. When `dev_remote_window.patch` changes, this patch has to be made again from it. The new texts are in English only. There is no patch for `main`.

## Other customizations

- remote_window is included, because the command uses its queue, its checks and its replies, and the selector has no way to say that one customization needs another. With this customization applied, remote_window can be neither applied nor removed on its own, and the selector shows it as not available. Everything in the remote_window README applies. To go back to remote_window alone, remove this customization and apply remote_window.
- If remote_window is already applied, this patch does not apply. Remove remote_window first.
- This patch applies before or after remote_carb_edit, profiles and every other customization that applies to `dev`, and gives the same tree. Each of them, and this one, can still be removed afterwards.

## Known limits

- In Loop, a loop cycle that runs between saving the carbs and recording the bolus can add part of an automatic bolus on top.
- Sending the command twice, as two commands, adds the carbs and the bolus twice, unless the second one is refused because its sender had not seen the first carb entry.
- The reply waits for the uploads to Nightscout, as it does for a remote bolus, so it is late when the server does not answer.
