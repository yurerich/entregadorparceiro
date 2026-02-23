
Documentação API BuckPay
header user-agent "Buckpay API" 
​
POST /v1/transactions
Nome
Obrigatório
Tipo
Descrição
external_id
Sim
String
Identificador externo
payment_method
Sim
String
O valor precisa ser “pix”
amount
Sim
Number
Valor em centavos
buyer
Sim
Object
↳    name
Sim
String
Nome e Sobrenome separado por espaço. Também necessário para o envio à UTMify
↳    email
Sim
String
E-mail tradicional. Também necessário para o envio à UTMify
↳    document
Não
String
CPF sem pontos nem hífens
↳    phone
Não
String
Telefone com 55 na frente, sem espaços ou hífens
product
Não
Objeto
↳    id
Sim
String ou null
Enviado para a UTMify
↳    name
Sim
String ou null
Enviado para a UTMify
offer
Não
Objeto
↳    id
Não
String ou null
Enviado para a UTMify
↳    name
Não
String ou null
Enviado para a UTMify
↳    quantity
Não
Number ou null
Enviado para a UTMify
tracking
Não
Objeto
↳    ref
Não
String ou null
↳    src
Não
String ou null
↳    sck
Não
String ou null
↳    utm_source
Não
String ou null
↳    utm_medium
Não
String ou null
↳    utm_campaign
Não
String ou null
↳    utm_id
Não
String ou null
↳    utm_term
Não
String ou null
↳    utm_content
Não
String ou null
É necessário passar o header Authorization no formato “Bearer <token>” para realizar a chamada.
Enviar duas requisições com o mesmo external_id gerará duas transações com o mesmo external_id, acarretando em erros na chamada GET /transactions/external_id.
Retorno:
Status 200
​
 Gerar um qrcode baseado no pix.code funciona
Erros de validação serão retornados com status 400 no seguinte formato:
​
Erros de autenticação serão retornados com status 401
​
Erros ao chamar a adquirente ou erros inesperados serão retornados com status 500
GET /v1/transactions/external_id/:external_id
Busca detalhes da transação
Retorno:
​
Webhooks
Webhook de venda pendente
​
Webhook de venda paga
​
