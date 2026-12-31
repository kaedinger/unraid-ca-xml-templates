<p align="center">
  <img src="ca_profile.png" width="120" alt="kaedinger" />
</p>

<h1 align="center">kaedinger's Unraid apps</h1>

<p align="center">
  Software architect of 35 years, now audio engineer, but still creating/maintaining own software products as well as open source.
</p>

<p align="center">
  <a href="https://ko-fi.com/kaedinger"><img src="https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white&style=flat-square" alt="Ko-fi"></a>
</p>

---

Five apps for Unraid. One keeps the boot stick safe, two keep sleeping disks asleep, two let Claude Code work on the server without letting it loose.

## Keeping the boot stick safe

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/kaedinger/unflash"><img src="https://raw.githubusercontent.com/kaedinger/unflash/main/images/header.png" alt="Unflash" /></a>
      <p><b><a href="https://github.com/kaedinger/unflash">Unflash</a></b> checks the boot stick for silent damage - a file that changed while its date stayed the same - and keeps verified backups of it, on this server and on other computers. Damage comes as an alert the hour it happens, with a backup from before it at hand.</p>
      <p><a href="https://forums.unraid.net/topic/201788-plugin-unflash-boot-stick-safety-for-unraid/">Support</a></p>
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

## Keeping disks asleep

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/kaedinger/unwake"><img src="https://raw.githubusercontent.com/kaedinger/unwake/main/images/header.png" alt="Unwake" /></a>
      <p><b><a href="https://github.com/kaedinger/unwake">Unwake</a></b> keeps the directory trees of your user shares in RAM, so folder listings and name lookups don't wake a disk - not even after a backup pushed everything else out of memory. Replaces Dynamix Cache Directories.</p>
      <p><a href="https://forums.unraid.net/topic/201382-plugin-unwake-directory-caching-for-unraid-user-shares/">Support</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/kaedinger/unspin"><img src="https://raw.githubusercontent.com/kaedinger/unspin/main/images/header.png" alt="Unspin" /></a>
      <p><b><a href="https://github.com/kaedinger/unspin">Unspin</a></b> is rudimentary hotfile tiering: it moves hot files from the array to the cache and leaves cold ones to the mover. It also tells you which program, container, VM or SMB client spun up each disk, and never spins one up itself.</p>
      <p><a href="https://forums.unraid.net/topic/198091-plugin-unspin-rudimentary-hot-file-tiering-for-unraid/">Support</a></p>
    </td>
  </tr>
</table>

## Claude Code, in a box

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/kaedinger/unbox"><img src="https://raw.githubusercontent.com/kaedinger/unbox/main/images/header.png" alt="Unbox" /></a>
      <p><b><a href="https://github.com/kaedinger/unbox">Unbox</a></b> is the plugin: it creates and manages sandboxes and, when a task needs it, gives a single one root access to the server, with every action approved in Remote Control.</p>
      <p><a href="https://forums.unraid.net/topic/201489-plugin-unbox-a-sandboxed-claude-code-for-unraid/">Support</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/kaedinger/unbox-sandbox"><img src="https://raw.githubusercontent.com/kaedinger/unbox-sandbox/main/images/header.png" alt="unbox-sandbox" /></a>
      <p><b><a href="https://github.com/kaedinger/unbox-sandbox">unbox-sandbox</a></b> is the container: on every start it firewalls itself against the LAN, drops the capability to change that, and only then starts Claude, unprivileged and without permission prompts.</p>
      <p><a href="https://forums.unraid.net/topic/201453-support-kaedinger-unbox-sandbox-claude-code-unattended/">Support</a></p>
    </td>
  </tr>
</table>

## Installing

In Community Applications, search for the app's name and click Install.

## Thank you!

If one of these saves you some spin-ups, hours recreating your system because of a failed boot stick or just some time by letting you work more efficiently, you can [buy me a coffee on Ko-fi](https://ko-fi.com/kaedinger).
