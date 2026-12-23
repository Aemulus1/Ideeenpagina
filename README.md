# Ideeënpagina

Een eenvoudige pagina om ideeën voor creatieve projecten en onderwijsposts te verzamelen en uit te werken. Iedereen kan de pagina bekijken; alleen de eigenaar van deze repo voegt ideeën toe.

## Hoe het werkt

- `index.html` is de pagina zelf (HTML, CSS en JavaScript in één bestand, geen dependencies).
- `ideas.json` is de database: een lijst met ideeën die de pagina inlaadt en toont.

## Online zetten met GitHub Pages

1. Maak een nieuwe publieke repo, bijvoorbeeld `ideeen`.
2. Upload `index.html`, `ideas.json` en dit `README.md` naar de hoofdmap van de repo.
3. Ga in de repo naar **Settings → Pages**.
4. Kies bij **Build and deployment** voor **Deploy from a branch**, branch `main`, map `/ (root)`, en klik **Save**.
5. Na een minuutje staat de pagina op `https://<gebruikersnaam>.github.io/ideeen/`.

## Een idee toevoegen

Je hoeft `ideas.json` nooit handmatig te wijzigen. Je voert in de pagina in en de pagina werkt de JSON automatisch bij in GitHub. Daarvoor heeft de pagina één keer toestemming nodig om in deze repo te schrijven:

1. Ga op GitHub naar **Settings → Developer settings → Personal access tokens → Fine-grained tokens** en maak een token dat alleen toegang heeft tot deze ene repo, met **Contents: Read and write**.
2. Open de pagina, klik op **Beheer** en vul je gebruikersnaam, repo-naam en dat token in. Het token wordt alleen in je eigen browser bewaard, nooit in de code of in `ideas.json`.
3. Voer een idee in en bewaar het. De pagina schrijft het automatisch weg naar `ideas.json` in GitHub, en daarna ziet iedereen het.

Bezoekers zien alleen de gepubliceerde ideeën. Zonder token kunnen zij niets wijzigen of publiceren.

Eén idee in `ideas.json` ziet er zo uit:

```json
{
  "id": "voorbeeld-1",
  "title": "Titel van het idee",
  "notes": "Korte uitwerking van het idee.",
  "category": "Creatief project",
  "status": "Idee",
  "link": "",
  "pinned": false,
  "created": "2026-12-22"
}
```

Categorieën: `Creatief project`, `Onderwijspost`, `Overig`.
Statussen: `Idee`, `In uitwerking`, `Klaar`, `Gearchiveerd`.
