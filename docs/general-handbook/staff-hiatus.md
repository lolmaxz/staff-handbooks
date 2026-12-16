---
id: staff-hiatus
title: Staff Hiatus
---

import CommandCard from "@site/src/components/CommandCard";
import DiscordButton from "@site/src/components/DiscordButton";
import RoleBadge from "@site/src/components/RoleBadge";
import SlashCommand from "@site/src/components/SlashCommand";
import StepTimeline from "@site/src/components/StepTimeline";

# Going on Hiatus

If you need time away from your staff duties, you can go on hiatus and keep your role. This may be for any reason, be it bereavement, military deployment, work obligations, etc.

Reach out to the <RoleBadge role="Head Moderator 🔰" badgeIcon="" color="#db1cb8" /> or <RoleBadge role="Event Team Head" badgeIcon="event_head_role_icon.png" color="#f75edb" />. You do not need to run any command: they set up the break for you. Tell them:

- Why you need a break, and about how long. Not sure when you will be back? Say so, a break can be left without an end date.
- If you have an on-call role, whether you want it removed while you are away.

Once it is set up, your break and its dates show on your [Staff Hub](/docs/general-handbook/staff-hub) home page.

<StepTimeline
  direction="vertical"
  size="sm"
  steps={[
    {
      label: "Tell your Head",
      detail: "Reason and estimated length",
      recap: "Message your Head before you go. If you do not know when you will be back, say so: a break can be left without an end date.",
    },
    {
      label: "They set up the break",
      detail: "With the /break command",
      recap: "Your Head, or another Committee Member, records the break. If you have an on-call role, tell them whether you want it removed while you are away.",
    },
    {
      label: "Check your dates",
      detail: "On the Staff Hub",
      recap: "Your Staff Hub home page shows that you are on a break, since when, and until when if there is an end date.",
    },
    {
      label: "Plans changed?",
      detail: "Tell your Head again",
      recap: "Coming back early, or need more time? Let them know so they can change the end date.",
    },
  ]}
/>

:::note Expectations
We all have lives outside of Eden and though we hope for the best, sometimes life gets in the way and that's alright. All we ask is that you **communicate** with your respective Head regarding life's many obstacles.
:::

---

## Setting up a break: `/break` {#break-command}

:::info Committee Members only
Only <RoleBadge role="Committee Member" color="#db1cb8" /> can use `/break`. Other staff may see the command, but it will refuse to run.
:::

The break starts the day you run the command. Replies are only visible to you. Try it here:

<SlashCommand
  interactive
  command="break"
  description="Log a staff hiatus or break"
  bot="Staff-Data Manager"
  avatar={require("@site/static/img/staff-data-manager-avatar.png").default}
  options={[
    { name: "staff", description: "Staff member", required: true, type: "user" },
    { name: "reason", description: "Why they are on break" },
    { name: "end_date", description: "Return date with year, month, and day (2026-10-03, 3 Oct 2026)" },
    {
      name: "duration",
      description: "Length of the break, instead of an end date",
      choices: ["3 days", "1 week", "2 weeks", "3 weeks", "1 month", "2 months", "3 months"],
    },
    { name: "off_call", description: "Remove their on-call roles until the day after the break ends", type: "boolean" },
  ]}
/>

### Options

| Option | Needed? | What it does |
| --- | --- | --- |
| `staff` | Required | The staff member going on break. |
| `reason` | Optional | Why they are away, up to 500 characters. The staff member sees it on their Staff Hub. |
| `end_date` | Optional | The last day of the break. Include the year, month and day, like `2026-10-03` or `3 Oct 2026`. It cannot be in the past. |
| `duration` | Optional | A set length instead of a date: 3 days, 1, 2 or 3 weeks, or 1, 2 or 3 months. |
| `off_call` | Optional | `True` removes their on-call roles during the break. See [On-call roles](#break-on-call). |

:::tip End date or duration, not both
Use one or the other. If you leave both empty, the break has no end date and stays open until someone sets one.
:::

### Examples

<CommandCard cmd="/break staff:@Member duration:2 weeks reason:Exams">
  Two weeks, starting today.
</CommandCard>

<CommandCard cmd="/break staff:@Member end_date:2027-01-10 off_call:True">
  Until January 10th, without their on-call roles.
</CommandCard>

<CommandCard cmd="/break staff:@Member reason:Family matters">
  No end date yet.
</CommandCard>

### If they are already on a break {#break-already}

The bot shows the current break and asks what to do. You have 10 minutes to choose.

- <DiscordButton type="primary">Overwrite end date</DiscordButton> keeps the same break and changes its end date.
- <DiscordButton type="secondary">End now, add new</DiscordButton> ends the current break today and starts a new one.
- <DiscordButton type="error">Cancel</DiscordButton> changes nothing.

:::caution Overwriting also replaces the reason
Type the reason again if you want to keep it. If you leave `reason` empty, the old one is removed. If you leave both `end_date` and `duration` empty, the break no longer has an end date.
:::

**Coming back early?** Run `/break` with today's date as `end_date`, then press <DiscordButton type="primary">Overwrite end date</DiscordButton>. Today becomes the last day of the break.

### On-call roles {#break-on-call}

This is about <RoleBadge role="On Call - Verification" color="#e68027" /> and <RoleBadge role="On Call - Event Support" color="#f75edb" />.

- With `off_call` set to `True`, the bot removes the ones they have and gives them back the day after the break ends.
- If you leave it out on a new break, they keep their on-call roles.
- If you give one of those roles back by hand during the break, the bot takes it as "they are back": it ends the break that day and gives back the others too.
