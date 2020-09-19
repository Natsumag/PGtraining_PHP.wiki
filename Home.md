xamppの7.4.10 / PHP 7.4.10を使用

# データベース・サーバーのUTF-8化
my.cnf
> [client]
> character-set-server = utf8
> [mysqld]
> character-set-server = utf8
> skip-character-set-client-handshake
> [mysql]
> character-set-server = utf8