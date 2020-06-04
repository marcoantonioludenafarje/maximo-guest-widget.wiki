# Documentación de Maximo Pay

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
Se debe de agregar en el html, el  elemento <form> con el identificador maximo-widget de tu sitio web. Y posteriormente  script del widget de Maximo antes de cerrar el elemento </body>.

```html
<body>
    <form id="maximo-widget" action="/guest/payment" method="post" publicKey="public_key" amount=15.32 currency="PEN">
    </form>
    <script src="https://maximo-widget.s3.amazonaws.com/widget.js"></script>
</body>
```