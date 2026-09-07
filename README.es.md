# Chatwoot ↔ Botpress

**Concepto de integración · Fase inicial**

Repositorio inicial para una posible conexión entre una bandeja de atención y un bot conversacional.

[Read in English](README.md)

**Tecnologías previstas: Node.js · Express · node-fetch**

## Contenido actual

El archivo [`chatwoot-botpress-bridge`](chatwoot-botpress-bridge) contiene un manifiesto JSON de dependencias: Express, node-fetch y un comando de arranque que apunta a `index.js`.

**Todavía no hay un archivo `index.js` ni un puente funcional.** El manifiesto tampoco está nombrado como `package.json`. Es la estructura inicial de un proyecto, no una integración ejecutable ni un caso de cliente.

## Dirección prevista

```mermaid
flowchart LR
    A["Bandeja Chatwoot"] -. "webhook previsto" .-> B["Servicio puente"]
    B -. "llamada API prevista" .-> C["Botpress"]
    C -. "respuesta prevista" .-> B
    B -. "envío previsto" .-> A
```

El diagrama explica una arquitectura posible, no un comportamiento implementado. Están pendientes el enrutamiento, la autenticación, los reintentos y la prevención de bucles. Este repositorio no conecta cuentas externas.

## Esta actualización

La documentación aclara el alcance actual. No se ha añadido implementación, despliegue ni configuración de cuentas.
