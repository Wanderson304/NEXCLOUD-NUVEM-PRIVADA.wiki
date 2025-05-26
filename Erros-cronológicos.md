
[[Error:]] [How to update PHP to 8.x the right way?](https://help.nextcloud.com/t/how-to-update-php-to-8-x-the-right-way/167207) <br>
[[Error:]] [504 Gateway Timeout]() <br>
Verificar SE O ip DO BANCO ESTÁ correto no arquivo de configuração do NexCloud arquivo <br> 
vim /var/www/html/nextcloud/config/config.php As vezes pode ser permissão ou o selinux que está ativado. <br>

**Outros**

Log de erros
- cd /var/log/httpd/