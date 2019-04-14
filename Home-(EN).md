# Welcome to the UOC_Webscraping_reservoirs Wiki!

***

## UOC_Webscraping_reservoirs

### Group members:

* **G. Canales** - *MSc Data Science, UOC* - [CanalesG](https://github.com/canalesg)
* **A. Centelles** - *MSc Data Science, UOC* - [ACent1](https://github.com/Acent1)


![](https://upload.wikimedia.org/wikipedia/commons/5/5e/Water_drop_001.jpg)
_Source: Wikipedia_


### Folders and files:

* **Memoria_web_scraping_20190414.pdf**: final document for the project
* **README.md**: project and files description.
* **src** (carpeta):
  * **embalses.py**: Python file including code for web scraping. It extracts information from the Spanish Ministry of Environment, corresponding to all reservoirs in Spain.
  * **main.py**: Python file with the main script for running the web scraping
* **data**(carpeta):
  * **embalses.csv**: Plain file with extracted information with the web scraping code.


***


The file embalses.csv contains following information, which is extracted from each reservoir:

* Name of the reservoir
* Reservoir water (HM3)
* Percentage Variation Previous week (HM3)
* Capacity
* Percentage Same Week (Med. 10 Years) (HM3)
* Basin percentage
* Province
* Municipality
* Dam
* River
* Type of Dam
* Year of final construction
* Surface

As well as information about the use of the reservoir:

* Provisioning
* Irrigation
* Electricity
* Industrial
* Fishing
* Navigation
* Bathing
* Pic-nic
* Restaurants
