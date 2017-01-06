Welcome to the us_address_parser wiki!

For usage - see UsAddressParserTest.java unit test.

Usage samples could be found in JUnit test - com.skovalenko.geocoder.address_parser.test.UsAddressParserTest.java
_All addresses below look weird, but these are real/valid US Addresses and are parsed correctly._
### Sample of usage :

***

* `ParsedUsAddress pa = parser.parse(new UnparsedAddress("13101 James E Casey Ave", "Englewood", "80112"));`
* `pa = parser.parse(new UnparsedAddress("536 1/2 Michigan St","Evanston","60201"));`
* `pa = parser.parse(new UnparsedAddress("435-IV Commerce Blvd. "," Washington "," 15301"));`
* `pa = parser.parse(new UnparsedAddress("N50W5200 Commerce Blvd. "," Washington "," 15301"));`
* `pa = parser.parse(new UnparsedAddress("2C200 Commerce Blvd. "," Washington "," 15301"));`
* `pa = parser.parse(new UnparsedAddress("12 1/4 A Commerce Blvd. "," Washington "," 15301"));`

***
