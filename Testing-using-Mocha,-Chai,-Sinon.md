## Running tests
* The tests can be run by calling `npm run test` 
  * This will run both E2E and unit tests 
* To run Unit tests only, call `npm run unit`
  * This will run Karma which will run the unit tests and generate the results on code coverage 
* To run unit tests in TDD mode, call `npm run tdd`
  * This will keep karma running and rerun the test as you modify files. 

## Mocha is the testing framework
* https://mochajs.org/
* https://gist.github.com/samwize/8877226  
* Relies on suites that `describe` functionality
  * A describe can be thought of as a test suite 
  * A describe takes a description and a call back 
    * The description is the name of the suite
    * The callback is whatever tests need to be executed
  * You can have as many test suites nested within each other 
  * describe look like this 
```
describe('Array', function() {
// ^ this is the main test suite in this file
  describe('#indexOf()', function() {
    // some tests to be ran here for the indexOf() method
  })
}
```
* Mocha specifies test cases by the `it` function call 
  * each `it` takes a description and a callback function 
  * the description is the test case name
  * the callback is the test statements to be executed 
  * test statements can use either BDD (Behaviour Driven Development) or TDD (Test Driven Development)
  * BDD is just a more human readable syntax of TDD 
```
describe('Array', function() {
  describe('#indexOf()', function() {
    it('should return -1 when the value is not present', function() {
      expect([1,2,3].indexOf(4)).to.be.equal(-1)
    })
  })
}
```
  * We can use Chai for assertions  
    * http://chaijs.com/api/bdd/
    * Using BDD syntax will be easier to maintain 
    * With Chai Assertions, you can chain calls, meaning you can use syntax like this 
      * expect(true).to.equal(true)
      * expect(true).to.be.true
    * Sinon for a later time
* Mocha also has execution hooks
  * before, after, beforeEach, and afterEach
  * Theses take a description and a callback 
  * Before/after can be executed *ONCE* before/after describe/it
  * BeforeEach/AfterEach can be executed before/after *EACH* describe/it

## How can I speed my TDD testing
* When you want to run a specific it/describe just do this
```
// only this suite will ran
describe.only('', function () {})
// only this test case will be ran
it.only('', function () {})
```
* Never push that syntax to the repo 

### Some don’ts 
  * Mocha recommends not using arrow functions, lambdas 
  * https://mochajs.org/#arrow-functions 

