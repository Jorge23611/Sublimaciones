---
status: revisar
type: documento
tags:
  - autenticacion
  - login
  - seguridad
  - backend
created: 2026-12-14
version: 1.0
---

# 21 Validación de IP confiable para el login

Este documento registra el ajuste al control de intentos fallidos del login:
evitar que un cliente pueda falsear su dirección IP mediante
`X-Forwarded-For`, sin impedir que la aplicación obtenga la IP real cuando
está detrás de un proxy inverso configurado como confiable.

## Motivo del cambio

El login cuenta intentos fallidos por nombre de usuario e IP. Antes,
`LoginView` tomaba directamente el primer valor de `X-Forwarded-For`. Ese
encabezado puede ser enviado por el propio cliente; por lo tanto, alguien podía
probar valores distintos para evadir el límite de intentos asociado a una IP.

El encabezado solo debe considerarse si la conexión llegó desde un proxy
explícitamente confiable. Si no se configura ningún proxy, se usa la dirección
de la conexión (`REMOTE_ADDR`).

## Cambios realizados

| Archivo | Cambio |
| --- | --- |
| [login_views.py](../backend/apps/core/login_views.py) | Valida las direcciones como IP y solo procesa `X-Forwarded-For` cuando `REMOTE_ADDR` pertenece a una red de proxy confiable. Recorre la cadena de derecha a izquierda, omite proxies confiables y toma la primera IP no confiable como cliente. |
| [settings.py](../backend/config/settings.py) | Lee `LOGIN_TRUSTED_PROXIES` del entorno y convierte sus entradas CIDR en redes IP. Una configuración CIDR inválida falla al iniciar, en vez de ignorarse silenciosamente. |
| [.env.example](../.env.example) | Documenta la variable opcional. Su valor vacío significa que no se confía en `X-Forwarded-For`. |
| [test_login.py](../backend/apps/core/test_login.py) | Añade casos para verificar que un cliente directo no pueda falsificar su IP y que se interprete correctamente la cadena enviada por un proxy confiable. |

## Configuración de proxies

En un entorno sin proxy inverso, no es necesario configurar nada:

```env
LOGIN_TRUSTED_PROXIES=
```

Si existe un proxy inverso, se debe indicar su dirección o rango CIDR. Por
ejemplo:

```env
LOGIN_TRUSTED_PROXIES=10.0.0.0/8,192.0.2.10/32
```

Los valores de ejemplo deben sustituirse por las redes reales del proxy. El
proxy debe agregar o conservar una cadena `X-Forwarded-For` fiable; no se debe
confiar en encabezados arbitrarios recibidos del cliente. Mantener la variable
vacía detrás de un proxy hará que se use la IP de ese proxy para el contador.

## Verificación

Se ejecutaron dos pruebas aisladas de resolución de IP, sin acceso a la base de
datos:

- Un encabezado enviado desde una conexión no confiable se ignora.
- Desde un proxy confiable se identifica la IP no confiable más cercana al
  proxy, ignorando los saltos de proxy confiables.

También pasó `python manage.py check`, y el lint de los archivos de autenticación
modificados no reportó problemas. No se conectó PostgreSQL ni se ejecutó la
suite completa de autenticación; esas pruebas siguen requiriendo PostgreSQL
local, según la configuración del proyecto.

## Alcance

Este ajuste fortalece el conteo de intentos fallidos; no cambia el flujo de
credenciales, los tokens JWT, el cierre de sesión ni los permisos de las vistas.
La validación de IP tampoco sustituye la configuración de una caché compartida
si la aplicación se ejecuta en varios procesos o instancias.

## Referencias

- [Autenticación y sesiones](autenticacion-y-sesiones.md)
- [Pruebas del flujo de login, tokens y permisos](pruebas-flujo-login-tokens-permisos.md)
