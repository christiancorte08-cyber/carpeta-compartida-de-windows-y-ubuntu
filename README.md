## Transferencia de Archivos Web desde Windows a CentOS Stream 10 (`scp`)

Para transferir el archivo `index.html` (y cualquier carpeta de estilos CSS, JavaScript o imágenes) desde Windows hacia la máquina virtual con **CentOS Stream 10**, se utiliza el comando nativo `scp` (copia segura por SSH) desde PowerShell o el Símbolo del sistema, aprovechando la conexión de red entre ambos equipos.

### Requisitos previos
* Usuario del sistema en CentOS Stream 10 (ejemplo: `christian`).
* Dirección IP fija de la máquina virtual (ejemplo: `192.168.1.50`).

---

### 1. Verificar que el servicio SSH esté activo en CentOS Stream 10

En la terminal de CentOS, habilita e inicia el servicio `sshd`:

```bash
sudo systemctl enable --now sshd
```

> **Verificación:** Ejecuta `systemctl is-active sshd`; la salida debe ser `active`.

---

### 2. Enviar los archivos desde Windows mediante PowerShell

Abre **PowerShell** en Windows y ejecuta `scp` indicando la ruta local de tu archivo, tu usuario de CentOS y la IP del servidor:

* **Para transferir un archivo individual (`index.html`):**
  ```powershell
  scp C:\Users\TuUsuario\Desktop\index.html christian@192.168.1.50:~/
  ```

* **Para transferir una carpeta completa (con `index.html`, CSS, JS e imágenes):**
  ```powershell
  scp -r C:\Users\TuUsuario\Desktop\mi-web christian@192.168.1.50:~/
  ```

> **Verificación:** Al conectar por primera vez, confirma con `yes` e ingresa la contraseña de tu usuario en CentOS. La barra de transferencia debe llegar al `100%`.

---

### 3. Mover los archivos al directorio público de Apache y ajustar permisos

De vuelta en la terminal de CentOS Stream 10, traslada los archivos hacia `/var/www/nexora/html/` y configura la propiedad y el contexto de seguridad SELinux:

* **Si transferiste solo `index.html`:**
  ```bash
  sudo mv ~/index.html /var/www/nexora/html/index.html
  sudo chown -R apache:apache /var/www/nexora/html
  sudo chmod -R 755 /var/www/nexora/html
  sudo restorecon -Rv /var/www/nexora/html
  ```

* **Si transferiste una carpeta completa (`mi-web`):**
  ```bash
  sudo cp -r ~/mi-web/* /var/www/nexora/html/
  sudo chown -R apache:apache /var/www/nexora/html
  sudo chmod -R 755 /var/www/nexora/html
  sudo restorecon -Rv /var/www/nexora/html
  ```

> **Verificación:** Ejecuta `ls -la /var/www/nexora/html/` para confirmar que `index.html` y sus recursos se encuentran dentro y pertenecen al usuario y grupo `apache:apache`.
