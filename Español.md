# Documentación de Maximo Guest

Web administrativa
 *  desarrollo: [https://maximo-web.herokuapp.com/login](https://maximo-web.herokuapp.com/login)

Api de Maximo Guest:
 * desarrollo: [http://maximo-api.herokuapp.com/api/v1](http://maximo-api.herokuapp.com/api/v1)

## Configuración previa

Se debe crear un punto de venta tipo web.

![Creación de punto de venta web](https://res.cloudinary.com/ryuunofire/image/upload/v1590515608/maximo-pay/Screenshot_2020-05-26_M%C3%A1ximo_3.png)

En mi Perfil , en la sección puntos de ventas .Podra visualizar 

![Listador de puntos de ventas](https://maximo-resources-public.s3.amazonaws.com/maximo-widget-documentation/comercio_seccion_punto_de_ventas.PNG)

Al hacer click en los tres puntos del punto de venta web .Podrá generar la
llave pública y privada , que será luego utilizada para exponer el formulario(frontend) y realizar efectivamente la transacción(backend).

![Generación de llaves públicas y privadas](https://maximo-resources-public.s3.amazonaws.com/maximo-widget-documentation/llaves_publicas_generadas.PNG)


## Implementación

### Widget
Se debe de agregar en el html, el  elemento <form> con el identificador maximo-widget de tu sitio web. Y posteriormente  script del widget de Maximo antes de cerrar el elemento <body>.

```html
<body>
    <form id="maximo-widget" action="/guest/payment" method="post" publicKey="public_key" amount=15.32 currency="PEN">
    </form>
    <script src="https://maximo-widget.s3.amazonaws.com/widget.js"></script>
</body>
```

![Boton Máximo Pay](https://res.cloudinary.com/ryuunofire/image/upload/v1590516260/maximo-pay/Screenshot_2020-05-26_M%C3%A1ximo_4.png)

Los atributos del form utilizaremos son los siguientes:

Enviando los siguientes parametros por la url:
  * id: Debe de ser "maximo-widget" (requerido).
  * action: La ruta a la cual hara el post request.Si utiliza callback puede tener este campo vacío.(requerido).
  * method: Único valor permitido es POST(requerido).
  * publickey: Llave pública generada desde el dashboard para la sucursal (requerido).
  * amount: Monto a cobrar por la pasarela (requerido).
  * currency: Moneda a cobrar el monto. Único valor permitido 'PEN'(requerido).

Para activar nuestro widget debe de ejecutarse el siguiente script.Se realizara el request post a la ruta definida en el action enviandose el token de la tarjeta.

```html
<script>
  window.Maximo.run();
</script>
```
Si desea habilitar los callbacks para un mejor control. Se puede realizar de la siguiente forma . Si se finaliza la tokenización de los datos de la tarjeta de forma correcta , se dara de output el token .Tener en cuenta que esta forma deshabilita el request post del formulario .

```html
<script>
    window.Maximo.run({callbackMethod:(ev)=>{console.log(ev)}})
</script>
```

### Controlador (SERVIDORES)
En el controller de su backend, debe de consumir nuestro servicio , usando de input su
private_key (propocionada desde la web administrativa) y su token (generado por el widget desde el formulario).

API_DEV=http://maximo-api.herokuapp.com/api/v1

```javascript
 let private_key = 'my_private_key'
 let respuesta = await axios.post(`${process.env.API_URL}/guest-payment/generate-payment`, {
            "private_key": private_key,
            "guest_payment_token": token
 })
```


## Demo

Puede realizar transacciones en nuestra haciendo click en REALIZAR PAGO [demo](https://maximo-web.herokuapp.com/guest/payment)

![Maximo Pay Login](https://maximo-resources-public.s3.amazonaws.com/maximo-widget-documentation/pasarela.PNG)

Puede utilizar la siguiente tarjeta para realizar transacciones correctas .

Nº de tarjeta : 5451 9515 7492 5480 
Fecha de vencimiento : 12/22
CVC: 123

Puede visualizar las transacciones realizadas ingresando a nuestro administrador  [https://maximo-web.herokuapp.com/login](https://maximo-web.herokuapp.com/login). Utilizando las siguientes credenciales

email: williansd555@gmail.com

pssw: maximo2019


![Dashboard Reporte](https://maximo-resources-public.s3.amazonaws.com/maximo-widget-documentation/ventas_reporte.PNG)

