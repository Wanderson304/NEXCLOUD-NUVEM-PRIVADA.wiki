**Instalação**

[Como instalar o Nextcloud no CentOS 9](https://gist.github.com/oralinnet/c4f2c82699bad884067b6303bad112cb) - [[2025]] <br>
[How to Install Nextcloud on CentOS 9](https://www.putorius.net/how-to-install-nextcloud-on-centos-9.html) - [[2025]] <br>

Observações:

Liberar acesso externo ao banco de dados <br>

[How to enable Remote access to your MariaDB/MySQL database on Ubuntu Bionic or MariaDB < v10.6](https://webdock.io/en/docs/how-guides/database-guides/how-enable-remote-access-your-mariadbmysql-database?srsltid=AfmBOoosrOYRuGTt3kSELVigYKDbpCaWHvsvv2P-BFz5vY6nqNx9NdDe) - [[TOP]]<br>
[Mariadb remote access mysql server remote access allow multiple IP to access](https://www.youtube.com/watch?app=desktop&v=8EaiHLtVn7Q) <br>

Até a data de 04/2025 o arquivo de configuração para liberar o acesso remoto no servidor é: <br>
[[Obs:]] Recomenda liberar acesso para rede interna <br>
```
vim /etc/my.cnf.d/mariadb-server.cnf 
```

O comando para liberar acesso externo ao banco maria db é: <br>
[[Obs:]] Recomenda sempre liberar na rede interna

```
GRANT ALL ON nome_do_banco.* to 'nome_usuario'@'%' IDENTIFIED BY 'senha_usuuariol' WITH GRANT OPTION; 
FLUSH PRIVILEGES;
```

**Outros**

[???]() <br>
