# Runbook de Recuperación ante Desastres — Plantilla (nombres ficticios .test)

> **Documento operativo de recuperación.** Cubre los dos Domain Controllers de producción
> (Corvidhall y Duskmoor) y el servidor de backups (stacksire).
> Última revisión: \<fecha>. Mantener actualizado ante cualquier cambio de infraestructura.
>
> **Regla de oro:** en un desastre, ejecutar solo lo que este runbook indica, en el orden indicado,
> y verificar cada paso antes de continuar. Nunca improvisar sobre Active Directory en producción.

---

## 1. Objetivo y alcance

Este runbook permite recuperar la infraestructura de identidad del dominio **fernwick.test**
frente a: pérdida de un DC, corrupción lógica de Active Directory, ransomware con
repicado al bosque, borrado masivo de objetos, y fallas de SYSVOL/DHCP/DNS.

**Cubre:** Active Directory (NTDS.dit), SYSVOL/GPOs, DNS AD-integrado, DHCP,
configuración del sistema de los DCs (System State), y la cadena de backups que
los protege (UrBackup sobre stacksire).

**No cubre:** servidores miembros de dominio (cada uno con su propio tratamiento),
el servidor de backups como máquina, ni la replicación hacia sistemas externos.

---

## 2. Arquitectura de referencia

### 2.1 Domain Controllers

| | **Corvidhall** | **Duskmoor** |
|---|---|---|
| FQDN | `Corvidhall.fernwick.test` | `Duskmoor.fernwick.test` |
| IP | 192.0.2.141 | 192.0.2.87 |
| SO | \<versión y edición> | \<versión y edición> |
| Hardware | **Físico** (\<controladora, capacidad>) | **VM** (\<hipervisor, capacidad>) |
| Roles | AD DS, DNS, DHCP, SYSVOL, Windows-Server-Backup | AD DS, DNS, DHCP, SYSVOL, Windows-Server-Backup |
| FSMO | — | **Todos** (PDC, RID, Infrastructure, Schema, Domain Naming) |
| Fuente horaria | — | PDC = time source del dominio |
| UrBackup client id | \<id> (`corvidhall`) | \<id> (`Duskmoor`) |
| Tarea System State | `<tarea>` **\<HH:MM>** (keep \<N> locales) | `<tarea>` **\<HH:MM>** (keep \<N> locales) |

- Dominio/Forest: `fernwick.test`, nivel funcional **\<nivel>** (domain y forest).
- Tombstone lifetime: **\<días>** (verificar `tombstoneLifetime`; 180 es el valor habitual).
- **AD Recycle Bin: habilitado \<fecha>** (ver §6.1).
- AD CS: \<indicar si existe y dónde>. Datos de archivo en los DCs: \<indicar>.
- DNS: \<confirmar que las zonas son **AD-integradas**; las de archivo no viajan con la AD DB>.

### 2.2 Cadena de backups

```
[wbadmin System State]           [UrBackup file backup]
  Corvidhall / Duskmoor <HH:MM> →  ventana <HH:MM–HH:MM>
  C:\WindowsImageBackup            SYSVOL + DHCP + WindowsImageBackup
  (staging local)                  ↓
                            stacksire (192.0.2.204)
                            /backups/urbackup/corvidhall|Duskmoor/
                            capacidad total · verificar espacio libre mensualmente
```

- Servidor UrBackup: **stacksire** 192.0.2.204, web UI `http://192.0.2.204:55414`.
  Server **\<versión>**. Regla operativa: **la versión de cliente NUNCA debe superar la del
  server** (un cliente 2.5.x sobre un server 2.4.x no respalda y falla sin errores claros).
- Retención del server: **\<N> fulls de archivos** y \<N> incrementales
  → \<N> días de puntos de restauración por cliente.
  Los sets antiguos viven en `/backups/urbackup/<cliente>/<fecha>-<hora>/`.
- Staging local: \<versiones conservadas y espacio libre por DC>. Si un DC conserva una
  sola versión, su histórico vive solo en stacksire.
- Autenticación de acceso: WinRM HTTPS + Kerberos (conector del repo, alias
  `corvidhall` = Corvidhall, `duskmoor` = Duskmoor) y SSH a stacksire.
  CA del listener: `<nombre de la CA>` (vence \<fecha>).

### 2.3 Registro de evidencia (completar con datos propios)

| Set en stacksire | Contenido | Tamaño |
|---|---|---|
| `/backups/urbackup/<cliente>/<set>/` | SYSVOL + DHCP + WindowsImageBackup (SS \<fecha>) | \<GB> |

---

## 3. Datos críticos y dónde viven

| Dato | Ubicación | Viaja en |
|---|---|---|
| **NTDS.dit** (base AD: usuarios, grupos, equipos, DNS AD-int.) | `C:\Windows\NTDS\ntds.dit` | System State (VSS, consistente) |
| SYSVOL / GPOs / scripts | `C:\Windows\SYSVOL\sysvol` | System State + file backup |
| DHCP | `C:\Windows\System32\dhcp\backup\` (auto-backup cada 60 min por defecto) | file backup + System State |
| Registro, boot, EFI, COM+ | sistema | System State |
| Config de shares/SMB | registro (LanmanServer) | System State |
| Certificados DC (Kerberos auth) | store de máquina, autoenroll desde `<nombre de la CA>` | se re-enrollan solos tras rebuild |

---

## 4. Preparación previa (checklist de acceso)

Antes de cualquier recuperación, verificar:

- [ ] Ticket Kerberos válido desde Linux: `klist` (revisar el vencimiento; renovar con
      `kinit -F steward@FERNWICK.TEST`).
- [ ] Conector: `winrm-connect test corvidhall` y `winrm-connect test duskmoor`
      → ambos `status: success`.
- [ ] SSH a stacksire (clave del agente; ver §10.3).
- [ ] Web UI de UrBackup: `http://192.0.2.204:55414` con usuario con permisos
      `all` (usuario con permisos completos).
- [ ] **Password del DSRM** de cada DC — no se documenta acá por seguridad;
      el operador a cargo debe conocerlo ANTES de necesitarlo. Verificarlo con
      una prueba anual (§7.4).
- [ ] Espacio en `/backups/urbackup` (≥ 100 GB libres para operar con margen).

---

## 5. Inventario de tareas instaladas (verificación de que "está andando")

Verificar semanalmente (o tras cambios):

| Check | Comando | Esperado |
|---|---|---|
| Servicio cliente | `winrm-connect exec <alias> 'Get-Service UrBackupClientBackend'` | Running |
| Tarea wbadmin | `schtasks /query /tn "<tarea>" /v /fo LIST` | Última ejecución < 24 h, resultado 0 |
| Versión SS local | `wbadmin get versions -backupTarget:C:` | ≥ 1 versión < 24 h |
| Backup UrBackup del día | ver en web UI o en la BD del server (`lastbackup`) | dentro de ventana nocturna |
| Espacio staging | volumen C: de cada DC | ≥ 1 System State completo + margen |
| Espacio stacksire | `df -h /backups/urbackup` | ≥ 100 GB libres |

**Ubicación de logs:** DC: `C:\Program Files\UrBackup\debug.log`,
`<ruta de logs>\sysstate_task.log`; server: `/var/log/urbackup.log`.

---

## 6. Escenarios de recuperación

> Orden de lectura: §6.1 → §6.7 de menor a mayor gravedad. Los escenarios B, C, D
> comparten el paso previo "descargar el System State desde stacksire" (§6.8).

### 6.1 Objeto(s) borrado(s) por error — Papelera de AD Recycle Bin

**Síntoma:** falta un usuario/grupo/OU (borrado puntual o masivo moderado).

1. Recuperar con PowerShell desde cualquier DC (requiere módulo AD):
   ```powershell
   # Listar objetos borrados
   Get-ADObject -Filter 'isDeleted -eq $true -and isRecycled -eq $false' `
     -IncludeDeletedObjects -Properties lastKnownParent, whenDeleted |
     Sort-Object whenDeleted -Descending | Select-Object -First 20 Name, whenDeleted

   # Restaurar uno (restaura con su lastKnownParent y sus links)
   Get-ADObject -Filter {samAccountName -eq "usuario_X"} -IncludeDeletedObjects |
     Restore-ADObject
   ```
2. Verificar: el objeto reaparece con sus atributos; forzar replicación
   (`repadmin /syncall /AdeP`) y revisar en el otro DC.
3. **Límites:** dentro del tombstone lifetime (180 días). Objetos "recycled"
   (ya pasaron a isRecycled) requieren restore autoritativo (§6.2, modo puntual).

### 6.2 Ransomware / corrupción lógica de AD — Restore autoritativo completo

**Síntoma:** la corrupción se replicó a ambos DCs (los DCs se replican entre sí:
lo corrupto está en los dos). Objetivo: volver AD a un punto anterior al ataque
y descartar los cambios posteriores.

> ⚠️ Este procedimiento descarta TODO el cambio de AD posterior a la versión
> elegida (usuarios creados, passwords cambiados, GPOs, etc. después del punto).
> Elegir la versión más nueva posible ANTES del ataque. Máximo alcance: 180 días.

**Paso 1 — Elegir la versión.** En stacksire:
```bash
sqlite3 -readonly /var/urbackup/backup_server.db \
  "SELECT name,lastbackup FROM clients WHERE id IN (<id1>,<id2>);"
ls /backups/urbackup/corvidhall/   # sets disponibles <fecha>-<hora>
```
Cada set contiene las versiones de System State subidas (subdir
`WindowsImageBackup\<DC>\Backup <fecha> <hora>\`). Los IDs de versión de
wbadmin están en UTC (`wbadmin get versions` muestra ambos).

**Paso 2 — Bajar el System State al DC.** Desde la web UI de UrBackup:
`Backups → <cliente> → seleccionar el set con fecha correcta → File Restore →
marcar la carpeta WindowsImageBackup → Restore → destino original
(C:\WindowsImageBackup)`. Verificar que la estructura quedó completa:
`C:\WindowsImageBackup\<DC>\Backup ...\.vhdx` presentes y catálogo.

**Paso 3 — Boot en DSRM.** En el DC a restaurar (usar el que tenga la versión
más nueva; el OTRO DC se detiene y apaga — evita que re-replique lo corrupto):
```powershell
bcdedit /set "{default}" safeboot dsrepair
Restart-Computer -Force
```
Loguearse como `.\Administrator` con el password DSRM.

**Paso 4 — Recovery del System State, con SYSVOL autoritativo:**
```bat
wbadmin get versions -backupTarget:C: -machine:<DC>
wbadmin start systemstaterecovery -version:<MM/DD/AAAA-HH:MM> ^
  -backupTarget:C: -machine:<DC> -authsysvol -quiet
```
`-backupTarget` recibe el **volumen** o el recurso de red que contiene
`WindowsImageBackup`, nunca esa carpeta, y exige `-machine`. `-authsysvol` marca SYSVOL
como autoritativo. No usar `-autoReboot`. Si el recovery pide reiniciar, `safeboot`
sigue activo y el equipo vuelve a DSRM: continuar ahí con el paso 5.
Referencia: [wbadmin start systemstaterecovery](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin-start-systemstaterecovery).

**Paso 5 — Autoritativo de la base AD (en DSRM):**
```bat
ntdsutil
  activate instance NTDS
  authoritative restore
    restore subtree "DC=fernwick,DC=test"
    quit
  quit
```
Restore subtree del dominio entero revierte todo al punto de backup.
Para alcance parcial (solo una OU comprometida): `restore subtree "OU=...,DC=fernwick,DC=test"`.

**Paso 5-bis — SYSVOL autoritativo por DFSR (solo si no se usó `-authsysvol`).**
Requiere AD en línea: se hace **después** del paso 6, no en DSRM.
1. Detener el servicio DFSR en **todos** los DCs (inicio Manual).
2. En `CN=SYSVOL Subscription,CN=Domain System Volume,CN=DFSR-LocalSettings,CN=<DC>,OU=Domain Controllers,DC=fernwick,DC=test`: en el DC autoritativo poner `msDFSR-Enabled=FALSE` y `msDFSR-options=1`; en los demás, solo `msDFSR-Enabled=FALSE`.
3. Forzar la replicación de AD y verificarla en todos los DCs.
4. Iniciar DFSR en el autoritativo (evento 4114), poner `msDFSR-Enabled=TRUE`, replicar AD y ejecutar `dfsrdiag pollad`. Esperar el evento **4602**.
5. Iniciar DFSR en los demás (evento 4114), poner `msDFSR-Enabled=TRUE`, ejecutar `dfsrdiag pollad` y esperar 4614/4604. Volver el servicio a Automático.

Referencia: [sincronización autoritativa de SYSVOL](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/force-authoritative-non-authoritative-synchronization).

**Paso 6 — Reboot normal + replicar:**
```bat
bcdedit /deletevalue "{default}" safeboot
shutdown -r -t 0
```
Después del boot: `repadmin /syncall /AdeP` y verificar que el otro DC,
al reconectarlo, converge con la versión restaurada. Si pudo estar comprometido, no
reconectarlo: limpiar sus metadatos y promover uno nuevo (§6.3).

**Paso 7 — Verificación post-restore:** §7.1 completa. Además revisar los
`whenChanged` de objetos críticos y que no queden restos del ransomware
(los endpoints del DC: si el ransomware persiste en el SO, el System State
restaurado también lo trae — preferir DC reconstruido, §6.3, si hubo
compromiso de SO además de AD).

### 6.3 Un DC muerto / irrecuperable

**Caso A — muere Corvidhall** (no tiene FSMO):
1. Verificar que Duskmoor está sano (§7.1). El dominio sigue funcionando.
2. Limpiar metadatos del DC muerto:
   ```powershell
   # En Duskmoor:
   ntdsutil "metadata cleanup" "remove selected server <DN del objeto server>" quit quit
   ```
   (Active Directory Users and Computers → eliminar el objeto computer del DC
   también limpia DNS/replication links en 2008R2+.)
3. Rebuild: si es el físico, reinstalar SO con el mismo nombre/IP (físico) o
   crear VM nueva. **Opción preferida hoy: promover un DC NUEVO con otro nombre**
   y limpiar el viejo — evita restaurar sobre SO posiblemente comprometido.
4. Promover: `Install-ADDSDomainController -DomainName fernwick.test ...`
   (réplica: la AD data fluye de Duskmoor). Reinicializar el DHCP del DC nuevo
   (§6.5) y verificar autoenroll de cert Kerberos.
5. Reinstalar el cliente UrBackup (versión ≤ server) y re-aplicar la config (§6.7-attach).

**Caso B — muere Duskmoor** (tiene FSMO):
1. Corvidhall sigue operando el dominio. Migrar los FSMO:
   ```powershell
   Move-ADDirectoryServerOperationMasterRole "Corvidhall" `
     -OperationMasterRole 0,1,2,3,4
   ```
   (si Duskmoor no vuelve: agregar `-Force` para **seize**).
2. Metadata cleanup del DC muerto (igual que caso A).
3. Rebuild: Duskmoor es VM → crear VM nueva con el mismo nombre o nuevo,
   promover como réplica, y (si corresponde) devolver roles o dejarlos en Corvidhall.
4. Recordar: el PDC es fuente horaria — configurar NTP del nuevo PDC.

### 6.4 Ambos DCs perdidos (escenario extremo)

1. Rebuild Duskmoor (VM, rápido): SO limpio de la **misma versión y nombre**, instalar
   Windows Server Backup y restaurar el System State **más nuevo disponible** desde
   stacksire con el comando de §6.2 paso 4. Un servidor que todavía no es DC no tiene
   DSRM: la restauración se inicia en modo normal. Ensayarlo antes en laboratorio.
2. Promover Corvidhall como réplica desde el primero (SO limpio, no restaurar
   su System State sobre SO comprometido).
3. Verificación completa §7.1 y re-import de DHCP en el segundo (§6.5).

> En este escenario el RPO es la versión de System State disponible en
> stacksire (~últimas 24 h). Los cambios de AD de las últimas horas se pierden.

### 6.5 DHCP roto / servidor DHCP perdido

Los backups diarios incluyen `C:\Windows\System32\dhcp\backup\` (copia automática
del servicio). Para restaurar en el DC:
```bat
net stop dhcpserver
xcopy "\\ruta\del\backup\dhcp\backup" "C:\Windows\System32\dhcp\backup\" /E /Y
net start dhcpserver
```
O export/import explícito (preferible, incluye todo el config):
```bat
:: Export (DC origen):
netsh dhcp server export C:\Temp\dhcp.exp all
:: Import (DC destino):
netsh dhcp server import C:\Temp\dhcp.exp all
```
Si DHCP corre en ambos DCs (failover o split), **regenerar el failover** tras
un restore (MMC DHCP → configurar failover de nuevo).

### 6.6 SYSVOL / GPO dañado (sin tocar AD)

Si solo SYSVOL está dañado (o faltan GPOs):
1. Elegir el DC con SYSVOL sano (revisar DFSR con §7.2).
2. Restore de los archivos de GPO desde UrBackup (§6.8) a
   `C:\Windows\SYSVOL\sysvol\fernwick.test\Policies\`.
3. Si el daño se replicó: procedimiento autoritativo DFSR de §6.2 paso 5-bis
   (solo SYSVOL; la AD DB queda como está).

### 6.7 Restauración de archivos genérica desde UrBackup

Para cualquier archivo/carpeta de un DC (o de cualquier cliente):
1. Web UI → `Backups → <cliente>` → set por fecha.
2. `File Restore` → navegar el árbol → marcar → `Restore` a destino original
   o carpeta temporal.
3. **Attach de un DC reconstruido al server UrBackup:** instalar un cliente ≤ server,
   dejar que el server lo descubra, y re-configurar los paths por cliente
   (SYSVOL, DHCP, WindowsImageBackup + modo internet OFF). Si el cliente nuevo
   trae un client-id distinto, configurar los paths en la nueva entrada.

### 6.8 Descarga de una versión de System State desde stacksire (manual)

Alternativa por SSH si la web UI falla — los sets son archivo plano:
```bash
# Ver qué hay en el set:
ls "/backups/urbackup/corvidhall/<set>/WindowsImageBackup/corvidhall/"
# Copiar la versión elegida a un share accesible por el DC o usar la web UI.
# El DC necesita la carpeta con estructura: WindowsImageBackup\<nombreDC>\Backup <fecha> <hora>\
```
Si el DC puede mapear un share de stacksire, copiar directo y luego apuntar
`-backupTarget:\\<servidor>\<share> -machine:<DC>`; `WindowsImageBackup` debe estar en la
raíz del share.

---

## 7. Verificación post-recuperación

### 7.1 Checklist de sanidad del dominio

```powershell
repadmin /replsummary                      # 0 errores, latencias normales
repadmin /showrepl * /csv                  # columna 10: último éxito
dcdiag /v /e /q                            # sin errores críticos
Get-Service NTDS,DNS,DHCPServer,DFSR,kdc   # Running en cada DC
Get-ADDomain | fl Name,PDCEmulator,DomainMode
Get-ADForest | fl ForestMode,SchemaMaster
# Test de autenticación real:
Get-ADUser -Filter * -ResultSetSize 1      # consulta OK
nltest /sc_query:fernwick.test                    # secure channel OK
```

### 7.2 SYSVOL/DFSR
```powershell
dfsrmig /getglobalstate                    # "Eliminated" = SYSVOL replica por DFSR
Get-WinEvent -FilterHashtable @{ LogName = "DFS Replication"; Level = 2,3
  StartTime = (Get-Date).AddDays(-1) } -MaxEvents 20   # sin errores nuevos
```

### 7.3 DNS y DHCP
```powershell
Resolve-DnsName Duskmoor.fernwick.test           # responde contra ambos DCs
Get-DnsServerZone | ft ZoneName,IsDsIntegrated
Get-DhcpServerv4Scope                      # scopes presentes tras restore
```

### 7.4 Prueba anual de DSRM (preventiva)

En una ventana de mantenimiento (una vez al año por DC):
1. `bcdedit /set "{default}" safeboot dsrepair` → reboot → login `.\Administrator`
   con el password DSRM → **si entra, el password es correcto** →
   `bcdedit /deletevalue "{default}" safeboot` → reboot.
2. Documentar quién lo verificó y cuándo. Si falla: reset DSRM
   (`ntdsutil "set dsrm password"` con cuenta admin) y re-probar.

---

## 8. Reglas y restricciones duras

1. **Tombstone 180 días:** una versión de System State más vieja que 180 días
   **no puede** usarse para restore autoritativo (AD la rechaza). Restaurar más
   viejo que eso = promover DC nuevo limpio y reconstruir, no restaurar.
2. **Versión de cliente UrBackup ≤ versión del server**.
   Actualizar primero el server y después los clientes.
3. **Modo internet OFF** en los DCs, salvo que el server lo requiera y tenga el cifrado
   configurado.
4. No editar `/var/urbackup/*.db` en stacksire mientras `urbackupsrv` corre.
5. Nunca restaurar un System State de DC sobre un SO que se sabe comprometido
   por ransomware: reconstruir y promover (el SO venía en el backup).
6. Toda restauración en AD: documentar versión elegida, hora, operador y resultado.

---

## 9. Troubleshooting conocido (síntoma → causa → acción)

| Síntoma | Causa | Acción |
|---|---|---|
| `Constructing of filelist failed: no backup dirs` | paths por cliente vacíos en el server | Configurar default_dirs del cliente en la UI |
| Cliente 2.5.x no respalda contra server 2.4.x | incompatibilidad de versiones | bajar el cliente a una versión ≤ server |
| `wbadmin: ubicación no admitida` | target de system state no puede ser carpeta | usar `-backupTarget:C:` (volumen) + `AllowSSBToAnyVolume=1` |
| `wbadmin delete` no encuentra versiones | carrera: corre antes de que cierre el catálogo | `timeout /t 30` antes del delete |
| wbadmin abre GUI y no hace nada | feature Windows-Server-Backup no instalado | `Install-WindowsFeature Windows-Server-Backup` |
| `VSS_E_INSUFFICIENT_STORAGE` | sin espacio para snapshot | liberar espacio |
| `Error while enumerating DC user groups: 234` en el debug.log del cliente | bug conocido del indexado en DCs | no bloqueó backups en las pruebas |
| Backup de UrBackup no arranca pese a cola vacía | job colgado o versión incompatible | revisar la cadena (§2.2) y versión cliente/server |
| Ventana nocturna no alcanza para todos los clientes | cola saturada | lanzar backup manual desde la UI o revisar clientes pesados |

---

## 10. Anexos

### 10.1 Puertos que deben estar abiertos

| Origen → Destino | Puerto | Uso |
|---|---|---|
| DCs → stacksire | TCP 55415 | transferencia file backup |
| stacksire → DCs | TCP 35623 | control del cliente (modo LAN) |
| Linux admin → stacksire | TCP 22 (SSH) | operación del server |
| Linux admin → DCs | TCP 5986 (WinRM HTTPS) | conector (Kerberos) |
| DCs ↔ DCs | RPC/AD | replicación, DFSR, ADWS |

### 10.2 Tareas programadas en los DCs

```
<tarea> (SYSTEM, más alto)
  Corvidhall: <HH:MM> → <ruta>\sysstate_daily.cmd
       wbadmin start systemstatebackup -backupTarget:C: -quiet
       timeout /t 30
       wbadmin delete systemstatebackup -backupTarget:C: -keepversions:<N> -quiet
  Duskmoor: <HH:MM> → ídem
  Log: <ruta de logs>\sysstate_task.log
  Registro requerido: HKLM\SYSTEM\CurrentControlSet\Services\wbengine\
       SystemStateBackup\AllowSSBToAnyVolume = 1 (DWORD)
```

### 10.3 Accesos (sin secretos — los secretos viven en el sistema del operador)

| Destino | Cómo |
|---|---|
| Corvidhall | `winrm-connect exec corvidhall '...'` (Kerberos HTTPS, cuenta `steward@FERNWICK.TEST`) |
| Duskmoor | `winrm-connect exec duskmoor '...'` |
| stacksire | `ssh <usuario>@192.0.2.204` (clave del operador) |
| Web UI UrBackup | `http://192.0.2.204:55414` |
