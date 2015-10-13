This is about the best way of referencing other data in one question/answer view.

To understand the requirement, consider first of all that to reference a field in an Anki card, one simply writes `{{fieldname}}`.  That however is the limit of Anki's scope.

Since JackRose views are XHTML, the corresponding notation is `<field name="fieldname"/>`.  It will also be necessary to allow the Anki-style notation within attribute values, since the XML would be passed verbatim and not substituted.

However, JackRose is more ambitious (or complicated, depending on the point of view) in that it will allow for data in a view to be taken from multiple tables.  To understand the motivation for this, consider the example of a Spanish to English vocabulary.  One might conflate the two words _arrasar_ (to devastate or raze) and _arrastrar_ (to drag) and thus would want a _cf._-style note or comment on the respective cards.  Of course, one can just add a comment field but this is unstructured and personalises the table because different users will want different comments, according to what words they conflate.  So the proper solution is a second table, called _conferanda_ or _associations_, which associates a word with those similar, and the view displays whatever rows are set up in that table.

At this stage I don't know what form the reference will take.  The first step is to define a datasource (database table) in ones .cfg:

    <datasource label="conferanda-spanish" form="Postgres" server="localhost" port="9010" database="learning" namespace="all" table="conferanda-spanish"/>
    <!-- no views;  external references only --!>

then in the view:

    <field source="conferanda-spanish" row-pre="<i>cf.</i>" row-post="<br/>" row-inter="="/>

which would perform something like a SQL SELECT on the table and format the results.