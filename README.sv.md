# [giscus][giscus]

Ett kommentarsystem som drivs av [GitHub Discussions][discussions]. Låt
besökare kommentera och reagera på din webbplats via GitHub! Inspirerat av
[utterances][utterances].

- [Öppen källkod][repo]. 🌏
- Ingen spårning, inga annonser, alltid gratis. 📡 🚫
- Ingen databas behövs. All data lagras i GitHub Discussions. :octocat:
- Stöd för [anpassade teman][creating-custom-themes]! 🌗
- Stöd för [flera språk][multiple-languages]. 🌐
- [Omfattande konfigurationsmöjligheter][advanced-usage]. 🔧
- Hämtar automatiskt nya kommentarer och redigeringar från GitHub. 🔃
- Kan [drivas på egen server][self-hosting]! 🤳

> **Obs!**
> giscus är fortfarande under aktiv utveckling. GitHub utvecklar också
> fortfarande Discussions och dess API. Därför kan vissa funktioner i giscus
> ändras eller sluta fungera över tid.

## Så fungerar det

När giscus läses in används [GitHub Discussions sök-API][search-api] för att
hitta diskussionen som hör till sidan utifrån en vald mappning (URL,
`pathname`, `<title>` osv.). Om ingen matchande diskussion hittas skapar
giscus-roboten automatiskt en diskussion första gången någon kommenterar eller
reagerar.

För att kommentera måste besökare godkänna att [giscus-appen][giscus-app]
[publicerar åt dem][authorization] via GitHubs OAuth-flöde. Besökare kan också
kommentera direkt i GitHub-diskussionen. Kommentarerna kan modereras på GitHub.

[giscus]: https://giscus.app
[discussions]: https://docs.github.com/en/discussions
[utterances]: https://github.com/utterance/utterances
[repo]: https://github.com/giscus/giscus
[advanced-usage]: https://github.com/giscus/giscus/blob/main/ADVANCED-USAGE.md
[creating-custom-themes]: https://github.com/giscus/giscus/blob/main/ADVANCED-USAGE.md#data-theme
[multiple-languages]: https://github.com/giscus/giscus/blob/main/CONTRIBUTING.md#adding-localizations
[self-hosting]: https://github.com/giscus/giscus/blob/main/SELF-HOSTING.md
[search-api]: https://docs.github.com/en/graphql/guides/using-the-graphql-api-for-discussions#search
[giscus-app]: https://github.com/apps/giscus
[authorization]: https://docs.github.com/en/developers/apps/identifying-and-authorizing-users-for-github-apps

<!-- configuration -->

Om du använder giscus får du gärna [stjärnmarkera 🌟 giscus på GitHub][repo]
och lägga till ämnet [`giscus`][giscus-topic] i ditt
[kodförråd][topic-howto]! 🎉

## Avancerad användning

Du kan lägga till fler inställningar (t.ex. tillåtna ursprung) genom att följa
[guiden för avancerad användning][advanced-usage].

Om du vill använda giscus med React, Vue eller Svelte kan du läsa om
[komponentbiblioteket för giscus][giscus-component].

## Migrering

Om du tidigare har använt andra system som bygger på GitHub Issues (t.ex.
[utterances][utterances] eller [gitalk][gitalk]) kan du
[konvertera befintliga issues till diskussioner][convert]. Kontrollera efter
konverteringen att mappningen mellan diskussionstitlarna och sidorna stämmer.
Därefter använder giscus automatiskt diskussionerna.

## Webbplatser som använder giscus

- [laymonage.com][laymonage-website]
- [os.phil-opp.com][os-phil-opp]
- [Stats and R][statsandr]
- [Tech Debt Burndown Podcast][techdebtburndown]
- [**och många fler!**][giscus-topic]

## Bidra

Se [CONTRIBUTING.md][contributing]

[giscus-component]: https://github.com/giscus/giscus-component
[repo]: https://github.com/giscus/giscus
[giscus-topic]: https://github.com/topics/giscus
[topic-howto]: https://docs.github.com/en/github/administering-a-repository/classifying-your-repository-with-topics
[advanced-usage]: https://github.com/giscus/giscus/blob/main/ADVANCED-USAGE.md
[utterances]: https://github.com/utterance/utterances
[gitalk]: https://github.com/gitalk/gitalk
[convert]: https://docs.github.com/en/discussions/managing-discussions-for-your-community/moderating-discussions#converting-an-issue-to-a-discussion
[laymonage-website]: https://laymonage.com/posts/giscus
[os-phil-opp]: https://os.phil-opp.com
[statsandr]: https://statsandr.com
[techdebtburndown]: https://techdebtburndown.com
[contributing]: https://github.com/giscus/giscus/blob/main/CONTRIBUTING.md

<!-- end -->

---

Den här README-filen finns på följande språk:

- [&lrm;العربية](README.ar.md)
- [Беларуская](README.be.md)
- [български](README.bg.md)
- [Català](README.ca.md)
- [Čeština](README.cs.md)
- [Dansk](README.da.md)
- [Deutsch](README.de.md)
- [English](README.md)
- [Esperanto](README.eo.md)
- [Español](README.es.md)
- [Euskera](README.eu.md)
- [فارسی](README.fa.md)
- [Français](README.fr.md)
- [Ελληνικά](README.gr.md)
- [Srpsko-Hrvatski (BCMS)](README.hbs.md)
- [עברית](README.he.md)
- [Magyar](README.hu.md)
- [Indonesia](README.id.md)
- [Italiano](README.it.md)
- [日本語](README.ja.md)
- [ភាសាខ្មែរ](README.kh.md)
- [한국어](README.ko.md)
- [Nederlands](README.nl.md)
- [Polski](README.pl.md)
- [Português](README.pt.md)
- [Română](README.ro.md)
- [Русский](README.ru.md)
- [Svenska](README.sv.md)
- [ภาษาไทย](README.th.md)
- [Türkçe](README.tr.md)
- [Українська](README.uk.md)
- [O'zbek](README.uz.md)
- [Tiếng Việt](README.vi.md)
- [简体中文](README.zh-CN.md)
- [香港繁體](README.zh-HK.md)
- [繁體中文](README.zh-TW.md)

[![Powered by Vercel](public/powered-by-vercel.svg)][vercel]

[vercel]: https://vercel.com/?utm_source=giscus&utm_campaign=oss
