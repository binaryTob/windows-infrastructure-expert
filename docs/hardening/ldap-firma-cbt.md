# Playbook: Endurecimiento LDAP en DCs (firma obligatoria + channel binding)

Procedimiento para exigir firma LDAP y channel binding en controladores de dominio
Windows Server, con prueba por fases y rollback de un comando.

> Ventana de cambio: sin reinicio. `LDAPServerIntegrity` y `LdapEnforceChannelBinding`
> se aplican en caliente. Los cambios son inmediatos y reversibles.

## Prerrequisitos

- [ ] LDAPS funcionando en ambos DCs (cert del CA con SAN `DNS:<fqdn-dc>`; ver
      `docs/winrm-setup.md` para el cert y el listener).
- [ ] Inventario de clientes LDAP por 389: fuentes típicas son appliances de
      seguridad (terminal/acceso remoto), NAS, escáneres y apps legadas.
- [ ] Telemetría activada en los dos DCs (ver abajo) y una ventana de observación
      (idealmente una noche completa con la carga real de trabajo).

## Fase 0 — Telemetría de diagnóstico

```powershell
# En cada DC: identificar por cliente los binds que se romperían
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics" `
  -Name "16 LDAP Interface Events" -Value 2 -Type DWord

Get-WinEvent -FilterHashtable @{ LogName = "Directory Service"; Id = 2887,2888,2889,3039,3040
  StartTime = (Get-Date).AddDays(-1) } -MaxEvents 200 | Select-Object TimeCreated, Id, Message
```

| Evento | Qué indica |
|---|---|
| 2889 | IP e identidad de un cliente que hizo bind en 389 sin firma. Requiere el nivel 2 |
| 2887 / 2888 | Total diario de binds sin protección completados / rechazados |
| 3039 | Cliente que falló la validación de channel binding. Requiere el nivel 2 y la política en 1 o 2 |
| 3040 | Total diario de binds LDAPS sin protección, con la política en 0 |

No avanzar mientras haya clientes en 2889 sin migrar. El evento 1644 (`15 Field
Engineering`) registra búsquedas costosas: no sirve para esto y genera mucho volumen.
Referencia: [KB4520412](https://support.microsoft.com/help/4520412/2020-ldap-channel-binding-and-ldap-signing-requirements-for-windows).

## Fase 1 — Firma obligatoria (piloto en UN DC)

```powershell
# Backup de las claves actuales (rollback inmediato)
New-Item -ItemType Directory -Force C:\Windows\Temp\ldap-pilot | Out-Null
reg export "HKLM\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" `
  C:\Windows\Temp\ldap-pilot\ntds_parameters.reg /y

# Aplicar (sin reinicio)
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" `
  -Name "LDAPServerIntegrity" -Value 2 -Type DWord
```

Pruebas sintéticas, desde un equipo del dominio. Usan una cuenta **inexistente**: no
exponen credenciales ni bloquean usuarios. Lo que importa es el código de error, porque
un simple "falló" también ocurre cuando la firma no se exige:

```powershell
Add-Type -AssemblyName System.DirectoryServices.Protocols
function Test-SimpleBind([string]$Server, [int]$Port, [bool]$Tls) {
  $id = New-Object System.DirectoryServices.Protocols.LdapDirectoryIdentifier($Server, $Port)
  $cred = New-Object System.Net.NetworkCredential("prueba-inexistente@example.test", "no-es-una-clave")
  $ldap = New-Object System.DirectoryServices.Protocols.LdapConnection($id, $cred,
    [System.DirectoryServices.Protocols.AuthType]::Basic)
  $ldap.SessionOptions.ProtocolVersion = 3
  $ldap.SessionOptions.SecureSocketLayer = $Tls
  try { $ldap.Bind(); "bind aceptado: revisar" }
  catch { $_.Exception.GetBaseException().ErrorCode }
  finally { $ldap.Dispose() }
}
Test-SimpleBind "dc.example.test" 389 $false   # antes: 49 · después: 8
Test-SimpleBind "dc.example.test" 636 $true    # antes y después: 49
```

- **8** (`strongAuthRequired`): el DC exige firma y rechaza el bind antes de validar la clave.
- **49** (`invalidCredentials`): el DC llegó a evaluar la clave. En 389 significa que la
  firma **no** se exige; en 636, que TLS y el simple bind funcionan.
- Otro código (por ejemplo 81, servidor no disponible) no es concluyente.

Ejecutarla **antes** del cambio: si en 389 no devuelve 49, la prueba no sirve como control.
Verificar además que Kerberos firmado sigue funcionando:

```powershell
Get-ADUser -Filter { sAMAccountName -eq "cuenta_existente" } | Out-Null
```

Soak 24 h: revisar 2888 y 2889 en el DC piloto. Si un cliente binda en claro, migrarlo a
LDAPS (conexión 636) antes de continuar; si el appliance usa LDAP + TLS propio
(startTLS), probarlo también. Validar el flujo real del appliance (login VPN /
acceso de usuario) antes de pasar al segundo DC.

## Fase 2 — Channel binding en el DC piloto

```powershell
# 1 = cuando el cliente lo soporta: permite observar los fallos en 3039
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" `
  -Name "LdapEnforceChannelBinding" -Value 1 -Type DWord
# 2 = siempre: solo cuando 3039 quede sin clientes legítimos
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" `
  -Name "LdapEnforceChannelBinding" -Value 2 -Type DWord
```

Aplicar cada valor por separado, con su período de observación, y repetir la prueba del
cliente real (login VPN, bind del appliance). Los rechazos aparecen en 3039 y, del lado del
cliente, como error `0x80090346`.

## Fase 3 — Segundo DC (los mismos pasos) y cierre

Aplicar ambas claves al resto de DCs, repetir la validación y revertir la
telemetría de diagnóstico (valores 0/eliminados).

## Rollback

```powershell
# Restaurar backup (no borra los valores que no existían antes)
reg import C:\Windows\Temp\ldap-pilot\ntds_parameters.reg
# o manualmente:
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" `
  -Name "LDAPServerIntegrity" -Value 1 -Type DWord
Remove-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" `
  -Name "LdapEnforceChannelBinding" -ErrorAction SilentlyContinue
```

## Renovación de certificados de DC (LDAPS/WinRM)

Los autoenroll silenciosos fallan silenciosamente. Camino confiable:

```powershell
Get-Certificate -Template KerberosAuthentication -CertStoreLocation Cert:\LocalMachine\My
# Verificar SAN real exportando el PEM y leyéndolo con openssl:
#   openssl x509 -text -noout | grep -A1 "Subject Alternative Name"
```

El parser de extensiones de PowerShell devolvió campos vacíos en pruebas reales;
`openssl` es el árbitro confiable. Cambiar el certificado del listener WinRM 5986
sin matar la sesión remota: una tarea programada (SYSTEM, ONCE) que actualiza el
thumbprint en `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WSMAN\Listener\*+HTTPS`,
reinicia WinRM y se desregistra sola.
