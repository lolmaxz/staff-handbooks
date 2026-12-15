---
id: staff-hub
title: Staff Hub
---

import CardGrid, { Card } from "@site/src/components/CardGrid";
import TextWithButton from "@site/src/components/TextWithButton";

# Staff Hub 🏡

The Staff Hub is your own page as Eden staff. It is where you set up your perks, see your staff history, and read meeting recaps.

<TextWithButton
  text="Sign in with the Discord account you use for Eden. There is no password."
  buttonLabel="Open the Staff Hub"
  buttonHref="https://staff.theedenapis.com"
/>

## What you will find there

<CardGrid columns={2}>
  <Card title="Home" icon="🏠">
    Your activity, what is coming up, and the state of each perk. If you are on a break, it shows here with the dates.
  </Card>
  <Card title="Perks" icon="🎁">
    Your lobby poster, playing card, server emoji, staff VRChat group and Eden merch. See [Staff Perks](/docs/general-handbook/staff-perks).
  </Card>
  <Card title="Timeline" icon="📜">
    Your history on the team. If something looks wrong, press **Report error** and an admin will look at it.
  </Card>
  <Card title="Recaps" icon="📝">
    What the Event Committee shared from its meetings: decisions, action items and notes.
  </Card>
  <Card title="Settings" icon="⚙️">
    Your birthday (optional), and whether heights show in meters or feet.
  </Card>
</CardGrid>

:::info Your birthday is optional
Only the day and month are saved, and admins can see them. You can also choose to get a small birthday message in the staff channel once a year.
:::

:::note Cannot sign in?
The Hub is for active staff whose Discord account is linked to their staff record. If it turns you away, contact an admin.
:::
