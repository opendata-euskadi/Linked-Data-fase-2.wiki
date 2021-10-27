# Datasets a convertir a Linked Data

([Ver hitos](https://github.com/opendata-euskadi/Linked-Data-fase-2/milestones))

* [NORA](https://www.eustat.eus/productosServicios/idioma_c/kale_formu.html).
* Directorio.
* Udalmap, ELI, DCATs Open Data Euskadi, Euskera, etc.

# Politica de URIs

[LOD Euskadi](https://opendata.euskadi.eus/lod/-/linked-open-data/). 

NOTA: Los enlaces de esa página no apuntan a los documentos SKOS con sectores, dominios etc. de la NTI. Los documentos se encuentran en:
* [Sectores](https://github.com/opendata-euskadi/SKOS-taxonomies/blob/master/sectores-nti/skosnti.rdf).
* [Dominios](https://github.com/opendata-euskadi/SKOS-taxonomies/tree/master/sectores-dominio).
* [Temas y subtemas](https://github.com/opendata-euskadi/SKOS-taxonomies/tree/master/temas-subtemas). 

# Estructura de Metadatos

Seguir el modelo de Linked Data Fase 1: [Ejemplo](https://github.com/opendata-euskadi/LOD-datasets/blob/master/calidad-aire-en-euskadi-2017/DCAT-LinkedData.ttl).

# SPARQL endpoints para enlazar

[SPARQLES Availability](https://sparqles.ai.wu.ac.at/availability).

# Ficha datasets

En este repositorio, cada dataset tiene una ficha (`DATASET.md`) en la carpeta correspondiente, con una descripción y detalles técnicos:

* Ficha técnica:
  * Nombre: nombre del dataset
  * URI Named Graph: URI del Named Graph, basada en la [especificación Open Data Euskadi](https://opendata.euskadi.eus/lod/-/linked-open-data/).
  * URI Named Graph links: URI del Named Graph que contiene los enlaces a datasets externos (Normalmente owl:sameAs).
  * URI Named Graph ontologias: URI del Named Graph que contiene las ontologias del dataset. Normalmente ni siquiera existirá, salvo por ejemplo necesidad de activar la inferencia.
  * Origen: URL del origen de los datos.
  * DCAT/Metadatos: todos los Datasets vienen de Open Data Euskadi (Si el Dataset no existe en Open Data Euskadi, se crea), asi que hay señalar la URL del archivo DCAT y los triples que hay que cambiar para añadir la URI del Named Graph.
  * Prototipo: un archivo TTL que contiene el modelado abstracto que luego la conversión parametriza.
  * Patrón de URIs: El patrón de URIs que se va seguir, basado en la [especificación Open Data Euskadi](https://opendata.euskadi.eus/lod/-/linked-open-data/).
    * [Sector](https://github.com/opendata-euskadi/SKOS-taxonomies/tree/master/sectores-nti), en inglés.
    * [Domain](https://github.com/opendata-euskadi/SKOS-taxonomies/tree/master/sectores-dominio), en inglés.
    * ClassName, en inglés.
    * Identifier: identificador en inglés (Normalmente viene del Dataset de origén).
  * Enlaces a/desde otros datasets: relaciones con otros datasets del Triple Store. 
  * Notas: cualquiera anotacion importante
* Ontologías: ontologías usadas.
* Consultas SPARQL: lista de consultas SPARQL comentadas.

La información incompleta se pone en **negrita**.
