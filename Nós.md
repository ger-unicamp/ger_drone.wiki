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

Esse nó tem como função localizar a base na arena baseado no uso da câmera inferior do drone, retornando as coordenadas do centro de tal base em relação às coordenadas do drone. Para isso, inicialmente, recebe a imagem captada pela câmera. Em seguida, converte tal imagem para os padrões HSV (Hue, Saturation, Value) a fim de torná-la mais fácil de filtrar (posto que o padrão RGB, para uma imagem do ambiente, restringe a captação de cores de diferentes tons e iluminação). Então, aplica máscaras sobre a foto, extraindo apenas as cores necessárias para a localização da base. Em seguida, aplica sobre a máscara um filtro de bordas, localizando o contorno da imagem recebida a fim de encontrar uma base. Então, caso a encontre, utiliza o comando de busca de quinas, aplicando sobre a imagem recebida para identificar a posição dos quatro vértices da base. Feito isso, utiliza o comando FindContour a fim de buscar as coordenadas das retas que delimitam as bordas da base, utilizando-as para obter, finalmente, as coordenadas dos vértices da base. Para tentar minimizar as chances de "falso positivo", ou seja, apontar uma base numa imagem que não a tenha, foi inserida a condição de localização de círculos, buscando verificar se dentro dos contornos encontrados há ao menos uma figura de círculo. Em caso afirmativo, pode-se afirmar que, de fato, foi observada uma base na imagem e, assim, retornando as posições de seus vértices.
Nota-se, porém, que tais coordenadas são do drone em relação à base, o que não é o intuito. Deve-se, portanto, fazer uma subsequente transformação de coordenadas, o que faz com que os valores obtidos anteriormente passem a ser coordenadas da base em relação ao drone.

## Tópicos Inscritos
* image_rect_color (sensor_msgs/Image): frame retificado da câmera
* camera_info (sensor_msgs/Camera_Info): metadados da câmera, matriz de calibração K e coeficientes de distorção
## Tópicos Publicados
* objeto_detectado (ger_drone/Object): publica bases detectados, junto da pose estimada

***

