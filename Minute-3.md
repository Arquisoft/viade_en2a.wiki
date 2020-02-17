13/02/2020 19:58-21:24 Edited by Carlos Manrique

***

## How to store the routes?

It will be saved directly as a blob inside the pod. We consider using [this](https://github.com/jeff-zucker/solid-file-client) library.
Json will be used to facilitate the handling of route data. The nodes of this will be sorted in a list. The use of the following libraries is considered: [json-ld](https://json-ld.org/), [json2rdf](https://www.w3.org/2016/01/json2rdf.html).

## Map viewer

We intend to use google maps since it is the one with the easiest and most intuitive api. However, we will design with modularity in mind and provide mechanisms to the application in order to change the map viewer if necessary.

## Map file format

We will use GeoJson

## Push notifications

A message will be sent using firebase technology including the route that is shared. The message will show a route save option, which will add it to a section in the receiver's pod.
    
It is necessary to know the other user's token to send a message directly to him.


## ReactJS vs React Native

We will start using reactJS. If the favorable conditions are met(we still have time to develop and the architecture of the application allows us) we will try to adapt the application to the React Native framework to provide mobile support

## Attendance

* María Flórez Miranda
* Ángel Olmedo García
* Raúl Pérez Molinero
* Carlos Manrique Enguita
* Luis Presa Collada
* Sara Vecino García
