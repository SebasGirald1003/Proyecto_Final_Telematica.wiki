# Evidencias Capturas de pantalla
## 1. Configuración del servidor DNS (BIND)
![aws desktop](https://github.com/user-attachments/assets/6eb45ce8-0b70-42c1-bd21-02a0e40b24bf)
![ip publica aws](https://github.com/user-attachments/assets/d8975eb1-1247-42f8-b6cc-b7f818dcb5ba)
![Configuración del servidor DNS (BIND) - La declaración de zona directa e inversa](https://github.com/user-attachments/assets/4c39c532-1373-4c7d-8715-f1425cd35d7a)

## 2. Contenido de archivos de zona
### Captura #2: Archivo de zona directa db.grupox.local
![Archivo de zona directa db grupox local](https://github.com/user-attachments/assets/8ee0b0b4-9aaf-4030-bd60-9cdd932616b8)

### Captura #3: Archivo de zona inversa db.192.168.1
![zona indirecta aa](https://github.com/user-attachments/assets/47c82178-6b56-4e99-a902-c1ef43fe23e3)

## 3. Pruebas exitosas de resolución de nombres
### Captura #4: Prueba directa con dig y con servidor DNS explícito
![Pruebas exitosas de resolución de nombres](https://github.com/user-attachments/assets/26752dd3-0a73-4b9c-9a46-3b8884641b33)

### Captura #5: Prueba inversa con dig y con servidor DNS explícito
![Pruebas exitosas de resolución de nombres de la resolución inversa](https://github.com/user-attachments/assets/b9c1c1da-8030-4f50-a21e-fc408b493344)

## 4. Configuración cliente-servidor y direccionamiento a dominios públicos.
## Captura #6: Configuración del archivo /etc/hosts en el cliente
![Captura7](https://github.com/user-attachments/assets/1f3cf126-4226-4962-8d5a-bf9e3e7f3b46)

## Captura #7: Configuración del archivo /etc/resolv.conf en el cliente
![Captura1](https://github.com/user-attachments/assets/46e4e186-06ef-4f71-ba6b-4659a7a31a70)

## Captura #8: Configuración del archivo de red /etc/netplan/50-cloud-init.yaml (cliente)
![Captura4](https://github.com/user-attachments/assets/a4a6f8f6-99ae-439c-8349-1c91cf87ed87)

## Captura #9: Configuración del servidor DNS en named.conf.options (servidor)
![Captura3](https://github.com/user-attachments/assets/659df98b-030a-40f0-a838-ebab8753f9cf)

## Captura #10: Configuración del servidor DNS en named.conf.options (cliente)
![Captura2](https://github.com/user-attachments/assets/4b24aa83-0c7a-4e2c-9ca2-9a8e610d0564)

## 5. Pruebas de resolución DNS desde el cliente.

## Captura #11: Prueba de resolución DNS usando dig google.com desde el cliente
![Captura6](https://github.com/user-attachments/assets/5d842007-30fe-42ad-a55a-c09da4933044)

## Captura #12: Prueba de resolución DNS usando dig [www.eafit.edu.co](http://www.eafit.edu.co/) desde el cliente
![Captura5](https://github.com/user-attachments/assets/86a75577-4958-4ceb-b02f-22131bdcae12)
