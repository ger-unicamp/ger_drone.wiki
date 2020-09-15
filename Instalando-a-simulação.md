Antes de instalar o simulador, tenha instalado o ROS Melodic em um Ubuntu 18.04 (ou uma máquina virtual)

Para instalar o simulador, basta seguir os seguintes passos:

1. Instalar o uav_core

   1. Clonar o pacote para seu workspace (para a pasta /src dentro do workspace):
https://github.com/ctu-mrs/uav_core
       1. Caso você ainda não tenha criado o workspace, execute o item 3 do tutorial de instalação do ROS: http://wiki.ros.org/pt_BR/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

   1. Executar o script para instalar dependências:
Dentro da pasta do recém clonador repositório, executar:

      ```bash 
        $ ./installation/install.sh 
      ```

    1. Compilar o pacote (na pasta raiz do workspace, executar catkin_make)

         > Por algum motivo, minha compilação gerou um erro de permissão com o arquivo "circle_flier.cfg". Ao alterar as permissões do arquivo, o erro foi resolvido:
        ```bash
          $ cd ~/catkin_ws/src/uav_core/ros_packages/mrs_uav_testing/cfg  
          $ chmod a+x+w+r circle_flier.cfg
        ```

1. Instalar a simulação
   1. Clonar o pacote para seu workspace (para a pasta /src dentro do workspace):
    https://github.com/ctu-mrs/simulation
   1. Executar o script de instalação (dentro da pasta do repositório):
        ```bash
        $ ./installation/install.sh
        ```
   1. Build o workspace (na pasta raiz dele, executar catkin_make)



1. Baixar a arena
   1. Clonar o pacote para o workspace: https://github.com/LASER-Robotics/Petrobras_Challenge
   1. Build o workspace

1. Salve o arquivo como descrito no começo do vídeo: https://www.youtube.com/watch?v=aM0vAr_YDT8&feature=youtu.be