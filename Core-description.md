El núcleo del entorno de escritorio es el encargado de gestionar los diferentes componentes del mismo y de permitir su comunicación.

# Requisitos funcionales del núcleo

  1. Gestionar el ciclo de vida del EE

        Descripción: El EE pasa por un conjunto de estados estos determinan el comportamiento de las aplicaciones que lo componen por ello se deben emitir notificaciones cuando ocurra un cambio. Los estados son: iniciando, en ejecución, bloqueado y finalizando.

    Flujos:
        Inicio: Se activan los componentes registrados en el perfil especificado y se cargan los "widgets" principales.Si no se específica un perfil utilizar "Default", en caso de no existir copiar el original del sistema. Se muestra una interfaz que indique que se están cargando los componentes.
        Ejecución: Se muestra el escritorio.
        Bloqueo: Se muestra la pantalla de bloqueo.
        Finalizado: Si existen otras aplicaciones en ejecución se le pide una confirmación al usuario luego se cierra la sesión.

    Gestionar componentes

        Descripción: Los componentes aportan las funcionalidades al sistema. Un conjunto de estos son cargados al inicio de sesión y otro es cargado bajo demanda. Estos pueden estar instalados en diferentes lugares por lo que el sistema debe permitir configurar la dirección en la que son buscados. Para más información sobre los componentes consulte la documentación de CppMicroServices.

    Flujos:
        Cargar: Dado el nombre de un componente, localizar la biblioteca correspondiente, cargarla y activar el módulo.
        Descargar: Si los servicios del componente no están siendo utilizados desactivar y descargar el módulo.
        Listar: Generar una lista con los componentes instalados en el sistema.

    Gestionar Servicios

        Descripción: La comunicación entre componentes tiene lugar por medio de una capa de servicios. Estos son interfaces exportadas al registro de servicio y que pueden ser accedidas desde otros componentes. Dichas interfaces tienen asociado un conjunto de propiedades que las identifican y que son utilizadas para su posterior localización. Cuando un componente desee utilizar un servicio exportado por otro debe realizar un contrato, para registrar la dependencia. Los contratos son utilizados para evitar que sean descargados componentes cuyo código está siendo utilizado. Para más información sobre los servicios consulte la documentación de CppMicroServices.

    Flujos:
        Registrar: Permitir exportar una instancia de una interfaz y sus propiedades como servicio.
        Buscar: Permitir la recuperación de los servicios exportados utilizando filtros sobre las propiedades. Para el filtrado se debe utilizar tratamiento de expresiones regulares.
        Realizar contrato: Permitir que a partir del registro de un servicio exportado se realice un contrato.
        Obtener instancia: A partir del contrato de servicio se debe permitir obtener el objeto asociado.
        Liberar contrato: Permitir que un contrato sea cerrado.

    Gestionar perfil de configuración

        Descripción: El EE se conforma a partir de los componentes instalados en el sistema, en ellos se encuentran las funcionalidades. Se llama perfil de configuración a una selección de estos componentes. Los perfiles se utilizan para definir que componentes son cargados al inicio de sesión. Además puede ser utilizados para separar los componentes del escritorio en varias instancias, con fines de desarrollo o para aislar componentes inestables.

    Flujos:
        Obtener lista de módulos: El sistema de permitir obtener la lista de los módulos configurados.
        Agregar módulo: El sistema debe permitir agregar un módulo a la lista del perfil.
        Quitar módulo: El sistema debe permitir quitar un módulo de la lista del perfil.

Requisitos no funcionales del núcleo:

Consumir menos de 3 Mb de memoria RAM.
Cargar en menos de 500ms.
Cumplir con el estándar de especificación de actividades para el escritorio de XDG.
