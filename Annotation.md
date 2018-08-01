# Annotation model of Croatian Latin drama collection

[Neven Jovanović](http://orcid.org/0000-0002-9119-399X), Faculty of Humanities and Social Sciences, University of Zagreb, Croatia

Here we describe how our records look like, what does each part of a record do, and show why we have chosen that format.

## A simple example

The main part of our collection are records of performances, culled from our [sources](http://croala.ffzg.unizg.hr/basex/dramabib).

A record might look like this (it is taken from the <https://github.com/nevenjovanovic/croaladrama/blob/master/data/manifestacije/drama_performances.xml> file):

```xml

<bibl type="drama" xml:id="croala.drama.d1e15149">
               <author ref="#nn">Anonimno</author>
               <title xml:lang="lat">Bacchanalium hilaria</title>
               <title resp="#staud" xml:lang="lat">BACCHANALIA</title>
               <title xml:lang="hrv">Šaljiva igra</title>
               <note ana="žanr" resp="#fancev1937" corresp="ludus"/>
               <date when="1716" period="17xx_1_third"> 1716. </date>
               <placeName type="geonames" ref="3186886">Zagreb</placeName>
               <address>
                  <name ref="#zagreb001">Đačko kazalište isusovačke gimnazije u Zagrebu</name>
               </address>
               <note type="izvođač">
                  <orgName ref="#org001">Đaci isusovačke gimnazije u Zagrebu</orgName>
               </note>
               <note type="sadržaj"> Predstava je izvedena na latinskom jeziku. </note>
               <note type="testimonium">
                  <quote>Ad augenda ludo honesto Bacchanalium hilaria, tum hospitibus nostro
                     triclinio exceptis, tum copiosis alijs auditoribus spectanda proposuit facultas
                     oratoria.</quote>
                  <bibl>(HCZagr. Cod. Ab 130, I. 1716. 320. r. - LAW Cod. 12110, 1716. 146.
                     p.)</bibl>
               </note>
               <note type="testimonium">
                  <quote>Alteram vero ad augenda ludo honesto Bacchanalium hilaria tum hospitibus
                     nostro triclinio exceptis (quos inter erat ipse Excellentissimus loci
                     Ordinarius cum <emph>episcopo quodam Negromontano partium Graecarum e
                        Moscovia</emph>), tum copiosis alijs auditoribus spectanda proposuit
                     facultas oratoria, cuius festivi lepores non exigua voluptate spectantium
                     animos satiarunt.</quote>
                  <bibl corresp="#fancev1934">Fancev 172</bibl>
               </note>
               <note type="criticum" resp="#NČ">Fancev ima malo drugačiji citat. <bibl
                     corresp="#fancev1934">Fancev 172</bibl>
               </note>
               <relatedItem>
                  <listBibl>
                     <bibl type="staud">Staud 233</bibl>
                     <bibl type="staud" corresp="#fancev1934">Fancev 172</bibl>
                     <bibl corresp="#vanino1916">Vanino 1916</bibl>
                     <bibl corresp="#fancev1934">Fancev 1934</bibl>
                     <bibl corresp="#fancev1937">Fancev 1937</bibl>
                     <bibl corresp="#vanino1969">Vanino 1969</bibl>
                  </listBibl>
               </relatedItem>
               <ref>RHK 237</ref>
            </bibl>

```

### Explanation

The record says, basically, that a Latin play described by chroniclers as *Bacchanalium hilaria* or *Bacchanalia* was performed in 1716 in Zagreb, in a school theatre of the local Jesuit college, by students of the same college. There are two testimonia, in two different sources -- one is kept in the archive in Vienna, the other is the local college history kept in Zagreb; the latter was published by Franjo Fancev in 1936, the former by Staud. The sources differ slightly (and that is noted as well). The play was mentioned in several other publications, by Vanino (a historian of Jesuits in Croatia). Finally, it was recorded in the Repertoire of Croatian theatre, as the entry 237.

The record itself is a `bibl` [XML element](https://www.w3.org/XML/Datamodel.html), described in the [TEI Scheme](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-bibl.html) as containing "a loosely-structured bibliographic citation of which the sub-components may or may not be explicitly tagged".

The `bibl` element holds all other information that interests us.

In itself, the element has a `@type` attribute (the `@` is short for "attribute" in XML notation) saying that it is a record of a drama, and a `@xml:id`, which uniquely identifies this record -- we will refer to it, for example, in assigning a URL identifier to describe the drama: <http://croala.ffzg.unizg.hr/basex/dramasingulare/croala.drama.d1e15149>.

The element `author` should hold the name of the author, but in this case we don't have it, so we record the play as Anonymous (Croatian "Anonimno"). The `@ref` attribute repeats this information, but in a language-neutral way, and therefore easier to find and manipulate.

The three `title` elements record the name of the play, which is noted in variants, and in two languages (Latin and Croatian); the `@resp` attribute points to Staud's repertory as the source of the second Latin wariant.

Next, the `note` element is described by `ana="žanr"` as having to do with genre (Croatian "žanr"); Fancev's description suggests that the play fits one of our larger groups, provisionally (and consistently) named "ludus".

The `date` records that the play was performed in 1716 (the `@when` attribute is, again, easier to search on and to manipulate computationally), a year which belongs to the larger period of the first third of the 18th century.

The `placeName` notes the city where the play was performed (in the Geonames database, Zagreb has the unique ID number 3186886, regardless of whether we use the city's Croatian, German, of Latin name).

The `address` notes *where* in the city the performance took place; our working name for this place holds a reference `ref="#zagreb001"` which should -- once the system is complete -- point to a fuller description of the location and what was there.

In a similar way, the performers are described by a `note` element of the type "performer" ("izvođač" in Croatian), again pointing to a (future) fuller description.

The short note on contents ("sadržaj") tells the only thing the authors of the Croatian Repertoire noted -- that the play was performed in Latin.

The notes of the "testimonium" type copy respective passages from Staud's repertory and Fancev's edition of the Zagreb college chronicle, saying what is quoted (inside `quote` elements), and what is the source (inside `bible` elements).

A critical note, prepared by our team, remarks that the sources differ slightly.

The `relatedItem` group holds references to the relevant literature, each reference again recorded in a `bibl` element, and fully bibliographically described elsewhere.

Finally, the `ref` element points to our original source -- the entry number 237 in the Repertoire of the Croatian Theatre.

# Why XML?

For each format of recording data there are pros and cons. We decided on XML because: 

  * it provides *flexibility* (we don't have to have all the same fields in a record, and we can have a number of well separated "subfields" within a field)
  * it makes it easy to provide *both uniquely identifiable and human readable* data
  * it has a *reliable tool* [oXygen editor](https://www.oxygenxml.com/)) which the team has mastered -- the tool ensures that XML is well-formed and valid, both for the TEI XML Schema and for our "constrained" subset of it
  * TEI XML can also serve as a reliable, open, and well-described [archival format](http://gnosis.cx/publish/programming/xml_matters_30.html)
  * there are reliable tools with which XML data can be reformatted (exported)
  * finally, it is (relatively) easy to reshape XML to prepare HTML presentations of data and its subsets for human use, such as may be seen on the [CroALa Drama](http://croala.ffzg.unizg.hr/basex/drama) site; for this, again, the [BaseX Framework](http://basex.org/) is of great help, once you learn how to use it
  
  
