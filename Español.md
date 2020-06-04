# Documentación de Maximo Pay

Web administrativa
 *  desarrollo: [https://maximo-web.herokuapp.com/login](https://maximo-web.herokuapp.com/login)

Api de Maximo Pay:
 * desarrollo: [https://maximo-oauth.herokuapp.com/](https://maximo-oauth.herokuapp.com/)

## Configuración previa

Se debe crear un punto de venta tipo web.

![Creación de punto de venta web](https://res.cloudinary.com/ryuunofire/image/upload/v1590515608/maximo-pay/Screenshot_2020-05-26_M%C3%A1ximo_3.png)

Al crear el punto de venta tipo web se generar un código de referencia. Este código se usara para identificar al punto de venta en Maximo Pay.

![Codigo de referencia](https://res.cloudinary.com/ryuunofire/image/upload/v1590515425/maximo-pay/Screenshot_2020-05-26_M%C3%A1ximo_1.png)

Debe añadir las uris de redireccionamiento validos para su sistema, en desarrollo permite http y localhost, en producción solo puede ser https y dominios validos, estas uris deben ser las que se enviaran posteriormente en la implementación, de no añadirlas estas uris seran rechazadas.

![uris de redireccionamiento](https://res.cloudinary.com/ryuunofire/image/upload/v1591029725/maximo-pay/Screenshot_2020-06-01_M%C3%A1ximo.png)

## Implementación

### Autorización

Se debe añadir el boton de Maximo Pay.

![Boton Máximo Pay](https://res.cloudinary.com/ryuunofire/image/upload/v1590516260/maximo-pay/Screenshot_2020-05-26_M%C3%A1ximo_4.png)

Este botón debe redirigir a:
  * Desarrollo: https://maximo-oauth.herokuapp.com/authorize

Enviando los siguientes parametros por la url:
  * response_type: Debe ser code (requerido).
  * client_id: El codigo identificador del punto de venta(requerido).
  * redirect_uri: La uri de redirección a donde se enviara el código de acceso (requerido) (Previamente debe ser añadida en la configuración como uri de redireccionamiento válido).
  * scope: La información del usuario que se le podra solicitar, debe estar separado por ";" (opcional).
  * state: un codigo random que se utilizara para mantener el estado entre el request y el callback, se le debe devolver el mismo estado en el callback.

Codigos de scope

* user.profile: Acceso al perfil del usuario.
* user.maxicredits: Acceso a los maxicreditos del usuario.
* user.cards: Acceso a las tarjetas del usuario.

Ejemplo:

https://maximo-oauth.herokuapp.com/authorize?response_type=code&client_id=e43ecfqof6GpgTptoXqyTDVN0hVpleon&redirect_uri=https://maximo-web.herokuapp.com/maximo_pay/auth/maximo/callback&scope=user.profile;user.maxicredits&state=xyz

Al hacer click a Maximo Pay se le enviara al usuario a la pagina de login, donde ingresara sus datos de Máximo.

![Maximo Pay Login](https://res.cloudinary.com/ryuunofire/image/upload/v1590518536/maximo-pay/Screenshot_2020-05-26_M%C3%A1ximo_5.png)

Cuando el usuario haya iniciado sesión con Máximo se le redirigira al uri de redirección enviado adicionando los parametros de codigo (code) y el estado enviado (state)

Ejemplo:

https://maximo-web.herokuapp.com/maximo_pay/auth/maximo/callback?code=asdjafhakbcjankjsdnas&state=xyz

En caso de error se le enviara el error al callback

Ejemplo:

https://maximo-web.herokuapp.com/maximo_pay/auth/maximo/callback?error=access_denied&error_description=Solicitud%20Invalida&state=xyz

Códigos de error

* invalid_request: La petición esta enviando parametros invalidos o faltan algunos parametros.
* unauthorized_client: No tiene acceso a Maximo Pay
* access_denied: Se le deniega el acceso.
* unsupported_response_type: El response_type enviado no es soportado por el servidor.
* invalid_scope: El scope enviado no cumple con el formato requerido.
* server_error: Error en el servidor
* temporarily_unavailable: Temporalmente no esta funcionando el servicio.

Usando el código enviado al uri de redirección se debe solicitar el token de acceso usando el metodo POST y application/x-www-form-urlencoded a 
  * Desarrollo: https://maximo-oauth.herokuapp.com/tokens

y enviando por el Body los siguientes parametros
  * grant_type: Debe ser authorization_code
  * code: El código enviado al callback
  * redirect_uri: Debe ser el mismo redirect_uri enviado para autorizar al usuario.

Esto debe devolver un json similiar al siguiente

`
     {
       "access_token":"2YotnFZFEjr1zCsicMWpAA",
       "token_type":"JWT",
       "expires_in":3600,
       "refresh_token":"tGzv3JOkF0XG5Qx2TlKWIA"
     }
`

### Uso de los datos del cliente

Usando el token de acceso (access_token) devuelto en el paso anterior se puede solicitar la información al API REST de Maximo Pay

Para solicitar la información del perfil del usuario debe hacer una solicitud HTTP a
  * Desarrollo: https://maximo-oauth.herokuapp.com/users/profile

Se debe enviar el token de acceso del cliente por la cabecera en formato Bearer

Header Authorization: Bearer access_token

Get https://https://maximo-oauth.herokuapp.com/users/profile

Response:

`
{
  "email":"cdvillagomez27@gmail.com",
  "fullName":"Carlos Villagomez",
  "cellphone":"+51991783666",
  "documentType":"DNI",
  "documentCode":"73799657",
  "gender":"M",
  "department":"Lima",
  "province":"Lima",
  "district":"Chorrillos"
}
`

Para solicitar la información de los maxicreditos del usuario debe hacer una solicitud HTTP a
  * Desarrollo: https://maximo-oauth.herokuapp.com/users/maxicredits

Se debe enviar el token de acceso del cliente por la cabecera en formato Bearer

Header Authorization: Bearer access_token

Get https://https://maximo-oauth.herokuapp.com/users/maxicredits

Response:

`
[
  {
    "type":1,
    "amount":43,
    "name":"MAXIPAY"
  },
  {
    "type":2,
    "amount":0,
    "name":"MAXICASHBACK"
  }
]
`

Para solicitar la información de las tarjetas del usuario debe hacer una solicitud HTTP a
  * Desarrollo: https://maximo-oauth.herokuapp.com/users/maxicredits

Se debe enviar el token de acceso del cliente por la cabecera en formato Bearer

Header Authorization: Bearer access_token

Get https://https://maximo-oauth.herokuapp.com/users/cards

Response:

`
[
  {
    "alias":"prueba",
    "color":"c2",
    "isFavorite":false,
    "brand":"VISA"
  },
  {
    "alias":"Prueba",
    "color":"c2",
    "isFavorite":false,
    "brand":"MASTERCARD"
  }
]
`

Con todos los datos solicitados se debe generar una vista como la siguiente.

![Vista pago Maximo Pay](https://res.cloudinary.com/ryuunofire/image/upload/v1590520742/maximo-pay/Screenshot_2020-05-26_M%C3%A1ximo_6.png)

Para realizar el pago se debe enviar una solicitud HTTP a
  * Desarrollo: https://maximo-oauth.herokuapp.com/users/maxicredits

Se debe enviar el token de acceso del cliente por la cabecera en formato Bearer

Header Authorization: Bearer access_token

POST https://https://maximo-oauth.herokuapp.com/users/charges

Body:
`
{
  "amount": Monto de la transacción,
  "currency": Moneda de la transacción (Actualmente solo puede ser PEN),
  "card": Alias de la tarjeta (Solo se debe enviar si es un pago con tarjeta)
  "maxicredit_type": Tipo de maxicredito (Solo se debe enviar si es un pago con algun maxicredito (MaxiPay y Maxicashback))
}
`

Response:

`
{
  "message":"Pago exitoso.",
  "transaction":{
    "transaction_id":"000096",
    "amount":45,
    "cashback_percentage":0,
    "cashback_amount":0,
    "netAmount": 42.98,
    "createdAt": "2020-05-26T19:22:01.357Z",
    "commission_percentage":3.8,
    "commission_amount":2.02
  }
}
`

Api Error Response

En el caso de un error el api devolvera el status code del error y un mensaje

`
{
  "message": El motivo del error,
  "statusCode": El codigo HTTP del error,
}
`

## Demo

Para una demostración del funcionamiento puede ingresar a [https://maximo-web.herokuapp.com/maximo_pay](https://maximo-web.herokuapp.com/maximo_pay)

Cuenta de prueba

email: cdvillagomez27@gmail.com

pssw: 123123