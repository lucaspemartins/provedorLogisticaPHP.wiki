# **Welcome to the provedorLogisticaPHP wiki!**

**This project is part of a REST API for logistics, to follow the order deliveries**

### As part of CRUD, there are two operations, update and deletion.
### In order to perform the operations, the authorization is needed.

A table "users" is created to fetch "username" and "password" columns and the operations is allowed in case of the fields match with the user name and password passed on authorization header.


1. Update the delivery with CPF, receiver name and date time obligatorily.

_PUT: {apiroot}/entrega/orderNumber_

Example:

localhost/logistica/src/public/entrega/1234

Request Headers: Basic Auth with Username and Password

Request Body: 

    {

        "nomeRecebedor": "Hulk",

        "cpfRecebedor": "123456789",

        "dataHoraEntrega": "1970-01-01 02:00:00"

    }

Possible responses: 200 (Update succeded), 404 (Order not exist, data not found), 400 (Bad request, obligatory parameters missing), 500 (Update not succeded), 401

2. Delete Order.
_DELETE: {apiroot}/entrega/orderNumber_

Request Headers: Basic Auth with Username and Password

Request Body: None

Possible responses: 200 (Delete succeded), 404 (Order not exist, data not found), 500 (Delete not succeded), 401


-- -----------------------------------------------------
### Database Creation

-- Schema logistica
```
CREATE SCHEMA IF NOT EXISTS `logistica` DEFAULT CHARACTER SET utf8 ;
USE `logistica` ;
```

-- Table `logistica`.`entregas`
```
CREATE TABLE IF NOT EXISTS `logistica`.`entregas` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `numero_pedido` VARCHAR(45) NOT NULL,
  `id_cliente` VARCHAR(45) NOT NULL,
  `nome_recebedor` VARCHAR(45) NULL DEFAULT NULL,
  `cpf_recebedor` VARCHAR(45) NULL DEFAULT NULL,
  `data_hora_entrega` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 7
DEFAULT CHARACTER SET = utf8;
```

-- Table `logistica`.`users`
```
CREATE TABLE IF NOT EXISTS `logistica`.`users` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(45) NOT NULL,
  `password` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `username_UNIQUE` (`username` ASC))
ENGINE = InnoDB
AUTO_INCREMENT = 2
DEFAULT CHARACTER SET = utf8;
```
