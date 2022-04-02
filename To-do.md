String Marquees:

* String marquee (not table) should have some indicator for an explicitly empty field instead of just multiple commas following each other
* Some separator other than comma might be more appropriate for string marquees
* **[DONE]** String marquees should have the format (the "header" in a table) permanently visible, e.g. above the marquee.


Table Marquees:

* The table sometimes shows bad formatting, esp. on low resolution


PIR Codes:

* Verify that Eszett character ẞ is processed correctly
* Allow different encoding "checkerboards" for different languages (the currently only one is adapted for German language)
* Manage the encoding table via a config file
* Profile (and perhaps optimize) the calculation of PIR, as this function might be run 100.000s of times and PHPs execution time is limited

In general:

* The (semantically wrong, but HTML5-compliant) CSS text-scrolling should also be supported if the user explicitly asks for it
* Add support for PDF, preformatted text and TTS audio files
* Implement a cache for requests of the same script performed less than 30 min ago
* Add OpenStreetMap as another source for PIR-relevant csv data
* Allow uploading arbitrary csv files to watch (or print, listen)
* Allow showing (instead of filtering by) PIR code of first column (for example, to refer to that code in further requests)