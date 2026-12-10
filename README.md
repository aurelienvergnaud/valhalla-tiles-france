# Données routières Valhalla — France

Tuiles du moteur d'itinéraires [Valhalla](https://github.com/valhalla/valhalla) pour la France
métropolitaine, fabriquées chaque mois à partir de l'extrait OpenStreetMap de
[Geofabrik](https://download.geofabrik.de/europe/france.html) (workflow
`.github/workflows/build.yml`), pour un calcul d'itinéraire sans connexion sur téléphone.

Chaque [Release](../../releases) contient :

- `manifest.json` : version de Valhalla, date des données, taille et empreinte SHA-256 de
  l'archive complète et de chaque partie ;
- `france.tar.partNN.gz` : parties compressées de l'archive `valhalla_tiles.tar`
  (`tile_extract` de Valhalla), à décompresser et concaténer dans l'ordre.

Les deux dernières versions sont gardées.

## Licence

Données © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright), sous licence
[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Les tuiles sont une base de données
dérivée, diffusée sous la même licence. Le script de fabrication est sous licence MIT.
