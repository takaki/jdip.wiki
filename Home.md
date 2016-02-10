* Build system: Gradle
* Unit test: Spock
* GUI: JavaFX
* JSON: replace XML

# refactoring
## short term- inner refactoring
* Generic
* Change from array to ArrayList<T>
* remove delayed singleton initialize
* Enum - remove readREsolve
* Stream API

## middle term
* Remove null object - replace by Optional<T>, empty Collection.
* Remove inconsistence model class
* Remove setter and getter
* Remove clone; replace by copy constructor
* Simplify complex optimizations

* ~~XML parsing: W3C DOM to (XPath, Joox or JSoup?)~~
* ~~JAXB: XML to object mapping~~
* Replace Logger by standards logger (log4j)
* ~~float to VersionNUmber class~~

## long term
* Immutable class
* Spock base judge test (TestSuite fails)

# Current branch policy
* master - developing, includes change API
* test-only - add unit test, gradle related changes.
* internal-rafactoring - don't change API; same test code with test-only
 