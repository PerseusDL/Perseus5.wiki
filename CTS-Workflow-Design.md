## P4 to P5 conversion - Primary Source Texts

### Steps

A full transition of a text from P4 to P5 includes these steps:

1. CTS-ize
    1. Split if in composite file
        1. We need to figure out what to do with introductions, conclusions commentaries
    1. Decide on canonical citation scheme
    1. Encode the citation scheme in hierarchical markup if it isn't already
        1. We need to establish guidelines for doing this for the unusual cases and the translations
            1. e.g. stefanos pages
        1. We need to includes tests to see if existing hierarchical markup needs fixing
    1. Enter the citation scheme in the teiHeader in `<refsDecl id="CTS"/>` (See [design](https://github.com/Capitains/Toolkit/blob/master/doc/CTS-Metadata-Design.md))
    1. Make sure xml:lang attribute is in `<text/>` and in 3-char code
    1. Test CTS Scheme

2. Convert BetaCode to Unicode (if still in BetaCode)
    1. English often has betacode in notes, etc.
    2. Stella had been using Frederik's Scala version of Duke Betacode-to-Unicode converter (but has hyphen, apostrophe problem)

3. Convert to EpiDoc
    1. If in private repo, verify copyright status
        1. We need clarity on this
    1. Request new URN
    1. Copy to new filename
    1. Convert TEI
        1. Adhere to [Guidelines](https://docs.google.com/spreadsheets/d/1t2XnfYZj0H8Dq85sLM8TZq3LyUzvcc3tk8_i_2rrLDk/edit#gid=0)
        1. Dereference entities
    1. add URN to //div[@type='edition|translation']

4. Add/Update .cts metadata
   
5. Test

6. Load in CTS 5 Server+
    1. Makes available to Perseids
    1. Makes available to browse/search in Nemo

7. Update P4/P5 lookup table (we need a better solution than the [spreadsheet](https://docs.google.com/spreadsheets/d/1ioyT7_RItEN3y309ot3-ls10FoPI3x3aWJLRavyxYUk/edit#gid=0)

### Current Status of Texts

Currently, the texts in GitHub (and the CVS private canonical repo) are in any of the following states

1. CTS-ized but need citation scheme checked to be sure it meets guidelines
2. CTS-ized but not tested
3. CTS-ized but missing xml:lang
3. CTS-ized with hacks
4. Unicode with errors (hyphen, apostrophe problem)
5. Pseudo epidoc conversion (epidoc with hacks and no new URN/filename)
6. Full Epidoc conversion except URN missing
7. in private but really should be open
8. Not assigned CTS URNs at all

### Current state of Supporting Tools 

(see also [sequence diagrams](http://www.gliffy.com/go/publish/image/7880333/L.png))

1. CTS-izing
    1. [Misc. XSLT](https://github.com/PerseusDL/tei-conversion-tools)
    1. eXist packaging?
    1. Capitains Toolkit

2. Unicode    
    1. Alpheios XSLT
    1. Frederik's Scala version of Duke Betacode-to-Unicode converter
    1. Thibault's Python Tools (line numbering, betacode, entities)

3. Epidoc
    1. Catalog Request Form
    1. Stella's Scala Tools
    1. ...

4. CTS metadata
    1. Catalog Request Form
    1. inventory maker
    1. ...

5. Test
    1. Capitains Toolkit?
    1. Perseids-Client-Apps ?

6. Load
    1. eXist packaging ?

7. P4-to-P5 Lookup Table
    1. ...

8. Browsing and Searching
    1. Nemo 
    2. Ahab

9. Annotating
    1. Perseids Client Apps, Perseids

### Goal for end of Aug 2015

1. Completion of any texts mid-conversion 
    1. Any text currently in any of annotsrc, perseids and pilots inventories checked and fully CTS-ized and EpiDoc

2. Documented, repeatable and as automated as possible process to get from P4 to P5 per above steps

3. Automated test/load/update into CTS5 Repo serving Perseids and Ahab

4. All texts on the [frequently-taught list](https://docs.google.com/spreadsheets/d/15ecuKuGHN4pRZ9BYsH9TSTK15ZxSCWZhUMvURnQKYZ0/edit#gid=0) completed

5. Ahab Deployed 
   1. Where?

5. Links from Catalog to Nemo & Perseids 
   1. Exact Scope/Requirements TBD 

### Things to verify/discuss

1. Whether we can move CVS private canonical repo to GitHub private repos now 
1. CTS5/InventoryMaker requirements for enforcing copyright protection
1. What else is missing?
1. what to do with spreadsheet


## Links

[User Stories](https://docs.google.com/spreadsheets/d/1tDxP3Rt5AQmI022mP_DmC7bIoC1lYTLQP1yjyjXd5To/edit?usp=sharing)

[User Stories Sequences](http://www.gliffy.com/go/publish/image/7880333/L.png)

[Inventory Maker Design](https://docs.google.com/drawings/d/1OG3JWVvjT8bFVAhEKaMJ1yhtYg6a_xvCZeIh64vmu04/edit?usp=sharing)

[P4 TEI to P5 Epidoc Guidelines](https://docs.google.com/spreadsheets/d/1t2XnfYZj0H8Dq85sLM8TZq3LyUzvcc3tk8_i_2rrLDk/edit#gid=0)

[P4 to P5 Tracking Spreadsheet](https://docs.google.com/spreadsheets/d/1ioyT7_RItEN3y309ot3-ls10FoPI3x3aWJLRavyxYUk/edit#gid=0)

[Perseids Manual Process](https://github.com/PerseusDL/canonical/wiki/How-to-add-a-text-to-the-PerseusDL-canonical-repository-for-use-in-Perseids)