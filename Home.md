### Bienvenido a la Wiki del proyecto

## Primera peticion : 

POST de Invoice
Ejemplo** POST \invoice body=1**

Salida : 201 CREATED

Excepcion si el id introducido no es valido.
Por ejemplo **POST \ invoice body=-1**
Salida : BAD REQUESt

## Segunda peticion : 

POST de Shopping sobre un invoice existente
Ejemplo 
**POST \shopping body=1:1**

Salida : 201 CREATED

Excepcion si el id Shopping introducido no es valido.
Por ejemplo 
**POST \ shopping body=1:-1**

Excepcion si el id de invoice no existe previamente.
Salida : BAD REQUESt

Excepcion si el id invoice no es correcto
Por ejemplo 
**POST\shopping body=-1:1**


## Tercera peticion : 

Get de todos los Shopping sobre un invoice existente
Ejemplo 
**Get \shopping body=1**

en el body va el id del invoice asociado, de el se sacaran los shopping

Salida : 201 CREATED
[{clientInvoice:null,idInvoice:1,idShopping:1}, {clientInvoice:null,idInvoice:1,idShopping:2}]

Excepcion si el invoice no existe o no es valido
Por ejemplo 
**get\ shopping body=1**

## Curata peticion : 

Get de de un Invoice
Ejemplo 
**Get \invoice body=1**

en el body va el id del invoice asociado, del que saldra el id y el cliente al body

Salida : 201 CREATED
[{IdInvoice:1,Clientname:Cliente_upm}]

si el invoice es incorrecto  devolvera una excepcion ,sino existe devolvera un mensaje de no existe.



