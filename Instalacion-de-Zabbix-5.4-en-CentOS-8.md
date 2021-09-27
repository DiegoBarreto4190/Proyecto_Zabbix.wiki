# Configuracion basica del Firewall:
## Instalar firewalld:
	dnf install firewalld -y
La configuración básica del _firewalld_ permite conexiones por ssh.
## Iniciar firewalld:
	sudo systemctl start firewalld
Con _systemctl status firewalld_ verificamos el estado.

![Firewalld status](https://lh3.googleusercontent.com/keep-bbsk/AGk0z-NG3u-qyqI3dvKQAVzDIcRioZHov7trkRt9QnuIikxv2eqTcnVJr-ihK2DlCixZyJ6iMTcMrjaiB-Cendy5W7hzOGCvbBRplJjN_g=s512)
## Añadir el servicio http:
	firewall-cmd --permanent --add-service=http
## Reiniciar:
	firewall-cmd --reload
# Instalar Apache:
	sudo dnf install httpd
	sudo systemctl enable httpd
	sudo systemctl start httpd
Con _systemctl status httpd_ verificamos el estado.
# Instalar PostgreSQL 13:
## Añadir repositorio PostgreSQL 13:
	sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
Con _dnf repolist_ verificamos si se instaló el repositorio de PostgreSQL (pgdg13).

## Deshabilitar el módulo PostgreSQL incorporado:
	sudo dnf -qy module disable postgresql
## Instalar server PostgreSQL 13:
	sudo dnf install -y postgresql13-server
## Iniciar base de datos:
	sudo /usr/pgsql-13/bin/postgresql-13-setup initdb
## Editar el archivo _pg_hba.conf_:
En este archivo se encuentran los permisos de conectividad de la base de datos, es decir, quien se puede conectar y quien no:

	vi /var/lib/pgsql/13/data/pg_hba.conf

![pg_hba.conf](https://lh3.googleusercontent.com/keep-bbsk/AGk0z-PNkTPsrKo_Qi-W2VYqdhLoAq9Oz6PYgltaPocxkxOZuqNdFVvF_wHn0HCx8X9jcqFH2b59ZwUDBIAPLBPgbYoB2ELxWc4bhKn87w=s512)