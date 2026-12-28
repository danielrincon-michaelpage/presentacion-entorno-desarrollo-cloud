# Guion de Presentacion: Ambiente Cloud de Desarrollo

## Objetivo de la presentacion

Solicitar la aprobacion para continuar con la implementacion del ambiente Cloud de desarrollo, que sera una replica tecnica de la solucion desarrollada por Babel y que sera entregada a Coopidrogas.

El objetivo principal no es desarrollar nuevamente el proyecto final, sino preparar al equipo para desplegarlo, integrarlo, operarlo y darle soporte una vez realizada la entrega.

---

## 1. Apertura

> Buenos dias.
>
> La propuesta que presentamos hoy es crear un ambiente Cloud de desarrollo que sirva como replica tecnica de la solucion desarrollada por Babel y que sera entregada a Coopidrogas.
>
> Esta iniciativa no busca agregar infraestructura sin un proposito. Su objetivo es permitir que el equipo aprenda la arquitectura, practique los despliegues, valide las integraciones y establezca procedimientos de operacion antes de trabajar sobre el entorno final.

---

## 2. Estado actual y contexto

> Actualmente, la infraestructura del proyecto de Entorno Cloud se encuentra entre un 40 % y un 50 % de avance.
>
> Babel ya desarrollo la solucion final para Coopidrogas y sera responsable de entregarla. Nuestro equipo necesita conocer su arquitectura y sus procedimientos para desplegarla, integrarla y mantenerla una vez recibida.
>
> Si todo el aprendizaje se realiza directamente sobre la solucion entregada, aumentan los riesgos de configurar componentes por primera vez, encontrar dificultades en las integraciones y afectar el desarrollo operativo. Por esta razon, proponemos continuar con un ambiente controlado donde el equipo pueda ensayar antes de llegar a la entrega final.

---

## 3. Que es el ambiente de desarrollo

> El ambiente sera una replica funcional de la arquitectura que utilizara la solucion de Coopidrogas.
>
> Permitira trabajar con Azure, Azure SQL Database, Cosmos DB, Azure Functions, Static Web Apps, Service Bus, Azure DevOps (gobernanza, pipelines y grupos de variables) y las integraciones con EasyConnect y SymmetricDS.
>
> No buscamos que el equipo memorice cada componente. Queremos que conozca como se relacionan, como se despliegan y como se operan dentro de una solucion completa.

---

## 4. Por que se necesita continuar con el ambiente

> Sin este ambiente, el equipo llegaria a la entrega con un menor nivel de practica. Los procedimientos se probarian por primera vez durante un proceso que debe ser controlado y predecible.
>
> Con la replica, podemos validar las decisiones tecnicas, probar integraciones de extremo a extremo, identificar errores y definir procedimientos de soporte sin poner en riesgo la solucion entregada por Babel.
>
> Los principales riesgos que buscamos reducir son los errores de configuracion, los problemas de integracion, el retrabajo, los retrasos y la dependencia de terceros.

---

## 5. Que aprendera y practicara el equipo

> En el ambiente, el equipo podra desplegar componentes Cloud de extremo a extremo, configurar dependencias, gestionar las integraciones con EasyConnect y SymmetricDS, diagnosticar errores y repetir los procedimientos hasta dominarlos.
>
> Desde el punto de vista operativo, el equipo entendera la gobernanza y el alcance de cada perfil, la arquitectura de los diferentes repositorios, los protocolos de manejo de ramas, practicara despliegues, ejecutara rollback y documentara los procedimientos de soporte.
>
> El resultado sera autonomia tecnica: el equipo conocera los componentes, entendera las dependencias y podra mantener la solucion sin depender de explicaciones externas para cada procedimiento.

---

## 6. Entregables

> Al finalizar, el proyecto dejara entregables reutilizables para la entrega de Babel:
>
> un ambiente Cloud operativo; la infraestructura desplegada como codigo; configuraciones documentadas; integraciones validadas; procedimientos de instalacion, despliegue, soporte, rollback y recuperacion; reglas de acceso y seguridad; monitoreo y alertas configurados; responsabilidades definidas; matriz de incidencias comunes; lecciones aprendidas y un plan de despliegue validado.

---

## 7. Presupuesto mensual

> El costo mensual proyectado del ambiente es de $540.03 USD.
>
> Varios servicios se facturan por consumo, por lo que el costo real puede variar mes a mes. Recomendamos aprobar un tope maximo de $600 USD mensuales; este valor incluye una contingencia de $60 USD para absorber fluctuaciones sin solicitudes adicionales de aprobacion.
>
> En resumen, el presupuesto no corresponde al desarrollo de la solucion final. Es una inversion controlada para aprender, validar y preparar al equipo, reduciendo los riesgos de errores, retrasos y retrabajo durante la entrega.

---

## 8. Desglose presupuestario

> La proyeccion mensual de $540.03 USD se distribuye entre Virtual Machines, Azure SQL Database, Application Gateway, Web PubSub, Communication Services, Service Bus, Event Hubs, Static Web Apps, Azure Functions, Azure Monitor, Key Vault y otros servicios complementarios.
>
> El mayor componente corresponde a las dos maquinas virtuales. SymmetricDS central cuesta $175.20 USD mensuales y SymmetricDS laboratorio cuesta $87.60 USD mensuales.
>
> Entre los componentes de mayor costo tambien se encuentran Azure SQL Database con $122.50 USD, Application Gateway con $50.40 USD y Web PubSub con $48.97 USD. Los demas servicios tienen costos menores o se facturan segun consumo.
>
> Este desglose permite revisar exactamente que servicios forman la proyeccion mensual y facilita ajustar recursos o configuraciones sin perder de vista el tope solicitado de $600 USD mensuales.


## 9. Posibles preguntas

### ¿No podemos hacer esto directamente en el proyecto final?

> Podria hacerse, pero concentraria todos los riesgos en la entrega real. La replica permite ensayar, corregir y aprender sin afectar la solucion desarrollada por Babel.

### ¿No seria una infraestructura adicional que despues quedara sin uso?

> El ambiente tendra valor mientras prepare al equipo y genere procedimientos reutilizables en la entrega de Coopidrogas. Los conocimientos, configuraciones, documentos y resultados de prueba seran activos practicos para el equipo.

### ¿El equipo necesita aprender todos los servicios?

> No se busca convertir al equipo en experto en todos los componentes. Se busca que conozca el funcionamiento general, las responsabilidades, las dependencias, los despliegues y la forma de operar la solucion.

### ¿Se puede usar la solucion entregada como entorno de capacitacion?

> Seria menos seguro, porque la capacitacion requiere ensayar configuraciones, simular errores y ejecutar cambios sin afectar el entorno que sera entregado.

### ¿Cuanto tiempo se necesita?

> Se necesita el tiempo suficiente para completar al menos un ciclo completo: diseñar, desplegar, integrar, probar, operar, documentar y repetir.

### ¿Cual es el retorno de inversion?

> El retorno se obtiene al reducir riesgos y costos de retrabajo. El equipo adquirira capacidad para ejecutar tareas que de otra manera requeririan mayor dependencia externa.

---

## 10. Solicitud y cierre

> Solicitamos aprobar la continuacion del ambiente Cloud de desarrollo como replica tecnica de la solucion desarrollada por Babel.
>
> Esta aprobacion permitira que el equipo complete el ambiente, valide la arquitectura, pruebe las integraciones, configure seguridad y monitoreo, y establezca procedimientos de despliegue y soporte.
>
> Como resultado, el equipo llegara a la entrega de Babel a Coopidrogas con experiencia practica, documentacion y capacidad operativa.
>
> Por lo tanto, la solicitud no es solamente contratar infraestructura. Es aprobar una inversion en conocimiento y autonomia tecnica para reducir riesgos y lograr una entrega mas segura y predecible.
