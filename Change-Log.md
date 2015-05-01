### v0.2.1 - published 5/1/2015
* Added VPORT (ViewPort) table support
* Misc refactoring of table parsing code
* Refactored tests for tables and blocks sections
* Fixed error handling in ```parseStream``` so that errors are not thrown, but sent in the callback instead

### v0.2.0
* Changed structure of tables section so that tables had properties, and the records are nested within them.
* Added more support for block properties