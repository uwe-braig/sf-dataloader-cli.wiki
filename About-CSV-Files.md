Although Salesforce Data Loader allows to configure several details of the files format, all the commands in this module assume a fixed format for consistent handling. This means:
* Files are always [UTF-8](https://de.wikipedia.org/wiki/UTF-8) encoded.
* There MUST NOT be a Byte-Order-Mark (BOM) at the beginning of the file. 
  * See [Wikipedia: Byte order mark](https://en.wikipedia.org/wiki/Byte_order_mark) for some more background.
  * Key statement here is: _"The Unicode Standard permits the BOM in UTF-8, but does not require or recommend its use."_
* For other key aspects of the .csv file format, see [RFC-4180](https://datatracker.ietf.org/doc/html/rfc4180), esp. section _"2. Definition of the CSV Format"_
* For Salesforce specific considerations, see [Prepare a CSV File for an Import or Update in Salesforce](https://help.salesforce.com/s/articleView?id=000381876&type=1). There are also some helpful links to other articles with helpful information, e.g.:
  * Special attention to date/time formats, see [Format the 'Date' and 'Date Time' data in a CSV file](https://help.salesforce.com/s/articleView?id=000385167&type=1)
  * Tips for Excel users in [Convert your spreadsheet into CSV format](https://help.salesforce.com/s/articleView?id=000387738&type=1)
