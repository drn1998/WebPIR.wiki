String Marquees:

* **[DONE]** String marquee (not table) should have some indicator for an explicitly empty field instead of just multiple commas following each other
* Some separator other than comma might be more appropriate for string marquees
* **[DONE]** String marquees should have the format (the "header" in a table) permanently visible, e.g. above the marquee.
* **[DONE]** All spaces and hyphens of a single field are non-breaking. Breaks can only occur between two entries.
* The title line is wrong if a PIR code filter is applied


Table Marquees:

* The table sometimes shows bad formatting, esp. on low resolution


PIR Codes:

* Verify that Eszett character ẞ is processed correctly
* Allow different encoding "checkerboards" for different languages (the currently only one is adapted for German language)
* **[DONE]** Manage the encoding table via a config file
* Profile (and perhaps optimize) the calculation of PIR, as this function might be run 100.000s of times and PHPs execution time is limited
* Implement phonetic algorithms (with PIR codes on top) to allow searching without known spelling


Validation:

* Perform simple check if the SPARQL request is probably ! correct (nothing fancy, and false-positive is worse than false-negative in this case)
* Handle error codes from the SPARQL endpoint and forward the report what error occured


In general:

* The (semantically wrong, but HTML5-compliant) CSS text-scrolling should also be supported if the user explicitly asks for it
* Add support for PDF [**UPDATE** PDF support _kinda_ exists: Select Static HTML Page and create a PDF with a web browser supporting this feature]
* Add support for preformatted text
* Add support for ~~TTS audio files~~ SSML script **[DONE]**
* Is GIF a necessary additional output format (for legacy devices or very simple browsers)?
* Implement a cache for requests of the same script performed less than 30 min ago
* **[DONE]** Add OpenStreetMap as another source for PIR-relevant csv data
* **[DONE for URLs]** Allow uploading arbitrary csv files to watch (or print, listen)
* Allow showing (instead of filtering by) PIR code of first column (for example, to refer to that code in further requests)
* Add support for image files that are displayed like a slide show
* **[DONE]** Check if the config file for the User-agent is set


Nice to have:

* Syntax highlighting (will require JS)