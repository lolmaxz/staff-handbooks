---
id: onboarding
title: Staff Onboarding
slug: /server-staff-handbook/onboarding
---

import RoleBadge from "@site/src/components/RoleBadge";
import ChannelBadge from "@site/src/components/ChannelBadge";
import Tooltip from "@site/src/components/Tooltip";
import CardGrid, { Card } from "@site/src/components/CardGrid";
import DiscordButton from "@site/src/components/DiscordButton";
import { Settings } from 'lucide-react';

# Staff Onboarding Guide 🎯

Welcome to the Eden Apis staff team! This comprehensive guide will help you understand your role, responsibilities, and the tools available to you.

::::info Getting Started
Take your time to familiarize yourself with all sections. Don't hesitate to ask questions—<RoleBadge role="Cutie Helper" badgeIcon="cutie_helper_role_icon.png" color="#38c8e8" /> use <ChannelBadge label="📗cutie-helper" link="https://discord.com/channels/734595073920204940/1481566791569248286"/>, <RoleBadge role="Moderator" badgeIcon="moderator_role_icon.png" color="#e68027" /> use <ChannelBadge label="📙moderators" link="https://discord.com/channels/734595073920204940/943466763314663474"/>.

**Note:** As a <RoleBadge role="Cutie Helper" badgeIcon="cutie_helper_role_icon.png" color="#38c8e8" />, you have access to <ChannelBadge label="💬verification-chat" link="https://discord.com/channels/734595073920204940/737215117049069610"/> for verification ticket discussions, and <ChannelBadge label="📗cutie-helper" link="https://discord.com/channels/734595073920204940/1481566791569248286"/> for moderation help and general questions.
::::

## First-Day Quick Start

- Verify a member: [Verification Process](../verification-process) → [How To Verify Members](../verification-process/verification-requirements)
- Moderate chat: [Chat Moderation Overview](../chat-moderation)
- Handle violations: [Server Rule Violations](../server-rule-violations)
- Enable Developer Mode: [Getting Discord User ID](./getting-discord-user-id)

### For Later (When You Become a Moderator)

- Do the second check and close a verification: [Second Verification](../verification-process/completion-of-verification)
- Open a staff-talk ticket: [Staff-Talk Tickets](../moderator/staff-talk-tickets)
- Record actions: [GitHub Records](../moderator/github-records)
- Review ban process: [Ban Types Overview](../ban-votes/ban-types-overview)
- Mod on Call: [Mod on Call](../moderator/mod-on-call)

Server ticket names show a status emoji: **🟦** new, **🟨** after a staff reply, **🟩** closed. The full list is on [Ticket status emojis](/docs/general-handbook/orion-board/orion-board-dashboard-overview#ticket-status-emojis).

## Your Role & Responsibilities

<CardGrid columns={2}>
  <Card title="Cutie Helper (Trainee)" icon={<RoleBadge role="Cutie Helper" badgeIcon="cutie_helper_role_icon.png" color="#38c8e8" />} status="info" href="/docs/general-handbook/server-positions/#cutie-helpers">
    <p><strong>Entry-level trainee position (~2 months)</strong></p>
    <ul>
      <li>Handle verification tickets (under supervision or independently)</li>
      <li>Chat moderation (simple rule reminders, small disruptions)</li>
      <li>Participate in tickets as observers</li>
      <li>Shadow Moderators to learn workflow</li>
    </ul>
    <p><strong>⚠️ Restrictions:</strong> Cannot issue warnings, mutes, bans, or make final decisions</p>
  </Card>
  
  <Card title="Moderator" icon={<RoleBadge role="Moderator" badgeIcon="moderator_role_icon.png" color="#e68027" />} status="success" href="/docs/general-handbook/server-positions/#moderators">
    <p><strong>Fully trained staff position</strong></p>
    <ul>
      <li>Verification ticket handling</li>
      <li>Full chat moderation authority</li>
      <li>Server side ticket management</li>
      <li>Evidence gathering & ban voting</li>
      <li>Mod on Call (weekly ticket logging)</li>
      <li>Assisting Cutie Helpers with training</li>
    </ul>
  </Card>
</CardGrid>

## Training Path (Cutie Helpers)

As a <RoleBadge role="Cutie Helper" badgeIcon="cutie_helper_role_icon.png" color="#38c8e8" />, you are expected to:

- Handle verification tickets **on your own** or **together with a Moderator**
- Handle at least **2 training/test tickets**
- Contribute to ongoing Mod discussions

### Promotion to Moderator

After demonstrating the following qualities, you may be promoted via Moderator voting:

- ✅ Good judgment
- ✅ Consistent presence
- ✅ Rule understanding
- ✅ Calm and respectful communication
- ✅ Reliability and no drama involvement

**→ Promotion via Moderator voting after 2 months. 1 month in case of exceptional progress.**

:::info More Information
For detailed information about the training process, requirements, and promotion criteria, see the [Cutie Helper Training](./cutie-helper-training) page.
:::

## Essential Channels

<CardGrid columns={3}>
  <Card title="Communication" status="info">
    <ul>
      <li><ChannelBadge label="💬verification-chat" link="https://discord.com/channels/734595073920204940/737215117049069610"/> - Verification tickets <strong>only</strong></li>
      <li><ChannelBadge label="📗cutie-helper" link="https://discord.com/channels/734595073920204940/1481566791569248286"/> - Cutie Helper: questions, moderation help</li>
      <li><ChannelBadge label="📙moderators" link="https://discord.com/channels/734595073920204940/943466763314663474"/> - Moderators: discussions, questions</li>
      <li><ChannelBadge label="🎫open-a-ticket" link="https://discord.com/channels/734595073920204940/1106413750975746070"/></li>
    </ul>
  </Card>
  
  <Card title="Reporting" status="warning">
    <ul>
      <li><ChannelBadge label="⭕server-chat-reports" link="https://discord.com/channels/734595073920204940/996504897476366497"/></li>
      <li><ChannelBadge label="🪄events-attendees" link="https://discord.com/channels/734595073920204940/1233592478909726781"/></li>
      <li><ChannelBadge label="🔗-vrchat-age-logs" link="https://discord.com/channels/734595073920204940/1319750107859779725"/></li>
    </ul>
  </Card>
  
  <Card title="Resources" status="success">
    <ul>
      <li><ChannelBadge label="📱｜linking-with-vrchat" link="https://discord.com/channels/734595073920204940/1228159292306362368"/></li>
      <li><ChannelBadge label="💠𝘙ules" link="https://discord.com/channels/734595073920204940/737074569319546921"/></li>
    </ul>
  </Card>
</CardGrid>

## Core Processes

### Verification System

The verification process ensures only adults can access our community. Full server access requires the <RoleBadge role="Eden Verified" color="#00ff00" /> role or the <RoleBadge role="Fansly Verified" color="#00ff00" /> role.

:::warning VRChat Cross Verification Temporarilly removed — July 1, 2026
VRChat age cross verification no longer grants server access. Cross-verifying assigns <RoleBadge role="Blocked VRC Verified ❌" color="#d61717" /> instead. See the verification pages for full details.
:::

<CardGrid columns={2}>
  <Card title="Standard ID Verification" status="success" href="../verification-process/verification-requirements">
    <ul>
      <li>Government-issued ID with selfie</li>
      <li>Must show DOB, expiry date, issuing body</li>
      <li>All four corners visible</li>
      <li><strong>Preferred method</strong> — grants <RoleBadge role="Eden Verified" color="#00ff00" /></li>
    </ul>
  </Card>
  
  <Card title="Verify Using Fansly" status="info" href="../verification-process/verification-requirements">
    <ul>
      <li>Fansly creator verification required (blue checkmark on profile)</li>
      <li>Typically takes 1 hour to a few hours</li>
      <li>Alternative cross verification method</li>
      <li><strong>Grants <RoleBadge role="Fansly Verified" color="#00ff00" /></strong></li>
    </ul>
  </Card>

  <Card title="VRChat (Temp Disabled)" status="warning" href="../verification-process/vrchat-linking-troubleshooting">
    <ul>
      <li><strong>No longer grants server access</strong></li>
      <li>Requires active <Tooltip tip="VRC+ subscription costs ~$10/month">VRC+ subscription</Tooltip></li>
      <li>Account linking still required for VRChat features</li>
      <li>Grants <RoleBadge role="VRC Verified" color="#00ff00" /> and <RoleBadge role="Blocked VRC Verified ❌" color="#d61717" /> if the member is not verified</li>
    </ul>
  </Card>
</CardGrid>

### Chat Moderation

Maintain a positive community environment:

<CardGrid columns={2}>
  <Card title="Cutie Helper Chat Moderation" status="info" href="../chat-moderation/cutie-helper-chat-moderation">
    <ul>
      <li>Direct members to appropriate channels</li>
      <li>Simple rule reminders and small disruptions</li>
      <li>Screenshot and delete rule violations</li>
      <li><strong>Cannot issue warnings, mutes, or bans</strong></li>
    </ul>
  </Card>
  
  <Card title="Moderator Chat Moderation" status="success" href="../chat-moderation/moderator-chat-moderation">
    <ul>
      <li>De-escalate arguments and heated discussions</li>
      <li>Issue timeouts for cooling off members when necessary</li>
      <li>Issue formal warnings</li>
      <li>Train and assist Cutie Helpers</li>
    </ul>
  </Card>
</CardGrid>

### Ban Procedures (Moderators Only)

Three types of ban votes based on severity:

<CardGrid columns={3}>
  <Card title="Moderator Ban Vote" status="info" href="../ban-votes/ban-votes-for-members">
    <p><strong>24-hour duration</strong></p>
    <ul>
      <li>Standard rule violations</li>
      <li>All moderators vote</li>
      <li>Thread discussion required</li>
    </ul>
  </Card>
  
  <Card title="All Heads Ban Vote" status="warning" href="../ban-votes/boardroom-ban-vote">
    <p><strong>12-hour duration</strong></p>
    <ul>
      <li>4-6 rule breaks</li>
      <li>Double Consent violations</li>
      <li>Department heads involved</li>
    </ul>
  </Card>
  
  <Card title="Emergency Ban Vote" status="error" href="../ban-votes/emergency-ban-vote">
    <p><strong>Immediate action</strong></p>
    <ul>
      <li>Safety concerns</li>
      <li>Serious disruptions</li>
      <li>Admin-level decision</li>
    </ul>
  </Card>
</CardGrid>

## Important Tools & Commands

### Essential Tools

<CardGrid columns={2}>
  <Card title="Check Linking Status" status="info" icon="🔍">
    <p>Right-click on a user's avatar or username → <strong>Apps</strong> → <strong>Check Linking Status</strong></p>
    <p>Or run <code>/link-status</code>.</p>
    <p><DiscordButton type="secondary" emoji="🔍">Check Linking Status</DiscordButton></p>
  </Card>

  <Card title="Developer Mode" status="success" icon="⚙️">
    <p>Required for copying User IDs and other developer features.</p>
    <p><DiscordButton type="link" emoji="⚙️" href="./getting-discord-user-id">Enable Developer Mode</DiscordButton></p>
  </Card>
</CardGrid>

### Ticket Management Commands

<Card title="Ticket Commands (Moderator Only)" status="warning" icon="🎫">
  <!-- <p><strong>Restriction:</strong> <RoleBadge role="Moderator" badgeIcon="moderator_role_icon.png" color="#e68027" /> only</p> -->
  <p><strong>Available Commands:</strong></p>
  <ul>
    <li><code>/rename</code> - Rename ticket thread</li>
    <li><code>/add-member</code> - Add user to ticket</li>
    <li><code>/remove-member</code> - Remove user from ticket</li>
  </ul>
  <p><strong>Notes:</strong></p>
  <ul>
    <li><code>/rename</code> has a brief cooldown. If it fails, you can edit the ticket thread title manually.</li>
    <li><RoleBadge role="Cutie Helper" badgeIcon="cutie_helper_role_icon.png" color="#38c8e8" /> may ask in <ChannelBadge label="📗cutie-helper" link="https://discord.com/channels/734595073920204940/1481566791569248286" /> for a Moderator to assist with renaming.</li>
  </ul>
</Card>

### Voting Tools

<Card title="Vote Bot" status="info" icon="🗳️">
  <p>Use Discord's built-in poll feature or Hephia v1.2 command for ban votes:</p>
  <p><code>/votereact [message ID]</code></p>
  <p><em>Moderators only</em></p>
</Card>

### Key Guidelines

::::warning Important Rules

- **Verification**: Complete within 12-24 hours (ideally under 36 hours)
- **Documentation**: Always screenshot violations before deletion
- **Collaboration**: Ask for help when unsure - don't guess
- **Professionalism**: Remain calm and objective in all interactions
- **Cutie Helper Restrictions**: Do not issue warnings, mutes, bans, or make final decisions - escalate to Moderators
  :::

## Getting Help

### When You Need Assistance

1. **Verification Ticket Discussions**: Ask in <ChannelBadge label="💬verification-chat" link="https://discord.com/channels/734595073920204940/737215117049069610"/> _(verification only)_
2. **All Other Questions & Issues**: Cutie Helpers use <ChannelBadge label="📗cutie-helper" link="https://discord.com/channels/734595073920204940/1481566791569248286"/>; Moderators use <ChannelBadge label="📙moderators" link="https://discord.com/channels/734595073920204940/943466763314663474"/>
3. **Technical Problems**: Ping <RoleBadge role="maxbunni" color="#ff6b6b" /> for bot/linking issues
4. **Staff-Talk Tickets**: Use <ChannelBadge label="🎫open-a-ticket" link="https://discord.com/channels/734595073920204940/1106413750975746070"/> → <DiscordButton type="link" emoji="☎️" href="../moderator/staff-talk-tickets">Talk to a Staff</DiscordButton> _(Moderators only)_

### Documentation Resources

- **Verification Process**: <DiscordButton type="link" emoji="📋" href="../verification-process">Detailed steps and requirements</DiscordButton>
- **Chat Moderation**: <DiscordButton type="link" emoji="💬" href="../chat-moderation">Role-specific guidelines and procedures</DiscordButton>
- **Ban Procedures**: <DiscordButton type="link" emoji="⚖️" href="../ban-votes/ban-types-overview">Different vote types and criteria</DiscordButton> _(Moderators only)_
- **VRChat Linking**: <DiscordButton type="link" emoji="🔗" href="../verification-process/vrchat-linking-troubleshooting">Troubleshooting and technical support</DiscordButton>

:::tip Success Tips

- **Read thoroughly**: Take time to understand each process
- **Ask questions**: Better to ask than make mistakes
- **Stay updated**: Check for policy changes regularly
- **Be patient**: Learning takes time - we're here to help!
- **Shadow Moderators**: As a Cutie Helper, observe how Moderators handle situations
  :::

Welcome to the team! 🎉
