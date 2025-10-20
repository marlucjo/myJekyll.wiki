[Ejecutar postgres sin instalación](https://share.google/Gmx5WPd3ikGU3bjcx)

# Descargando PostgreSQL

El primer paso es descargar los binarios de PostgreSQL. En general, PostgreSQL se puede descargar desde [postgresql.org](https://www.postgresql.org/download/windows/). Sin embargo, la página web oficial de la comunidad solo aloja el instalador para Windows. Los paquetes solo de binarios están disponibles en la página web comercial de EnterpriseDB.

Puedes descargar los binarios de PostgreSQL desde la [página web de EnterpriseDB](https://www.enterprisedb.com/download-postgresql-binaries).

# Extrayendo los binarios de PostgreSQL

El siguiente paso es extraer el archivo descargado en un directorio de tu elección. Ten en cuenta que este es el directorio desde el que se ejecutará el servidor PostgreSQL.

# Inicializando la base de datos PostgreSQL



Antes de poder iniciar el servidor PostgreSQL, necesitas inicializar la base de datos. Para ello, abre una terminal y navega hasta el directorio donde extrajiste los binarios de PostgreSQL.

A continuación, ejecuta el siguiente comando para inicializar la base de datos:

``cmd.exe``

``.\bin\initdb.exe -D data -U postgres -W -E UTF8 -A scram-sha-256``
