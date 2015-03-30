- El archivo 'login.rb' (helpers) quedo en desuso. `(*)`
- En el archivo 'login.rb' (routes) el before y el post de /login quedan en desuso.
- En el archivo 'login.rb' (routes) cambios en `get /login` `(*)` y `get /logout` para incorporar las autenticaciones de CAS. <br><br>
**Nota:** En get /logout se ejecutan dos logouts. El primer logout es el que se hacia antes. Se incorpora 'logout_cas'(Se puede ver en el archivo 'cas_helpers.rb'). 'logout_cas' elimina el ticket de la sesión y nos redirecciona al '/logout' del servidor de CAS para salir del mismo. Ademas, seteamos 'comeback' en 'logout_cas' en el archivo 'cas_helpers.rb' para que despues del login nos redireccione a la aplicación nuevamente (localmente). Si no lo hacemos, el nuevo login solo nos registraria en el servidor de CAS.


`(*)` El login de Shield se hace en el get de //login con una password fake, solo para generar la sesion localmente.