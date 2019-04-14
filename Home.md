# Welcome to the UOC_Webscraping_reservoirs wiki!

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2d/Embalses_desde_Gebara.JPG/1200px-Embalses_desde_Gebara.JPG)
Source: Wikipedia

## UOC_Webscraping_reservoirs

### Miembros del Grupo:

* **G. Canales** - *MSc Data Science, UOC* - [CanalesG](https://github.com/canalesg)
* **A. Centelles** - *MSc Data Science, UOC* - [ACent1](https://github.com/Acent1)


***


### Carpetas y ficheros:

* **Memoria_web_scraping_20190414.pdf**: memoria de la práctica de Web scraping
* **README.md**: descripción del proyecto y los ficheros asociados.
* **src** (carpeta):
  * **embalses.py**: Fichero python que contiene el codigo que realiza el web scraping. El programa extrae información del ministerio de transición ecológica, relativa a los embalses de toda españa.
  * **main.py**: Fichero python que contiene el programa principal
* **data**(carpeta):
  * **embalses.csv**: Fichero plano que contiene la información extraída mediante web scraping.


***


El fichero embalses.csv contiene la siguiente información, que se extrae de cada embalse:

* Nombre del embalse
* Agua embalsada (HM3)
* Porcentaje	
* Variacion semana Anterior (HM3)
* Porcentaje variacion semana anterior	
* Capacidad	
* Misma Semana (Med. 10 Años) (HM3)
* Porcentaje misma semana (Med. 10 años)	
* Cuenca
* Provincia
* Municipio
* Presa
* Rio
* Tipo de Presa
* Año de construccion final
* Superficie

Así como información sobre el uso del embalse:

* Abastecimiento
* Riego
* Electricidad
* Industrial
* Pesca
* Navegación
* Baño
* Pic-nic
* Restaurantes
