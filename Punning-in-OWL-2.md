In order to support extensibility it is useful to create new sub-categories for any category already defined. But at some times it would be useful to give those categories concrete properties, either for linking those to other classes or providing numeric textual data. In OWL 1 you needed to create separate individuals in order to give it those properties. This is no longer needed in OWL 2 and reasoners compliant with that. 
Punning refers to the practice of using the same name for both an object and a class, and use it “as a” class or object or even both where appropriate; e.g., we could use Queen both as a class and as an object, and then consider its super classes and the classes it is an instance of. OWL 1 DL required a strict separation between the names of, e.g., classes and individuals. OWL 2 DL relaxes this separation somewhat to allow different uses of the same term, e.g., Eagle, to be used for both a class, the class of all Eagles, and an individual, the individual representing the species Eagle belonging to the (meta)class of all plant and animal species. However, OWL 2 DL still imposes certain restrictions: it requires that a name cannot be used for both a class and a datatype and that a name can only be used for one kind of property. The OWL 2 Direct Semantics treats the different uses of the same name as completely separate, as is required in DL reasoners. 

Using punning we can define for example that Order complements Complexity in design. 
```
:Order a owl:Class;
   rdfs:label "Order"@en;
   rdfs:subClassOf :AestheticFunction;
   :complements :Complexity.  
```

Then we can define Symmetrical as a sub-class of Order, and that it is complement of Asymmetrical.
```
:Symmetrical a owl:Class;
    rdfs:label "Symmetrical"@en;
    rdfs:subClassOf :Order;
    :complements :Asymmetrical.   
```

Child class does not inherit the properties of punned parent class. If we make a SPARQL query:
```
SELECT ?subject ?object
	WHERE { ?subject :complements ?object }
```
We get only subject-object pairs:
```
Order complements Complexity
Symmetrical complements Asymmetrical
```
We can get the properties defined also in parent class hierarchy with query:
```
SELECT ?subject ?object
	WHERE { {?subject :complements ?object.} UNION 
                              { ?subject rdfs:subClassOf ?parent. ?parent :complements ?object.} }
```
As a result we now get :
```
Order complements Complexity
Symmetrical complements Asymmetrical
Symmetrical complements Complexity
```