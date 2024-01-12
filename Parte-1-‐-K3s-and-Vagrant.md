Requisitos del módulo.

1. Utilizar la última versión estable de vagrant.
2. El hostname de todos los host deben tener el login de un compañaero.
3. Especificaciones:

    * Host(1):
      * El hostname, como sufijo debe tener S (Server).
      * Dirección IP: 192.168.56.110.


    * Host(2):
      * El hostname, como sufijo debe tener SW (ServerWorker).
      * Dirección IP: 192.168.56.111.

4. Habilitar SSH.
5. Instalar K3S. 

    * Host(1): Modo Serer (modo controlador).
    * Host(2): Modo ServerWorker (modo agente).
6. 1 CPU
7. 512 MB RAM

3. Las máquinas deben ser ejecutadas con Vagrant.
https://developer.hashicorp.com/vagrant/docs/multi-machine

## SSH

Crear clave privada para conexión sin SSH a los hosts.

Dependencias de VBox

sudo apt install qemu-kvm libvirt-daemon-system

[Instalar vagrant](https://developer.hashicorp.com/vagrant/downloads):

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant
sudo apt install virtualbox -y
```