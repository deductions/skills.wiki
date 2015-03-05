The pitch made
--------------
The Linked Open Data already available, and especially [dbPedia.org](http://dbPedia.org), contains enough data to make some generic inference in the domain of skills management.
That's what we show here on an exemple of choosing the right person in a (semantic) database of CV's for some specific skill requirements.

Example of competence management
--------------------------------

Take for example the Joomla CMS framework.
Joomla represents a (technical) competence that a person may have.
But it would work much the same for human skills like autonomy, ability to fit in a team, etc.

Joomla is represented by this dbPedia URI :
 [http://dbpedia.org/resource/Joomla](http://dbpedia.org/resource/Joomla)
that contains a list of (RDF) property-values pairs (that you can see with the web browser).


Among the property-values pairs, you can see several that are of particular interest for reasoning about competence :

[dbpedia-owl:programmingLanguage](http://dbpedia.org/ontology/programmingLanguage)
[dbpedia:PHP](http://dbpedia.org/resource/PHP) .

[dbpedia-owl:genre](http://dbpedia.org/ontology/genre)
[dbpedia:Content\_management\_system](http://dbpedia.org/resource/Content_management_system) .

which stand for these 2 sentences:
* Joomla has programming Language PHP
* Joomla has genre Content Management System (CMS)

Now we could say:

If a person has a skill for a PHP CMS, and we look for Joomla, then this person is compatible with the requirement.

In fact, we can say such a thing in a formal way with a Controled Natural Language such as ATTEMPTO or Squall.

Then, using a SPARQL database, loaded with:

-   the dbPedia dataset
-   data about a list of person with theirs skills, activities, etc

, we can actually query for approached matches to a set of specific skills need.
