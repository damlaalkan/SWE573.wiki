Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.
Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others.

Wikidata also provides support to many other sites and services beyond just Wikimedia projects! The content of Wikidata is [available under a free license](https://creativecommons.org/publicdomain/zero/1.0/), [exported using standard formats](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Database_download), and [can be interlinked to other open data sets](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Data_access#How_can_I_get_data_out_of_Wikidata?) on the linked data web.

For a complete starters’ guide, visit the [community portal](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Community_portal).
Learn about Wikidata

What is Wikidata? Read the [Wikidata introduction](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Introduction).
Explore Wikidata by looking at a featured showcase item for author [Douglas Adams (Q42)](https://www.wikidata.org/wiki/Q42).
Get started with Wikidata's [SPARQL query service](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:SPARQL_query_service/Wikidata_Query_Help).
Contribute to Wikidata

Learn to edit Wikidata: follow the [tutorials](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Tours).
Work with other volunteers on a subject that interests you: [join a WikiProject](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:WikiProjects).
Individuals and organizations can also [donate data](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Data_donation).
Meet the Wikidata community

Visit the [community portal](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Community_portal) or attend a [Wikidata event](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Events).
Create a [user account](https://www.wikidata.org/wiki/Special:CreateAccount).
Talk and ask questions on the [Project chat](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Project_chat), [Telegram groups](https://meta.wikimedia.org/wiki/Special:MyLanguage/Telegram#Wikidata), or the [live IRC chat](irc://irc.libera.chat/wikidata)[connect](https://web.libera.chat/?channel=#wikidata).
Use data from Wikidata

Learn how you can [retrieve and use data from Wikidata](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Data_access).


__Wikidata Query Service__

The Wikidata Query Service (WDQS) provides a way for tools to access Wikidata data, via a SPARQL API. See the beta at [http://query.wikidata.org/](https://query.wikidata.org/)

You may find example SPARQL queries in Examples segment :

![image](https://user-images.githubusercontent.com/28626390/195149528-80a35263-ca40-4553-b308-a857683352ad.png)

And you can see the example queries :

![image](https://user-images.githubusercontent.com/28626390/195149426-33253d17-f30b-4d97-a75a-b1f613393093.png)

To get help to build query you can use "Query Builder" feature https://query.wikidata.org/querybuilder/?uselang=en 

![image](https://user-images.githubusercontent.com/28626390/195149868-0e414ffc-99d0-41c7-a3e3-75f9251cb795.png)

You may find an example query:


![image](https://user-images.githubusercontent.com/28626390/195153113-4ad4ae05-c54b-409f-98fa-ca2c389bbd1b.png)

Run the query:

![image](https://user-images.githubusercontent.com/28626390/195153247-59d3e938-cb49-46f7-ad85-ed0da2f2d937.png)

You may reach the dataset:

![image](https://user-images.githubusercontent.com/28626390/195153317-82bf91ff-188d-410b-8369-0a284f0cc298.png)


You may find the sample query in the below:

SELECT DISTINCT ?item ?itemLabel WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]". }
  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P19 ?statement0.
      ?statement0 (ps:P19/(wdt:P279*)) wd:Q406.
      ?item p:P106 ?statement1.
      ?statement1 (ps:P106/(wdt:P279*)) wd:Q177220.
      ?item p:P21 ?statement2.
      ?statement2 (ps:P21/(wdt:P279*)) wd:Q6581072.
    }
    LIMIT 100
  }
}




