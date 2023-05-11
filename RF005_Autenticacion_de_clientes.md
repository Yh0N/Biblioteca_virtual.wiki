HU014:Autenticación de clientes.

Como usuario deseo una autenticación de cliente para completar transacciones de manera correcta y así no halla actividades fraudulentas.

> Criterios de aceptacion
* La autenticación de clientes debe ser por un inicio de sesión
* El inicio de sesión debe tener un correo electrónico y una clave
* El campo usuario no puede ser vacío
* El correo electrónico debe ser de formato [xxxxxxx@mail.com](mailto:xxxxxxx@mail.com)
* El correo electrónico no puede tener más de 50 caracteres
* El correo electrónico puede poseer dígitos numericos caracteres y caracteres especiales
* El correo electrónico debe coincidir con la que hay en base de datos
* El campo calve no puede ir vacío
* La clave debe tener mínimo 8 caracteres
* La clave puede tener máximo 50 cara caracteres
* La clave puede poseer dígitos numericos, caracteres y caracteres especiales
* La clave debe coincidir con la que hay en base de datos
* Cuando el cliente presione entrar se corrobora que los datos ingresados sean correctos
* Si los datos ingresados no son correctos debe aparecer un mensaje que diga "error, intente nuevamente"
* Si el cliente presiona al botón de olvide mi contraseña se enviara un mensaje a su teléfono o a su correo para confirmar que ha sido este
* Si el cliente acepta el mensaje que se ha enviado a su correo o a su teléfono este podría escribir una nueva contraseña
* Si el cliente le da al botón registrarse se le dirigirá a otra página para que este se pueda registrar
* Finalizado el proceso este podría realizar transacciones correctamente

![image](https://github.com/Yh0N/Biblioteca_virtual/assets/133159832/ad93da62-e4e3-46d3-9c90-2c2a1fe627d1)
