# Croatian Latin drama: a repository of data on performances

[Neven Jovanović](http://orcid.org/0000-0002-9119-399X), Nina Čengić

Faculty of Humanities and Social Sciences, University of Zagreb, Croatia

## Background
Most of the Latin drama in Croatia was written and performed in Jesuit colleges, in the period 1600-1800.

In the Early Modern period, Croatia was part of the Kingdom of Hungary - actually, the Kingdom of Croatia and Hungary (in 1102 the two kingdoms were united under one crown). Through the monarch, the kingdom was part of the Habsburg Empire. A multiethnic state, it retained Latin as its administrative, legal, and to some extent intellectual and even popular, *lingua franca*; the non-Magyar nations embraced the language both as a clearly not-Hungarian, and as a symbol of their "ancient political rights" -- which, in the case of Croatia, included rights to a certain level of autonomy. The regions that are modern Croatia, however, were in 17th and 18th century divided among the Habsburg Austrian lands, the Hungarian Kingdom, the Venetian Republic, and the tiny Republic of Dubrovnik. In that region the Jesuit order was present from 1559, establishing colleges in the first third of the 17th century (Dubrovnik, Zagreb, Rijeka, Varaždin; Požega came later, in 1698). Jesuit colleges in Croatia were part of the Jesuit Austrian province.

The Neo-Latin theatre in Croatia was not considered as a research subject at all until 2016. There are at least four reasons for the lack of interest. First, the theatre historians thought primarily about drama in the national language; second, they thought more about texts and their authors, and less about performances -- but there are few preserved texts of Neo-Latin theatre, and they are anonymous; third, the literary historians valued originality and beauty over mere functionality and engagement, they considered "educational theatre" as something of inherently little aesthetic value. Finally, there were ideological obstacles: Latin was perceived as language of the elite, "estranged from the people"; the role of religious orders in educating the nation was, for a long time, admitted only grudgingly and with suspicion.

It turns out, however, that there are records for 687 performances of plays in Latin, the majority of them taking place from 1607 to 1805, in Jesuit colleges in Zagreb (305), Varaždin (175), Rijeka (121), and Požega (69).

Selected queries in the database are presented in the CroALa portal: <http://croala.ffzg.unizg.hr/basex/drama>.

# Papers

Analyses of the corpus were presented in the following papers:

  * Nina Čengić and Neven Jovanović, Traces of Japan in Croatian Latin School Drama 1600–1800, [Japan on the Jesuit stage](http://neolatin.lbg.ac.at/past-conferences/japan-jesuit-stage), Vienna, Austria, 28-29 June 2018: the [paper](https://github.com/nevenjovanovic/croaladrama/blob/master/docs/20180629viennapaper.md) and [slides](https://github.com/nevenjovanovic/croaladrama/blob/master/docs/20180629_japan_croatia_slides.pdf)
  * Neven Jovanović, De corpore dramatum Latinorum in Croatia actorum restituendo, [17th IANLS conference](http://eventos.uclm.es/6255/detail/17th-international-congress-of-the-international-association-for-neo-latin-studies.html), Albacete, Spain, 31 August 2018: the [paper](https://github.com/nevenjovanovic/croaladrama/blob/master/docs/2018ianls_albacete.md) and [slides](https://github.com/nevenjovanovic/croaladrama/blob/master/docs/20180731_ianls_croatia_drama_slides.pdf)
  
# Explanation of a record

Collected records of performances were encoded using TEI XML elements. A commented example is on the [Annotation](Annotation) page.

# Technical details on exploratory data analysis pages

Main XQuery functions are in [drama.xqm](https://github.com/nevenjovanovic/croaladrama/blob/master/repo/drama.xqm) XQuery module.

Additional functions (adapted from the [FunctX collection](http://www.functx.com/)) are in [dramahelp.xqm](https://github.com/nevenjovanovic/croaladrama/blob/master/repo/dramahelp.xqm).

1. Landing page: [drama](http://croala.ffzg.unizg.hr/basex/drama)
   1. RESTXQ source script: [croalaDramaStart.xq](https://github.com/nevenjovanovic/croaladrama/blob/master/scripts/croalaDramaStart.xq)
   1. main XQuery functions `drama:dramachrono3, drama:tablesaeculum`
2. Performances in chronological order: [dramachrono2](http://croala.ffzg.unizg.hr/basex/dramachrono2)
   1. RESTXQ source script [DramataChrono2.xq](https://github.com/nevenjovanovic/croaladrama/blob/master/scripts/DramataChrono2.xq)
   1. main XQuery function `drama:dramachrono`
   1. performances by individual centuries -- for example, [16xx](http://croala.ffzg.unizg.hr/basex/dramachrono/16)
   1. RESTXQ source script: [DramataChronoSaeculum.xq](https://github.com/nevenjovanovic/croaladrama/blob/master/scripts/DramataChronoSaeculum.xq)
   1. main XQuery function `drama:dramachronosaec`
3. Performances by title: [dramatituli](http://croala.ffzg.unizg.hr/basex/dramatituli)
   1. RESTXQ source script: [DramataAlphabetice.xq](https://github.com/nevenjovanovic/croaladrama/blob/master/scripts/DramataAlphabetice.xq)
   1. main XQuery function `drama:dramatituli`
4. Performances by place: TBA
5. Thematic analysis: TBA
2. List sources and secondary bibliography: [dramabib](http://croala.ffzg.unizg.hr/basex/dramabib)

## Queries and RESTXQ pages
Each query in the database is represented by a HTML page on the croala.ffzg.unizg.hr server. The page is rendered by a RESTXQ script.

## The database
Data on performances is collected in an XML database and analysed with BaseX running various XQuery scripts.

## The annotations

A typical, simple record of a drama performance is annotated using the TEI XML elements; our selection is described on the [Annotation](https://github.com/nevenjovanovic/croaladrama/wiki/Annotation) page.
