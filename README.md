# Sonda externa

O GitHub Actions baixa diariamente às 08h17 de Brasília o índice público publicado em `https://art.raio.tech/alvos.txt` e verifica DNS, TLS e HTTP de cada endereço listado.

Se o índice falhar, vier vazio ou contiver linhas fora do formato esperado, a execução falha com aviso. As falhas usam as notificações padrão do GitHub Actions para o responsável pela execução.
