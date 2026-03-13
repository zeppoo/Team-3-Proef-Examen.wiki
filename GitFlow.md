# Versiebeheer Workflow

## Branching Strategie
Onze werkwijze begon met het aanmaken van een nieuwe branch voor elke taak.  
Werk dat voltooid was of klaar was om getest te worden, werd uiteindelijk samengevoegd met de **Develop-branch**.  
De Develop-branch fungeerde als de centrale plek waar het werk van het hele team werd samengebracht en getest.

## Branch Naamgeving
Branches kregen namen volgens de volgende structuur:

`Naam-Taak`

Voorbeeld:
`Rein-UI-Menu`

Op deze manier was het duidelijk wie aan welk onderdeel werkte.

## Commits
We probeerden **minimaal één keer per dag** een commit te doen naar onze branch, tenzij er een probleem was dat dit verhinderde.

Commit berichten hielden we:
- Kort
- Duidelijk
- Beschrijvend genoeg om de wijziging te begrijpen

We gebruikten **geen strikte naamgevingsconventie voor commits**.  
Als een wijziging meer uitleg nodig had, gebruikten we de **beschrijving van de commit** om extra details te geven.

## Pull Requests
Wanneer een taak voltooid was:

1. Werd er een **Pull Request** aangemaakt.
2. Deze werd gericht naar de **Develop-branch**.
3. De **Git master (Rein)** controleerde de Pull Request.
4. Als alles in orde was, werd deze **gemerged in Develop**.

Daarnaast communiceerden we regelmatig persoonlijk over wat er werd gecommit en gepusht, zodat iedereen op de hoogte bleef.

## Conflict Oplossing
Wanneer er **merge conflicts** ontstonden, werden deze meestal opgelost door **Rein**, die binnen het project de rol van **Git master** had.

## Build Branch
De **definitieve versie van het project** werd later in een **aparte build-branch** geplaatst.  
Deze branch was onafhankelijk en werd alleen gebruikt voor stabiele builds.

## Werken met Grote Bestanden
Om problemen met grote bestanden te voorkomen:

- Committen we werk zodra een **specifiek onderdeel klaar was**
- Vermeden we het pushen van **onvoltooide of grote bestanden** waar mogelijk

De artiest probeerde meestal alleen **voltooid werk te pushen**, tenzij een ander teamlid het eerder nodig had.