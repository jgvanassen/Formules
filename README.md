# Formulebouwer – natuurkunde

Oefenapp voor het ombouwen van natuurkundeformules (VO, Nederland), in twee modi:
**meerkeuze** en **slepen** (onderdelen in de juiste volgorde zetten). Vier niveaus; niveau 4 bevat formules van minstens 5 letters.
E�n statisch bestand (`index.html`), geen build, geen API's, geen kosten, werkt op telefoon (aanraken) en computer (muis).

## Publiceren via Git + Cloudflare Pages
1. `git init && git add . && git commit -m "Eerste versie"` en push naar GitHub/GitLab.
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**, kies de repo.
3. Framework preset: **None** · Build command: *leeg* · Build output directory: `/`
4. Deploy. Elke `git push` publiceert daarna automatisch.

## Formules toevoegen
Bovenin het script staat de lijst `D`: `[niveau, naam, 'vergelijking', 'letter:betekenis|…', {letter:'omgebouwde formule'}]`.
Schrijf `*` voor ×, `/` voor breuk, `^2` voor kwadraat, `sqrt(...)` voor wortel, `pi` voor π, `rho`, `eta`, `DT`/`DE`/`Dt` voor ρ, η, ΔT, ΔE, Δt en `x_1` voor subscript.
De app controleert antwoorden door ze door te rekenen, dus elke gelijkwaardige juiste volgorde wordt goedgekeurd.
