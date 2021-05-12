# Pasos a Seguir con una Instalación Limpia de Ubuntu 20.04 Mínima.

 - Se requiere interfaz gráfica, se usa la interfaz por defecto, gnome.
 - Instalar todas las actualizaciones.
 - En una terminal.
   - Instalar programas y librerías requeridas:
     ```
     sudo apt install -y build-essential make cmake git                        ; programas
     sudo apt install -y libgmp-dev libmpfr-dev libboost-dev libcgal-qt5-dev   ; librerías
     ```
   - Descargar y descomprimir CGAL 5.2.1:
     ```
     cd ~                                                                      ; ir a directorio base para el usuario
     wget https://github.com/CGAL/cgal/releases/download/v5.2.1/CGAL-5.2.1.zip ; descargar
     unzip CGAL-5.2.1.zip                                                      ; descomprimir
     ```
   - Compilar e instalar CGAL 5.2.1:
     ```
     cd ~/CGAL-5.2.1                                                           ; ir a directorio con código fuente de CGAL 2.5.1
     cmake -B build -DCGAL_HEADER_ONLY=OFF -DCMAKE_BUILD_TYPE=Release          ; configurar cmake
     cmake --build build --config Release                                      ; compilar CGAL 2.5.1
     cd build                                                                  ; ir a directorio con CGAL 5.2.1 compilado
     sudo make install                                                         ; instalar CGAL 5.2.1 en el sistema
     ```
   - Descargar el proyecto:
     ```
     cd ~                                                                      ; ir a directorio base para el usuario
     git clone https://github.com/robz25/Proyecto1_IE0724.git                  ; obtener el proyecto
     ```
   - Compilar el proyecto:
     ```
     cd ~/Proyecto1_IE0724                                                     ; ir a directorio con código fuente del proyecto
     cmake -B build -DCMAKE_BUILD_TYPE=Release                                 ; configurar cmake
     cmake --build build --config Release                                      ; compilar el proyecto
     ```
   - Ejecutar el proyecto:
     ```
     cd ~/Proyecto1_IE0724/build                                               ; ir a directorio con el proyecto compilado
     ./Proyecto1 ../puntos.txt                                                 ; ejecutar el proyecto con el archivo de puntos provisto
     ```