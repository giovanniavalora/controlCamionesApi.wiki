## Respaldar Base de Datos
Recuerde respaldar la base de datos antes de cualquier acción con:
* `docker exec -t docker_db_1 pg_dumpall -c -U ohl > dump_$(date +%Y-%m-%d_%H_%M_%S).sql`

para reducir el tamaño del sql se puede generar un comprimido:
* `docker exec -t docker_db_1 pg_dumpall -c -U ohl | gzip > ./dump_$(date +"%Y-%m-%d_%H_%M_%S").gz`

## Restaurar Base de Datos
* `cat your_dump.sql | docker exec -i your-db-container psql -U postgres`

para restaurar un sql comprimido:
* `gunzip < backup/daily/ohlcamiones-20200816-072822.sql.gz | docker exec -i docker_db_1 psql -U ohl -d ohlcamiones`