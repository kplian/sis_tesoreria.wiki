Después de haber entregado el capital de acuerdo a todas las solicitudes, al _**personal**_ que se le entrego el efectivo debe presentar las facturas o recibos que se cancelaron con el mismo para que pueda reponerse el dinero y de esta manera siempre tener efectivo disponible.
Primero la persona a la que se le entrego el efectivo debe ingresar a **caja -> Solicitud de Efectivo sin detalle** del menú izquierdo, una vez presionado se visualizara la siguiente ventana.

![Registro de detalle solicitud de efectivo sin detalle](https://github.com/kplian/sis_tesoreria/blob/master/docs/Registro%20del%20Descargo%20por%20Parte%20del%20Cajero%20Sol%20de%20efectivo%20sin%20detalle.png)

Una vez encontrado el registro de la caja de la cual queremos registrar el descargo, se presiona la opción **Rendición Efectivo** se abrirá la siguiente pantalla.

![registro de descargo sol, sin detalle form nuevo](https://github.com/kplian/sis_tesoreria/blob/master/docs/Registro%20del%20Descargo%20por%20Parte%20del%20Cajero%20Sol%20de%20efectivo%20sin%20detalle%20nuevo.png)


En el menú superior de Rendición de debe presionar la opción **Nuevo** y se generara el siguiente formulario.

![registro de descargo cajero formulario de rendicion](https://github.com/kplian/sis_tesoreria/blob/master/docs/Registro%20del%20Descargo%20por%20Parte%20del%20Cajero%20Formulario%20de%20rendicion.png)

Cuando se abre un formulario para su llenado aparecen los siguientes campos:

En el área de _**Tipo:**_

* 	**Tipo Documento:** Permite definir si lo que justifica el gasto es una factura declarada o no, recibo, boleta u otro. En caso de factura se elige Compra con Crédito Fiscal.
* 	**Moneda:** Es posible seleccionar el tipo de moneda que se facturo en este caso bolivianos.
* 	**Fecha:** Se define al funcionario responsable del siguiente estado.
* 	**Autorización:** Se redacta el número de autorización de la factura.
* 	**Nit:** Se coloca el nit de la empresa que género la factura.
* 	**Razón Social:** Se ingresa el nombre de la empresa que género la factura.
* 	**Cuenta Bancaria:** Se elige el número de cuenta de donde se dispondrá el dinero de la caja.

En el parte de _**Datos Básicos:**_

* 	**Nro. Doc.:** Se registra el número de factura.
* 	**Código de Control:** Se ingresa el código de control de la factura.
* 	**Obs.:** Se agrega alguna observación de la factura.

En la sección de _**Detalle de Pago**_  va variando dependiendo el Tipo de Documento, en este caso como elegimos Compra con Crédito Fiscal los campos son los siguientes:

* 	**Monto:** Se ingresa el monto total de la factura.
* 	**Descuento:** En caso de haberse efectuado un descuento se lo registra.
* 	**Monto Neto:** Se registra el monto total de la factura con descuento incluido en caso de que haya alguno.
* 	**IVA:** El impuesto sobre el valor añadido el sistema lo calcula de manera automática depende el monto de la factura.
* 	**Liquido Pagado:** El sistema lo genera dependiendo del monto de la factura.

En caso de haber más de una factura se va presionando **Nuevo** para registrar cada una de las facturas o algún otro comprobante de pago. Una vez concluido con el registro de todos los comprobantes se procede a **Mandar a Revisión**, para esto en el menú presionamos >Mandar Revisión y nos generara una ventana de confirmación y presionamos **Sí** para continuar.

![registro de descargo mandar a revision](https://github.com/kplian/sis_tesoreria/blob/master/docs/Registro%20del%20Descargo%20por%20Parte%20del%20Cajero%20Mandar%20Revision.png)

 Después de confirmar se generara el siguiente formulario.

![registro de descargo mandar a revision form siguiente](https://github.com/kplian/sis_tesoreria/blob/master/docs/Registro%20del%20Descargo%20por%20Parte%20del%20Cajero%20Mandar%20Revision%20form%20siguiente.png)

Cuando se abre un formulario para su llenado aparecen los siguientes campos:
* 	**Siguiente Estado:** Permite definir lo que se hará en el siguiente estado en este caso revisión.
* 	**Depto.:** Es posible seleccionar el departamento que procesara la revisión.
* 	**Funcionario Resp.:** Se define al funcionario responsable del siguiente estado.
* 	**Proveído:** Se redacta una descripción de lo que se requiere del siguiente estado en este caso la revisión.

Una vez guardado el formulario pasa a estado de **Visto Bueno Facturas de Rendición**.
