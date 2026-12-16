<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Najova/.github/main/profile/najova-logo-dark.png">
  <img alt="Najova" src="https://raw.githubusercontent.com/Najova/.github/main/profile/najova-logo-light.png" width="260">
</picture>

Najova is a programming language for websites, Discord bots, games and tools. You write a page, the server behind it and the data it keeps in the same language, and when something is wrong, the error handler names the line and says what to change.

```
$let[basket;$list[0.10;0.20;19.99]]
$let[total;0]
$each[price;$!basket]
  $set[total;$!total + $!price]
$endeach
$print[Total: $!total]
```

That prints `Total: 20.29`. Numbers are exact by default, so money adds up to the cent.

Najova 1.0 is in testing. You can download the Release Candidate, or the Workbench Build where new features are tried first, from [najova.com/install](https://najova.com/install/). Both install with Najova IDE and run on Windows 10 and 11, and on Linux for hosting bots and websites. The [roadmap](https://najova.com/roadmap/) shows which goals are done and which are next.

## Links

- Website: [najova.com](https://najova.com)
- Download: [najova.com/install](https://najova.com/install/)
- Docs and guides: [docs.najova.com](https://docs.najova.com)
- Roadmap: [najova.com/roadmap](https://najova.com/roadmap/)

## Public repositories

These repositories are open source under Apache-2.0:

- [discord.naja](https://github.com/Najova/discord.naja), the extension for writing Discord bots in Najova
- [discord.naja-packages](https://github.com/Najova/discord.naja-packages), optional add-ons for it (XP and levels, moderation tools, welcome and rank cards)

Najova is made by MENZEEKO.
