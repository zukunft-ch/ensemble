<p align="center">
  <a href="https://collective.die-zukunft.ch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
      <img alt="ensemble: ein Zola-Theme für Vereine und Kollektive" src=".github/assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

Ein Zola-Theme für Vereine und Kollektive, die Statuten, Protokolle und Finanzen offen zeigen wollen. Es hat eine Seitenleiste, eine ruhige Darstellung für lange Texte, Statusmarken (Entwurf, beschlossen, ersetzt) und zeigt zu PDFs die SHA-256-Prüfsumme. In Gebrauch ist es auf [collective.die-zukunft.ch](https://collective.die-zukunft.ch).

## Einbinden

```sh
git submodule add https://github.com/zukunft-ch/ensemble.git themes/ensemble
```

In der `config.toml`:

```toml
theme = "ensemble"
compile_sass = true

[extra]
org_name = "Mein Verein"
org_subtitle = "Governance und Transparenz"
contact_email = "kontakt@example.org"
contact_city = "Basel, Schweiz"
nav_sections = [
  { key = "nav_governance", path = "/governance/", icon = "⚖️" },
  { key = "nav_minutes", path = "/minutes/", icon = "📋" },
]
```

Die Beschriftungen kommen aus `[translations]`. Welche Schlüssel nötig sind, steht in [`theme.toml`](theme.toml). Eine vollständige Konfiguration zeigt die [`config.toml` von collective.die-zukunft.ch](https://github.com/zukunft-ch/collective.die-zukunft.ch/blob/main/config.toml), die mit Zola 0.22.1 gebaut wird.

## Shortcodes

- `callout`: ein hervorgehobener Hinweis, mit optionalem `title` und `type`.
- `hash_verify`: zeigt die Prüfsumme aus `hash` an.
