<div align="center">
  <a href="https://infradex.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Infradex" width="280">
    </picture>
  </a>

  <h3>Everything you rent and run, in one place</h3>

  <p>
    <a href="https://infradex.dev">Website</a>
    ·
    <a href="mailto:infradex@voir.dev?subject=Access%20to%20Infradex">Request access</a>
    ·
    <a href="https://infradex.dev/security">Security</a>
    ·
    <a href="https://github.com/VoirDev/infradex/issues/new/choose">Report a bug or suggest an idea</a>
  </p>
</div>

---

Infradex is an inventory of your servers, devices, databases, storage, software, domains and
credentials. Addresses, logins and notes are encrypted on your device, so our server cannot read them.

This repository is the public home of Infradex: what it is, how it protects your data, and the place for
issues and ideas. The code of the app is not public. The encryption is: it is a library of its own,
[Cloak](https://github.com/VoirDev/cloak), under the Apache 2.0 license.

![Home: what has expired, what needs updates or backups, projects, and what it all costs a month](images/home.png)

## What it answers

- **What needs attention?** Domains and keys about to expire, systems without updates, servers without a
  backup.
- **How do I connect?** The address, the user and the command to copy, on the server's own page.
- **What breaks if this goes down?** A project opens as a map: domain, app, database, server, account.
- **What does it all cost?** Prices by the hour, month or year, in any currency, brought to one month and
  one currency.

![A project as a map from its domains to its software, databases and servers](images/project.png)

<details>
<summary>A server's page</summary>

![A server: the SSH command, its users, what depends on it, the machine, backups and cost](images/server.png)

</details>

The screenshots show sample data.

## What our server can read

| Sealed: only you can read it | Open: our server can read it |
| --- | --- |
| Addresses, host names and ports | Names, descriptions, tags and projects |
| User names, passwords, tokens and keys | Provider, region, plan, versions and sizes |
| Everything inside a credential, its expiry dates too | Prices and payment dates |
| Notes | What links to what, and when it changed |

Your secrets open with a master password and a secret key made on your device. We never receive either, so
we cannot reset them: keep the emergency kit.

Cloak has not yet been reviewed by an outside cryptographer, and Infradex has had no penetration test. The
limits are described in full on the [security page](https://infradex.dev/security); the design is in Cloak's
[security model](https://github.com/VoirDev/cloak/blob/main/docs/security.md) and
[protocol](https://github.com/VoirDev/cloak/blob/main/cloak-protocol/PROTOCOL.md).

## Getting in

Infradex is open by invitation for now. Write to
[infradex@voir.dev](mailto:infradex@voir.dev?subject=Access%20to%20Infradex) from the address you want to sign
in with. The invitation comes there.

## Links

- App: [infradex.dev/dashboard](https://infradex.dev/dashboard)
- [Security](https://infradex.dev/security), [Privacy](https://infradex.dev/privacy),
  [Terms](https://infradex.dev/terms)
- Found a vulnerability? Write to us, not in an issue: [SECURITY.md](SECURITY.md)
- Anything else: [infradex@voir.dev](mailto:infradex@voir.dev)

Infradex is made by [Voir](https://voir.dev). The name, the logo, the texts and the pictures here are its
own, all rights reserved.
