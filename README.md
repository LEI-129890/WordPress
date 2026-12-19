# WordPress – CV de Rafael Balão (129890)

Ficha laboratorial nº 6 de Engenharia de Software (Iscte-IUL, 2026/2027), parte C:
aplicação multi-contentor com **WordPress**, **MySQL** e **phpMyAdmin**, configurada com Docker Compose.
O site WordPress contém o meu CV.

## Estrutura

```
WordPress/
|-- docker-compose.yml   <- os 3 contentores e a rede "back"
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados wordpress
|-- wp-content/          <- temas, plugins e uploads
`-- README.md
```

## Como executar

1. Criar, ao lado do `docker-compose.yml`, um ficheiro `.env` com:
   ```
   MYSQL_ROOT_PASSWORD=antonio2
   MYSQL_USER=wp_user
   MYSQL_PASSWORD=wp_password
   ```
2. Arrancar os contentores:
   ```
   docker compose up -d
   ```
   Na primeira execução, o MySQL importa automaticamente `db/backup.sql`.

## Acessos

| Serviço | Endereço | Utilizador | Password |
|---|---|---|---|
| WordPress (site) | http://localhost (porta **80**) | – | – |
| WordPress (administração) | http://localhost/wp-admin | `rafael129890` | `Cv129890-gHNAGfHUUP` |
| phpMyAdmin | http://localhost:8081 (porta **8081**) | `root` | `antonio2` |

## Como foram obtidos os ficheiros

```
docker exec <ID_contentor_MySQL> mysqldump -uroot -pantonio2 --single-transaction --set-gtid-purged=OFF wordpress > db/backup.sql
docker cp <ID_contentor_wordpress>:/var/www/html/wp-content ./wp-content
```
