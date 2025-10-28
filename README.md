# Movie Recommendation Ontology  
*A Semantic Framework Using Protégé*

---

##  Overview  
The **Movie Recommendation Ontology** is a semantic knowledge model built using **Protégé** to represent relationships between movies, users, genres, directors, and ratings.  
It enables intelligent querying and reasoning using Semantic Web technologies such as **OWL**, **RDF/XML**, and **DL Queries**.

This ontology demonstrates how semantic relationships can be used to power recommendation systems in the entertainment domain.

---

##  Features  
- Defined core classes: **Movie**, **User**, **Genre**, **Actor**, **Director**, **Rating**, **Language**, **Country**, and **ProductionCompany**.  
- Created object properties to represent relationships such as *hasGenre*, *hasDirector*, *likesGenre*, and *hasRating*.  
- Added data properties like *movieTitle*, *releaseYear*, and *ratingValue*.  
- Applied logical restrictions and validated ontology using the **HermiT reasoner**.  
- Tested ontology through **DL Queries** for real-world movie recommendation scenarios.  
- Visualized ontology structure using **OWLViz** and **OntoGraf** tools.

---

##  Tools & Technologies  
- **Protégé 5.x**  
- **OWL (Web Ontology Language)**  
- **RDF/XML Syntax**  
- **HermiT Reasoner**  
- **DL Query, OWLViz, OntoGraf**

---

##  Example DL Queries  
```text
Movie and hasGenre value Action  
User and likesGenre value Action  
Movie and hasRating some Rating  
Rating and ratedBy value User_1  
