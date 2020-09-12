## Sequence Diagram between the components

```plantuml
actor EndUser
EndUser -> "D106": search
activate EndUser
deactivate EndUser
activate "D106"
"D106"-> "D101": search
activate "D101"
"D101"-> "D106": items
activate "D106"
deactivate "D106"
deactivate "D101"
"D106"-> "D100": search
activate "D100"
deactivate "D100"
deactivate "D106"
"D100"-> "D106": results
activate "D100"
activate "D106"
deactivate "D100"
deactivate "D106"
"D106"-> EndUser: results
activate EndUser
activate "D106"
deactivate EndUser
deactivate "D106"
"TripleBuilder (D103)"-> "D101": search
activate "D101"
activate "TripleBuilder (D103)"
"D101"-> "TripleBuilder (D103)": items
activate "TripleBuilder (D103)"
deactivate "TripleBuilder (D103)"
deactivate "D101"
"TripleBuilder (D103)"-> "D100": search
activate "D100"
"D100"-> "TripleBuilder (D103)": data
activate "TripleBuilder (D103)"
deactivate "TripleBuilder (D103)"
deactivate "D100"
"TripleBuilder (D103)"-> "TripleBuilder (D103)": scrape
activate "TripleBuilder (D103)"
deactivate "TripleBuilder (D103)"
"TripleBuilder (D103)"-> "TripleStore (D103)": saveRDF
activate "TripleStore (D103)"
deactivate "TripleStore (D103)"
deactivate "TripleBuilder (D103)"
EndUser -> "D105": search
activate EndUser
activate "D105"
"D105"-> "TripleStore (D103)": SparqlQuery
activate "TripleStore (D103)"
"TripleStore (D103)"-> "D105": SPARQL Results
activate "D105"
"D105"-> EndUser: searchResults
activate EndUser
deactivate EndUser
deactivate "D105"
deactivate EndUser
deactivate "D105"
deactivate "TripleStore (D103)"
deactivate EndUser
"D101"-> JMSQUEUE: subscribe
activate "D101"
activate JMSQUEUE
deactivate "D101"
deactivate JMSQUEUE
SWIM -> JMSQUEUE: publish
activate SWIM
activate JMSQUEUE
deactivate SWIM
deactivate JMSQUEUE
JMSQUEUE --> "D101": receive
activate JMSQUEUE
activate "D101"
"D101"-> "D101": saveItem
activate "D101"
deactivate "D101"
deactivate JMSQUEUE
deactivate "D101"
D103-> D100 : Incrementally harvest resource by time
D100-> SWIMServiceConsumer: Subscription requests
SWIMServiceConsumer -> SWIM: Request for services
SWIM -> SWIMAIMFNS: Subscribe to service
SWIMAIMFNS -> SWIM: Service responses
SWIM -> SWIMTFMS: Subscribe to service
SWIMTFMS -> SWIM: Service responses
SWIM -> SWIMServiceConsumer: Proxy service responses
SWIMServiceConsumer-> D100 : Document-based database indexing
D100->D103 : Resource (JSON-LD)
D106-> D100 : browse resource (metadata and data)
D100-> SWIMServiceConsumer: Subscription requests
SWIMServiceConsumer -> SWIM: Request for services
SWIM -> SWIMAIMFNS: Subscribe to service
SWIMAIMFNS -> SWIM: Service responses
SWIM -> SWIMTFMS: Subscribe to service
SWIMTFMS -> SWIM: Service responses
SWIM -> SWIMServiceConsumer: Proxy service responses
SWIMServiceConsumer-> D100 : Document-based database indexing
D100 -> D106 : Resource (GeoJSON/JSON-LD, OpenSearch)
EndUser-> D106: Enter a query in the UI
D106-> D101: Send query in OGC API-Record (or GraphQL)
D106 <-- D101: Returns list of resources matching the query (JSON)
EndUser-> D106: Select one or more resources from the list
D106 -> D100: Request features for the selected resource OGC API-Feature (or WFS)
D106 <-- D100: Responds with a list of Features
```




== Sequence Diagrams

=== Interaction between D106 and D100/D101

.Interaction Sequence Diaggram between D106 and D100
[plantuml, format="png", id="D100ToD106SeqDiagram", width="800px"]
----
User-> D106: Enter a query in the UI
D106-> D101: Send query in OGC API-Record (or GraphQL)
D106 <-- D101: Returns list of resources matching the query (JSON)
User-> D106: Select one or more resources from the list
D106 -> D100: Request features for the selected resource OGC API-Feature (or WFS)
D106 <-- D100: Responds with a list of Features

----
== Interfaces
D100 and D101 are provided as a web service http/https to be requested as HTTP POST or GET. 

'''

'''

'''



Participant's scenario and plans going into the Sprint

'''
Note: This is an example (inspired by the OGC Testbed-16 Aviation Task) showing a _Scenario Summary Description_, an _Architecture / Wiring Diagram_ (called an _Interaction Diagram_ in the testbed task), and finally a somewhat detailed _Sequence Diagram_.

'''

=== Scenario Summary Description

'''
Note: The scenario on this example is actually a set of detailed workflows, which could be summarized to produce a _Scenario Summary Description_.

'''

==== Workflow 1

. The user performs a search for assets in the client (D106). 
. The client delegates the search to the semantic registry (D101) to discover the assets of interests using metadata criteria entered by the user.
. The semantic registry (D101) returns a set of matching assets that provide access information (distribution, services)
. The client accesses the access points (OGC APIs) (D100)
. The OGC API (D100) returns the information content to the client (D105)
. The client (D106) displays the search results to the user

==== Workflow 2

. The triple builder service searches for assets of interest in the semantic registry (D101) using search criteria
. The semantic registry  (D101)returns a set of matching assets that provide access information (distribution, services)
. The triple builder accesses the access points (OGC APIs) (D100)
. The OGC API returns the information content to the triple builder (D103)
. The triple builder (D103) scrapes/converts the data to linked data
. The triple builder (D103) saves the results RDF data in the Triple Store (D103)

==== Workflow 3

. The end-user performs a search of information in the Semantic Client (D105)
. The client sends a GeoSPARQL query to the triple store (D103)
. The triple store (D103) returns SPARQL Results
. Results are displayed in the client (D105)

==== Workflow 4

. The harvester (D101) subscribes to a messaging queue for a specific topic
. The SWIM publishes information as they come to the queue
. the Harvester (D101) is notified of the publication and scrape the information
. The harvester (D101) persists the asset information in the Semantic Registry  (D101)

=== Architecture / Wiring Diagram

uploads/5ee1011c3d4327062e6303426e501c8f/Testbed16-Aviation-Component-Interaction.png[Example Wiring Diagram]


=== Sequence Diagram

.Sequence Diagram 1
[plantuml, format="png", id="ExampleID1", width="800px"]
----
D103-> D100 : Incrementally harvest resource by time

D100-> SWIMServiceConsumer: Subscription requests
SWIMServiceConsumer -> SWIM: Request for services
SWIM -> SWIMAIMFNS: Subscribe to service
SWIMAIMFNS -> SWIM: Service responses
SWIM -> SWIMTFMS: Subscribe to service
SWIMTFMS -> SWIM: Service responses
SWIM -> SWIMServiceConsumer: Proxy service responses
SWIMServiceConsumer-> D100 : Document-based database indexing

D100->D103 : Resource (JSON-LD)

----

.Sequence Diagram 2
[plantuml, format="png", id="ExampleID2", width="800px"]
----

actor EndUser
EndUser -> "D106": search
activate EndUser
deactivate EndUser
activate "D106"
"D106"-> "D101": search
activate "D101"
"D101"-> "D106": items
activate "D106"
deactivate "D106"
deactivate "D101"
"D106"-> "D100": search
activate "D100"
deactivate "D100"
deactivate "D106"
"D100"-> "D106": results
activate "D100"
activate "D106"
deactivate "D100"
deactivate "D106"
"D106"-> EndUser: results
activate EndUser
activate "D106"
deactivate EndUser
deactivate "D106"
"TripleBuilder (D103)"-> "D101": search
activate "D101"
activate "TripleBuilder (D103)"
"D101"-> "TripleBuilder (D103)": items
activate "TripleBuilder (D103)"
deactivate "TripleBuilder (D103)"
deactivate "D101"
"TripleBuilder (D103)"-> "D100": search
activate "D100"
"D100"-> "TripleBuilder (D103)": data
activate "TripleBuilder (D103)"
deactivate "TripleBuilder (D103)"
deactivate "D100"
"TripleBuilder (D103)"-> "TripleBuilder (D103)": scrape
activate "TripleBuilder (D103)"
deactivate "TripleBuilder (D103)"
"TripleBuilder (D103)"-> "TripleStore (D103)": saveRDF
activate "TripleStore (D103)"
deactivate "TripleStore (D103)"
deactivate "TripleBuilder (D103)"
EndUser -> "D105": search
activate EndUser
activate "D105"
"D105"-> "TripleStore (D103)": SparqlQuery
activate "TripleStore (D103)"
"TripleStore (D103)"-> "D105": SPARQL Results
activate "D105"
"D105"-> EndUser: searchResults
activate EndUser
deactivate EndUser
deactivate "D105"
deactivate EndUser
deactivate "D105"
deactivate "TripleStore (D103)"
deactivate EndUser
"D101"-> JMSQUEUE: subscribe
activate "D101"
activate JMSQUEUE
deactivate "D101"
deactivate JMSQUEUE
SWIM -> JMSQUEUE: publish
activate SWIM
activate JMSQUEUE
deactivate SWIM
deactivate JMSQUEUE
JMSQUEUE --> "D101": receive
activate JMSQUEUE
activate "D101"
"D101"-> "D101": saveItem
activate "D101"
deactivate "D101"
deactivate JMSQUEUE
deactivate "D101"
D103-> D100 : Incrementally harvest resource by time
D100-> SWIMServiceConsumer: Subscription requests
SWIMServiceConsumer -> SWIM: Request for services
SWIM -> SWIMAIMFNS: Subscribe to service
SWIMAIMFNS -> SWIM: Service responses
SWIM -> SWIMTFMS: Subscribe to service
SWIMTFMS -> SWIM: Service responses
SWIM -> SWIMServiceConsumer: Proxy service responses
SWIMServiceConsumer-> D100 : Document-based database indexing
D100->D103 : Resource (JSON-LD)
D106-> D100 : browse resource (metadata and data)
D100-> SWIMServiceConsumer: Subscription requests
SWIMServiceConsumer -> SWIM: Request for services
SWIM -> SWIMAIMFNS: Subscribe to service
SWIMAIMFNS -> SWIM: Service responses
SWIM -> SWIMTFMS: Subscribe to service
SWIMTFMS -> SWIM: Service responses
SWIM -> SWIMServiceConsumer: Proxy service responses
SWIMServiceConsumer-> D100 : Document-based database indexing
D100 -> D106 : Resource (GeoJSON/JSON-LD, OpenSearch)
EndUser-> D106: Enter a query in the UI
D106-> D101: Send query in OGC API-Record (or GraphQL)
D106 <-- D101: Returns list of resources matching the query (JSON)
EndUser-> D106: Select one or more resources from the list
D106 -> D100: Request features for the selected resource OGC API-Feature (or WFS)
D106 <-- D100: Responds with a list of Features

----

.