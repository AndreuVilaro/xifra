# Xifra 1.0

Complement d’Excel per xifrar i desxifrar columnes de manera determinista, amb una contrasenya. El complement permet modificar el llibre o crear una còpia amb les columnes seleccionades.

## Web

https://andreuvilaro.github.io/xifra/

## Publicació

El directori `docs` conté el lloc estàtic i el manifest HTTPS preparat per a aquest repositori. A Settings → Pages, selecciona Deploy from a branch, main i /docs.

Per regenerar-lo, executa `npm ci` i `npm run pages`. Si canvia el domini, executa `npm run pages -- https://altre-domini/nom-repositori/`.

## Desenvolupament

Consulta LLEGEIX-ME.md i DEPENDENCIES.md. Requereix Node.js per al desenvolupament i la compilació. El complement allotjat es carrega des d’Excel per HTTPS.

Xifra redueix l’exposició de dades personals, però no certifica que un llibre sigui anònim. Revisa les dades conservades, capçaleres i formats abans de compartir.

## Instal·lació de proves

- Excel web: pujar docs/manifest.xml a través de Complements.
- Excel Windows: catàleg de carpeta compartida de confiança (proves). Desplegament corporatiu i Microsoft Marketplace requereixen passos diferents.

La publicació del web no instal·la automàticament el complement.
