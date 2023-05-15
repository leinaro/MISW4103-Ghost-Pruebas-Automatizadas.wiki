# Instalacion de ghost con Docker

# Ghost 3.41
## primero se debe descargar la imagen de ghost con la version 3.41
`docker pull ghost:3.41`

## luego se debe ejecutar el contenedor exponiendo el la url y el puerto

`docker run -d --name some-ghost -e NODE_ENV=development -e url=http://localhost:3001 -p 3001:2368 ghost:3.41`

## se iniciará el contenedor

![image](https://user-images.githubusercontent.com/123895702/236717622-b20973a0-fe9e-4f27-a58f-ed0c967f200d.png)

## se debe acceder a la siguiente Url
`http://localhost:3001/ghost/#/site`

## se presiona create your account
![image](https://user-images.githubusercontent.com/123895702/236718008-e8041032-ac5c-4520-9ae9-eab553dffda6.png)


## se debe usar las siguientes credenciales.
|credencial|valor|
|-|-|
|Email address|test@test.com|
|Password |Test123456!|

![image](https://user-images.githubusercontent.com/123895702/236718287-fdd31213-4c02-44f4-8913-434d08179419.png)


## seleccionar  
![image](https://user-images.githubusercontent.com/123895702/236718553-bef694e7-8176-47bf-9d00-47d0fac2b861.png)

## y listo.

![image](https://user-images.githubusercontent.com/123895702/236718680-486caf13-63d7-4005-b6e7-817b7c7782fe.png)


# Ghost 4.44

## primero se debe descargar la imagen de ghost con la version 4.44
`docker pull ghost:4.44.0`

## luego se debe ejecutar el contenedor exponiendo el la url y el puerto

`docker run -d -e url=http://localhost:3002 -p 3002:2368 --name ghost_4.44.0 ghost:4.44.0`

## se iniciará el contenedor

![image](https://github.com/leinaro/MISW4103-Ghost-Pruebas-Automatizadas/assets/123895702/d989e901-8cca-406e-a709-f4737b9b44b9)

## se debe acceder a la siguiente Url
`http://localhost:3002/ghost/#/site`

## se debe usar las siguientes credenciales.
|credencial|valor|
|-|-|
|Email address|test@test.com|
|Password |Test123456!|

## Se agregan los datos de la cuenta principal
![image](https://github.com/leinaro/MISW4103-Ghost-Pruebas-Automatizadas/assets/123895702/b6a1fbf7-8ef3-423b-afbc-24376bce9784)

## se accede al dashboard

http://localhost:3002/ghost/#/dashboard

## Y listo

![image](https://github.com/leinaro/MISW4103-Ghost-Pruebas-Automatizadas/assets/123895702/291eb259-677e-4ce3-b0a6-50887bd4ce5a)





