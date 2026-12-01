# UT3 - Actividad 1 (ASO)

## 1. Tabla de datos

| Dato | Valor |
| :--- | :--- |
| **Alumno** | Hugo |
| **Iniciales (XXX)** | HCS |
| **Dominio** | `HCS.internal` |
| **Subred NAT** | `192.168.154.0/24` |
| **Puerta de enlace** | `192.168.154.2` |
| **IP del DC** | `192.168.154.10` |
| **IP del cliente** | `192.168.154.20` |

---

## 2. Script de promoción del dominio

**Archivo del script:** [Ver `promocion.ps1`](promocion.ps1)

---

## 3. Salida de las comprobaciones

### Apartado 3

  ![Evidencia 1](Evidencias/E1.png)

### Apartado 5

  ![Evidencia 2](Evidencias/E2.png)


  ![Evidencia 3](Evidencias/E3.png)

---

## 4. Problemas encontrados y soluciones

* **Problema 1: Fallo en `DFSREvent` tras ejecutar `dcdiag /q` (Advertencias en SYSVOL).**
  * **Causa:** El comando reportó eventos de error en las últimas 24 horas debido a un cierre inesperado de la máquina virtual sin apagar el sistema limpiamente (evento `0x80001778` / `0x00000029`).
  * **Solución:** Se verificó que el servicio de replicación DFS estaba activo y que las carpetas `SYSVOL` y `NETLOGON` estaban compartidas correctamente con `net share`. Al tratarse de un registro histórico de un apagado brusco previo y no de un fallo activo del controlador de dominio, se comprobó que el AD DS funcionaba sin problemas.

* **Problema 2: Fallo en `SystemLog` por actualización de Arranque Seguro (Secure Boot).**
  * **Causa:** Windows Server registró eventos de error (`0x00000704`) al intentar actualizar las variables DBX y SBAT de UEFI porque la máquina virtual no tiene el arranque seguro habilitado.
  * **Solución:** Es un aviso esperado en entornos virtualizados donde Secure Boot está desactivado en la configuración de la VM. Se puede resolver activando *Secure Boot* en las opciones de firmware de la máquina virtual o ignorarlo al no afectar al funcionamiento de Active Directory.
