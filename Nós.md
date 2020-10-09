<!---
# EXEMPLO:
# nome_do_nó (C++/Python)
## Tópicos Inscritos
* tópico (tipo): explicação breve
## Tópicos Publicados
* tópico (tipo): explicação breve
## Serviços
* serviço (tipo), client/server: explicação breve
-->

Essa página contém os nós utilizados no projeto, uma breve explicação do seu funcionamento, tópicos e serviços


# detecta_base (Python)

Esse nó tem como função localizar a base na arena baseado no uso da câmera inferior do drone, retornando as coordenadas do centro de tal base em relação às coordenadas do drone. Para isso, inicialmente, recebe a imagem captada pela câmera. Em seguida, converte tal imagem para os padrões HSV (Hue, Saturation, Value) a fim de torná-la mais fácil de filtrar (posto que o padrão RGB, para uma imagem do ambiente, restringe a captação de cores de diferentes tons e iluminação). Então, aplica máscaras sobre a foto, extraindo apenas as cores necessárias para a localização da base.

## Tópicos Inscritos
* image_rect_color (sensor_msgs/Image): frame retificado da câmera
* camera_info (sensor_msgs/Camera_Info): metadados da câmera, matriz de calibração K e coeficientes de distorção
## Tópicos Publicados
* objeto_detectado (ger_drone/Object): publica bases detectados, junto da pose estimada

***

