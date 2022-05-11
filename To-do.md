String Marquees:

* Some separator other than comma might be more appropriate for string marquees
* The title line is wrong if a PIR code filter is applied


Table Marquees:

* The table sometimes shows bad formatting, esp. on low resolution


PIR Codes:

* ~Verify that Eszett character ẞ is processed correctly~
* Allow different encoding "checkerboards" for different languages (the currently only one is adapted for German language) [This is solved particially as the encoding depends on a JSON file and is not hard-coded. However, the encoding algorithm is still optimized for german diacritics]
* Profile (and perhaps optimize) the calculation of PIR, as this function might be run 100.000s of times and PHPs execution time is limited
* Implement phonetic algorithms (with PIR codes on top) to allow searching without known spelling


Validation:

* Perform simple check if the SPARQL request is probably ! correct (nothing fancy, and false-positive is worse than false-negative in this case)
* ~Handle error codes from the SPARQL endpoint and forward the report what error occured~


In general:

* The (semantically wrong, but HTML5-compliant) CSS text-scrolling should also be supported if the user explicitly asks for it
* Add support for PDF
* Add support for preformatted text [Ongoing]
* Is GIF a necessary additional output format (for legacy devices or very simple browsers)?
* Implement a cache for requests of the same script performed less than 30 min ago
* Allow showing (instead of filtering by) PIR code of first column (for example, to refer to that code in further requests)
* Add support for image files that are displayed like a slide show
* Error message when opening request.php immediatly (without POST data)

Nice to have:

* Syntax highlighting (will require JS)


## Done

String Marquees:

* String marquee (not table) should have some indicator for an explicitly empty field instead of just multiple commas following each other
* String marquees should have the format (the "header" in a table) permanently visible, e.g. above the marquee.
* All spaces and hyphens of a single field are non-breaking. Breaks can only occur between two entries.


PIR Codes:

* Manage the encoding table via a config file


In general:

* Add support for ~~TTS audio files~~ SSML script
* Add OpenStreetMap as another source for PIR-relevant csv data
* Allow uploading arbitrary csv files to watch (or print, listen)
* Check if the config file for the User-agent is set