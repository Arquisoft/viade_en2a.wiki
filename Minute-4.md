## Organizational decisions
We will use the Kanban board integrated in GitHub in order to follow an agile methodology.
## Documentation
### Sections to complete
* Design decisions (Raúl)
* Quality requirements (Ángel and María):
  * Quality tree
  * Quality scenario
* Risk and technical debts (Sara)
* Cross-cutting concepts (Alejandro and Carlos)
* Update solution strategy and orhanizational decisions (Luis)
* Glossary
### Format decisions
We will create UML diagrams with always with the same tool to preserve visual consistency.
We will be free to draw non-UML diagrams with any tool we want.
## Development decisions
### React JS vs. React Native
If favorable conditions are met, we will try to adapt the application to the React Native framework in order to provide mobile support.
We are still debating between both technologies though, as it seems more logical to have a mobile application to create and follow routes rather than a web service. This one could be limited to managing the contacts list.
### Quality attributes
1. Availability
2. Usability
3. Interoperability
4. Performance
5. Mantainability
### Notification management
We will send POST HTTP requests to the user's inbox.
### Stored routes format
We decided to use JSON-LD files. This decision is not yet final. We will investigate LDFLEX during the week.
### User requirements
A SOLID Community or Inrupt account will be neccesary to use the application. This functionality is already implemented in the server that we have in the components' repository.
### Other decisions
We will investigate how to create routes using the Google Maps API to see if it can be used for our purposes.
## Attendance
* María Flórez Miranda
* Alejandro González Meléndez
* Carlos Manrique Enguita
* Ángel Olmedo García
* Raúl Pérez Molinero
* Luis Presa Collada
* Sara Vecino García