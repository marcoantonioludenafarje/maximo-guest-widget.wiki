# Widget

El widget de Maximo Guest (en adelante Widget) es la manera de pagar con tarjeta  y este puede ser incrustado en cualquier sitio Web.
* API_DEV=http://maximo-api.herokuapp.com/api/v1

## ¿Cómo incrustar el Widget de Maximo?

### El script

Lo primero que debes hacer es agregar el elemento `<form>` tag con el identificador `maximo-widget` de tu sitio web. Y luego el `script` del widget de Maximo antes de culminar el `</body>`.

**Ejemplo:**

```html
<body>
    <form id="maximo-widget" action="/guest/payment" method="post" publicKey="public_key" amount=15.32 currency="PEN">
    </form>
    <script src="https://maximo-widget.s3.amazonaws.com/widget.js"></script>
</body>
```

### Los atributos del widget

* La llave pública para permitir el acceso a su widget es necesario que la obtenga desde su dashboard administrativo.Es requerido.* WEB_DEV=https://maximo-web.herokuapp.com/login


* La moneda por el momento permitida a nivel de esta versión del widget son : ["PEN"]. Es requerido

* El metodo solo soporta value  `post`.Es requerido.

### Ejecutar el Widget

Como paso final es necesario ejecutar el Widget para que este pueda funcionar con el `token` proporcionado, como se muestra en el siguiente ejemplo.

**Ejemplo:**

```html
<script>
  window.Maximo.run();
</script>
```
Si el proyecto es un MVC,  el formulario actuará con el comportamiento regular .Y un redireccionamiento con el `POST` sobre la ruta del `action` donde se este ejecutando el widget.
Si desea desabilitar este comportamiento.Entonces, puede utilizar la opcion del callback. Proximamente disponible en el v2.

**Ejemplo:**

```html
<script>
    window.Maximo.run({callbackMethod:(ev)=>{console.log(ev)}})
</script>
```

### En el controlador (servidor)

En el controller de su backend, debe de consumir nuestro servicio , usando de input su
private_key (propocionada desde la web administrativa) y su token (enviado por el widget desde el formulario).

```javascript
 let private_key = 'my_private_key'
 let respuesta = await axios.post(`${process.env.API_URL}/guest-payment/generate-payment`, {
            "private_key": private_key,
            "guest_payment_token": token
 })
```
 
### En el dashboard de Maximo
Pueden visualizar en la seccion "REPORTES Y FINANZAS / mis ventas" , las ventas realizadas por este medio de pago .

