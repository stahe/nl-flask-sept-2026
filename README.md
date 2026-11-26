# Stapsgewijze inleiding tot het webframework [Flask]

**Cursus en code (september 2026)**: 👉 **[https://stahe.github.io/nl-flask-sept-2026/](https://stahe.github.io/nl-flask-sept-2026/)**

## Overzicht

Deze cursus is een stapsgewijze handleiding voor het bouwen van een MVC-webapplicatie met het framework **Flask** (Python). De HTML-pagina's worden door de server gegenereerd met **Jinja2**-views, zonder JavaScript-framework aan de clientzijde.

Hij volgt op de cursus [Stapsgewijze inleiding tot het webframework [Spring MVC](https://stahe.github.io/nl-springmvc-sept-2026/)] en volgt exact dezelfde opbouw. Die cursus volgde zelf weer op de cursussen [ASP.NET Core MVC](https://stahe.github.io/nl-aspnetcoremvc-sept-2026/) en [NestJS](https://stahe.github.io/nl-nestjs-html-sept-2026/). De voorbeelden hebben dezelfde nummers en behandelen dezelfde onderwerpen: een lezer die een van deze cursussen kent, kan de frameworks voorbeeld voor voorbeeld vergelijken.

De cursus bestaat uit twee delen:

- **28 korte voorbeelden**, elk gericht op een specifiek concept:
  - acties, routing, responses en redirects;
  - parameterbinding en validatie (Pydantic);
  - Jinja2-views, templates en macro's;
  - WTForms-formulieren, het patroon Post/Redirect/Get en CSRF-bescherming;
  - internationalisering;
  - gegevensbereiken;
  - levenscyclus van een aanvraag;
  - JWT-authenticatie, rollen en CAPTCHA;
  - gelaagde architectuur met SQLAlchemy en MySQL.
- **Een volledige casus**: *RdvMedecins*, een applicatie voor het plannen van afspraken voor een medische praktijk. Ze kent drie gebruikersrollen (beheerder, artsen, patiënten), werkt in het Frans en Engels en is beveiligd tegen bots. Alle bestanden worden in de cursus toegelicht.

## Technologieën

Python 3.12+ · Flask 3.1 · Jinja2 · Werkzeug · Flask-WTF / WTForms · Pydantic · SQLAlchemy 2.1 · PyMySQL · PyJWT · bcrypt · Babel · waitress · Bootstrap 5.3 · MySQL 8 / MariaDB

## Vereisten

- Python 3.12 of nieuwer;
- Visual Studio Code, met de extensie „Python” van Microsoft;
- MySQL 8 (bijvoorbeeld met Laragon onder Windows) of MariaDB;
- curl.

Installatie-instructies voor deze hulpmiddelen staan in de bijlagen van de cursus.

## Inhoud van de coderepository

- `examples/`: de 28 voorbeelden, elk een kleine Flask-applicatie (poort 5000);
- `rdvmedecins2-flask/`: de casus (poort 8081), met zijn SQL-script en `README.md`;
- `directory.txt`: de volledige directorystructuur.

## Auteur

De code en de cursus zijn volledig geschreven door **Claude**, de AI van Anthropic en **enige auteur**, in opdracht van Serge Tahé.
