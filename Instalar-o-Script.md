1. Criar uma Pasta: 
 `/root/noticias em seu servidor com AzuraCast. `

2. Baixar o script noticias.sh para /root/noticias 
 `wget` 

3. Dar permissão para o arquivo: 
` chmod +x noticias.sh `

4. programar o crontab para baixar a noticia em áudio alguns minutos antes de tocar a playlist. No meu caso a playlist sempre é executada aos 15 minutos da hora, então programo o crontab para baixar aos 10 minutos da hora.  
cronta -e 
 `#baixa a noticia de hora em hora sempre aos 10 minutos da hora;`
 `10 * * * * /root/noticias/noticias.sh`



