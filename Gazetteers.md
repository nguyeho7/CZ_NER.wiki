A vital part of a NER system is a list of named entities. For example, a list of czech names is at
    https://cs.wikipedia.org/wiki/Seznam_k%C5%99estn%C3%ADch_jmen

which can be downloaded using the wikipedia package

    pip install wikipedia

    import wikipedia`
    wikipedia.set_lang("cs")
    p = wikipedia.page("Seznam Křestních jmen")
    content = p.content().split('\n')
    f = open("output.txt", "w")
    for line in content:
        if len(line) == 0:
            continue
        if line.startswit('=='):
            continue
        f.write(line)
        f.write('\n')

Note there are some useless lines added at the end.
A list of czech addresses can be found on the czech Ministry of Interior website:
http://aplikace.mvcr.cz/adresy/

It's in XML format, which requires a bit more work

    import xml.etree.ElementTree
    e = xml.etree.ElementTree.parse("adresy.xml").getroot()
    f = open('output.txt', 'w')    
    for street in e.getiterator('ulice'):
         f.write(street.get('nazev'))
         f.write('\n')
We could possibly add city names as well?

Now we persons and organizations
