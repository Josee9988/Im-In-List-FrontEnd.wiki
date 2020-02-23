# Interfaces

Para una mejor administración de la aplicación, se han creado interfaces de todos aquellos ítems de la aplicación que lo necesitaba. Si queremos comprobar todas las interfaces que existen, deberemos de acceder a la carpeta **models/** y allí se encontrarán todas.

En estos archivos, se encuentran todos los componentes que podría tener ese objeto, para así poder manejar siempre los objetos a lo largo de la aplicación y controlando que sean del mismo tipo.

***

Si accedemos a IUsers.interface.ts podemos comprobar que existe este código:

`export interface IUser{ id?: number;name:string;email:string;role:number;oldPassword?:string;password?:string;updated_at:Date;created_at:Date;
}`

Como se puede observar, existen diferentes variables y de que tipo son, para así a lo largo de la aplicación comprobar que lo que estamos añadiendo es de ese objeto y de ese tipo. También hay campos con **?** lo que significa que estos campos **no** son obligatorios, bien sea a la hora de editar un usuario o de asignarlo para ciertas funciones
