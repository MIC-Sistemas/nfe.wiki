# Integração com MIC Sistemas - Recepção de XMLs da NF-e

## Objetivo
Definição de padrão de integração requerido pela MIC Sistemas para recepção de XMLs da NF-e  

## Detalhamento
A MIC Sistemas criou um padrão da API requerido para o cliente que deseja receber os XMLs da NF-e via integração.  

**O Cliente que deseja receber os XMLs via integração deverá construir uma API seguindo o seguinte padrão para que a aplicação da MIC possa se conectar e enviar os XMLs de forma automática.**  

Através dessa API REST, o cliente receberá os XMLs de NF-e, Eventos (Cancelamento, EPEC, CC-e) e Inutilização  referente à todas as unidades do grupo, no momento da autorização pela SEFAZ.  

### Autenticação via token
Requerido autenticação por token que será adquirido através do seguinte serviço utilizando o padrão **OAuth2 - Client Credentials**, indicado para integração entre sistemas. 
 ```
POST {{base_url}}/oauth2/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic dXNlcl9taWM6YWJjMTIz

grant_type=client_credentials
```
Exemplo da mesma requisição utilizando **curl**:
```
curl --request POST \
  --url  {{base_url}}/oauth2/token \
  --header 'Authorization: Basic dXNlcl9taWM6YWJjMTIz' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data grant_type=client_credentials
```
Obs.: O conteúdo acima (**dXNlcl9taWM6YWJjMTIz**) é o **usuário:senha** codificado em [Base64](https://www.base64encode.org/) (**user_mic**:**abc123**)

Retorno esperado no formato **JSON**.  

**access_token** - Token de acesso (**opaque** ou **jwt**) gerado para utilização na API.  
**token_type** - Tipo de token esperado é o **Bearer**.  
**expires_in** - Indica por quanto tempo o Token de Acesso é válido (em segundos).  
```
{
	"access_token": "yPoz7ycx-ORph8r_r-xOiR85wwA1ZQgzqgFpXNgDF6stntawWuJhIX8eW4yK5oBK9_25v0lQRDEQMF4krWmblF2LVEQ5hxXKXrmdxTCG_aA2D4nd06-h_yudzZYScMSC",
	"token_type": "Bearer",
	"expires_in": 1799
}
```
### Recurso de Recepção de XML
A API Rest receberá os XMLs gerados pela MIC Sistemas através do seguinte recurso.  
```
POST {{base_url}}/v1/nfe/xml
Authorization: Bearer yPoz7ycx-ORph8r_r-xOiR85wwA1ZQgzqgFpXNgDF6stntawWuJhIX8eW4yK5oBK9_25v0lQRDEQMF4krWmblF2LVEQ5hxXKXrmdxTCG_aA2D4nd06-h_yudzZYScMSC
Content-Type: multipart/form-data; boundary=WebAppBoundary

--WebAppBoundary
Content-Disposition: form-data; name="xml"; filename="nfe.xml"
Content-Type: text/xml

< nfe.xml
--WebAppBoundary--
```
Exemplo da mesma requisição usando curl
```
curl --request POST \
  --url {{base_url}}/v1/nfe/xml \
  --header 'Authorization: Bearer yPoz7ycx-ORph8r_r-xOiR85wwA1ZQgzqgFpXNgDF6stntawWuJhIX8eW4yK5oBK9_25v0lQRDEQMF4krWmblF2LVEQ5hxXKXrmdxTCG_aA2D4nd06-h_yudzZYScMSC' \
  --form 'xml=@"/nfe.xml"'
```
Resposta esperada
```
HTTP/1.1 200 
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 0
Date: Sun, 19 Feb 2023 21:13:36 GMT
Keep-Alive: timeout=60
Connection: keep-alive

<Response body is empty>

Response code: 200; Time: 128ms (128 ms); Content length: 0 bytes (0 B)
```

### Testes

Para testar se sua aplicação está seguindo o padrão proposto pela MIC Sistemas, indicamos utilizar o arquivo de importação do Postman:
[arquivo de importação do Postman](https://github.com/MIC-Sistemas/nfe/blob/master/API%20MIC%20Padrao.postman_collection.json)
