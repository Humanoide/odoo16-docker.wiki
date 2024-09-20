Par poder controlar pagarés o confiurming recibidos en cartera, procedemos de la siguiente manera:

Instalamos el módulo account_payment_promissory_note

https://github.com/OCA/account-payment

Creamos una cuenta 431001 PAGARÉS EN CARTERA , que será de activos circulantes y SI CONCILIABLE

Creamos un diario para registrar la llegada del pagaré o confirming y marcar la factura como pagada:
*  NOMBRE: PAGARES EN CARTERA
*  CUENTA: 431001
* CUENTAS DE COBROS Y PAGOS PENDIENTES: 431001
* TIPO DE DIARIO: banco

Cuando llega el pagaré o confirming que paga una factura se paga con el diario PAGARES EN CARTERA, se marca la casilla PAGARÉ y se pone el vencimiento.

La factura aparecerá como pagada y el saldo de cliente se va a la cuenta 431001.

Para controlar los pagarés o confirming que van a vencer, vamos a la pantalla de apuntes contables filtrando por la cuenta 431001, filtramos por no conciliado y nos aseguramos que esté marcada la casilla "DEJAME VER EL VENCIMIENTO"

También se debe crear un modo de pago PAGARE O CONFIRMING y registrarlo en la ficha de cliente, para que sepamos cuales son las facturas emitidas que cobraremos por pagaré o confirming

Si se trata de pagos en vez de cobros, se procedería a la inversa con la cuenta 401001 pagares emitidos banco x