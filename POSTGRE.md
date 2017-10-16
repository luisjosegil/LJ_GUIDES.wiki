https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-12-04



SELECT grid.t5
      ,min(t."time") AS min_time
--    ,array_agg(extract(min FROM t."time")) AS 'players_on' -- optional
      ,avg(t.players) AS avg_players
      ,avg(t.servers) AS avg_servers
FROM (
   SELECT generate_series(min("time")
                         ,max("time"), interval '5 min') AS t5
   FROM tbl
   ) grid
LEFT JOIN tbl t ON t."time" >= grid.t5
               AND t."time" <  grid.t5 +  interval '5 min'
GROUP  BY grid.t5
ORDER  BY grid.t5;



## INSTALLATION

sudo su - postgres

CREATE USER netik WITH PASSWORD '000000';
CREATE DATABASE Efinetika OWNER netik;

CREATE USER ljcd WITH PASSWORD '000000';
CREATE DATABASE KK OWNER ljcdi;

	If you get errors like:

	psql: FATAL:  Ident authentication failed for user "mypguser"

	edit pg_hba.conf in /etc/postgresql/X.Y/main/pg_hba.conf

	local   all         all                               trust     # replace ident or peer with trust
