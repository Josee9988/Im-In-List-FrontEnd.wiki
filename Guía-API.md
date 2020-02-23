# API

La API de la aplicación se estructura en diferentes archivos, los cuales están dentro de una carpeta llamada **services/**.

Dentro se encontrarán diferentes archivos *nombre.service.ts* los cuales son los archivos de configuración de la API la cual incluye diversos métodos.

***

Si accedemos al user.service.ts, podremos encontrar la función ```getUsers()```

`getUsers(): Observable<IUser[]>{
    return this.http.get<IUser[]>(this.USER_URL).pipe(tap(),catchError(this.handleError<IUser[]>('getUsers',[]))));
}`

Esta función lo que está haciendo es llamar a this.USER_URL. Esta dirección esta configurada de forma global para que apunte a la API del back-end, la cual sería *iminlist.back.grupo04.ddaw.site/api/users*.

De esta forma, se obtendría un listado de todos los usuarios que existan en la aplicación.

También podemos encontrar otros metodos como el de actualizar, el cual tiene una función putUser()
`putUser(user:IUser): Observable<any>{
return this.http.put(this.USER_URL+'/'+user.id,this.httpOptions).pipe(tap(),catchError(this.handleError<any>('putUser')));
}`

Esta función recibe un parámetro, que es un objeto usuario de tipo IUser donde se encuentra el usuario con los datos modificados. Se accede a la dirección de la API, pasandole como parámetro el id del usuario para indicarle sobre cual queremos realizar los cambios y el usuario modificado. 