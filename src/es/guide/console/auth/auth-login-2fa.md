---
title: "Verificación en dos pasos (2FA)"
tags:
  - 2FA
  - MFA
  - Seguridad
---

# Verificación en dos pasos (2FA)

> Confirma tu identidad introduciendo el código temporal de 6 dígitos de tu aplicación autenticadora.

## Qué hace esta página

La verificación en dos pasos agrega un código temporal TOTP además de tu contraseña para proteger el acceso.

## Video: acción principal paso a paso

::: tip Video paso a paso: Validar el código 2FA
El video paso a paso final de esta pantalla se publicará en la Fase 7 (hasta el 15/01/2027).
:::

## Tarea principal: Validar el código 2FA

1. Abre tu aplicación autenticadora.
2. Introduce el código de **6 dígitos** en el campo único.
3. Haz clic en **Confirmar** para entrar.

## Tareas secundarias

### El código no es aceptado

Comprueba que la hora del dispositivo esté sincronizada automáticamente; los códigos cambian cada 30 segundos.

### Perdí el acceso al autenticador

Pide a un administrador de tu empresa que restablezca tu 2FA desde **Usuarios**.

## Consejos y buenas prácticas

::: tip Consejo
El campo permite pegar directamente el código y soporta autocompletado `one-time-code`.
:::

## Ver también

- [Iniciar sesión en la consola PhishX](/es/guide/console/auth/auth-login)
- [Perfil de Usuario](/es/guide/console/users/users-profile)
