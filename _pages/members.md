---
title: Members
permalink: /members/
moderators:
  - jonas-windhager
  - rafael-camacho
---

SweBIX members work on the computational side of bioimaging across Sweden. Want to be listed? [Join us](/#join-us).

{% assign members = site.members | where_exp: "m", "m.roles contains 'member'" | sort_natural: "last_name" %}
{% include swebix/member-list.html members=members %}

## Moderators

Moderators are administrators of the [GitHub organization](https://github.com/SweBIX/), [Zulip channel](https://imagesc.zulipchat.com/#narrow/channel/658147-SweBIX), Google calendar, and HackMD team of SweBIX. They have write access to the SweBIX homepage and are responsible for merging endorsed membership requests. Moderators help fika chairs with organizing upcoming calls (incl. calendar event, call link, meeting minutes). The role is purely administrative.

{% assign moderators = site.members | where_exp: "m", "m.roles contains 'moderator'" | sort_natural: "last_name" %}
{% include swebix/member-list.html members=moderators %}
