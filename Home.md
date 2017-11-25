# **Welcome to the provedorLogisticaPHP wiki!**

**This project is part of a REST API for logistics, to follow the order deliveries**

### As part of CRUD, there are two operations, update and deletion.

1. Update the delivery with CPF, receiver name and date time obligatorily.

_PUT: {apiroot}/entrega/orderNumber_

Example:

localhost/logistica/src/public/entrega/1234

Request Headers: None

Request Body: 

    {

        "nomeRecebedor": "Hulk",

        "cpfRecebedor": "123456789",

        "dataHoraEntrega": "1970-01-01 02:00:00"

    }

Possible responses: 200 (Update succeded), 404 (Order not exist, data not found), 400 (Bad request, obligatory parameters missing), 500 (Update not succeded)

2. Delete Order.
_DELETE: {apiroot}/entrega/orderNumber_

Request Headers: None

Request Body: None

Possible responses: 200 (Delete succeded), 404 (Order not exist, data not found), 500 (Delete not succeded)



