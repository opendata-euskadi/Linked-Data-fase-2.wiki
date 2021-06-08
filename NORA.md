
# Vocabularios

## Vocabularios a cargar o activar en GraphDB
* [Vocabulario para la representación de datos de territorio (incluyendo divisiones administrativas) en España](http://vocab.linkeddata.es/datosabiertos/def/sector-publico/territorio/index-en.html). 
  * **Hay que activar la inferencia para esadm:pais subPropertyOf geoSparql:sfWithin** (Funcionara bien con el plugin GeoSPARQL?). Con OWL-Horst deberia ir bien.
* [GeoSPARQL](http://www.opengis.net/ont/geosparql). 
  * **Activar [GeoSPARQL plugin](https://graphdb.ontotext.com/documentation/standard/geosparql-support.html)**
* [Vocabulario para la representación de datos de un callejero](http://vocab.linkeddata.es/datosabiertos/def/urbanismo-infraestructuras/callejero/index-en.html).
* [Ontología para la representación de Objetos Geográficos](https://datos.ign.es/def/geo_core/index-es.html).
* NORA: una pequeña ontologia con algunas propiedades y clases nuevas, que importa a todas la anteriores.

## Otros vocabularios 
* [WGS84 Geo Positioning (geo)](https://lov.linkeddata.es/dataset/lov/vocabs/geo).
* [Linked Geo Data Ontology](https://lov.linkeddata.es/dataset/lov/vocabs/lgdo).
* [GeoNames Ontology](https://www.geonames.org/ontology/documentation.html).

* [Schema](https://schema.org/).
* [DBPedia](https://dbpedia.org/ontology/).

Parece que no existe el concepto de Territorio Histórico, igual hay que crearlo? wikiData si que lo tiene asi que no hace falta

# Enlaces

* Enlace principal a [Wikidata](https://query.wikidata.org/).
* [DBpedia](http://dbpedia.org/sparql) parece no funcionar con Silk (???), pero DBPedia tiene un enlace a wikidata.
* Enlaces fijos a meter manualmente (Principalmente a [URIs NTI](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2013-2380)): ver archivo `NORA-NTI-links.ttl`





