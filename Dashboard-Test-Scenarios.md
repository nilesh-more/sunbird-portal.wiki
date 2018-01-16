**NOTE**
 - G: (Given) some context
 - W: (When) some action is carried out
 - T: (Then) a particular set of observable consequences should obtain


## Query Service
- Test Scenario - 1
  - G: Player App modules
  - W: When Player app is mocked
  - T: Query service factory should be there

- Test Scenario - 2
  - G: Player app is mocked
  - W: When queryService loaded 
  - T: `courseProgress`, `courseConsumption`, `orgCreation`, `orgConsumption`,and `downloadReport` data source services should be injected

- Test Scenario - 3
  - G: Player app is mocked
  - W: When createNewInstance() receive param as `courseProgress` only 
  - T: Query service should return new instance of `courseProgress` data source

- Test Scenario - 4
  - G: Player app is mocked
  - W: When createNewInstance() receive param as `courseConsumption` only 
  - T: Query service should return new instance of `courseConsumption` data source

- Test Scenario - 5
  - G: Player app is mocked
  - W: When createNewInstance() receive param as `orgCreation` only 
  - T: Query service should return new instance of `orgCreation` data source

- Test Scenario - 6
  - G: Player app is mocked
  - W: When createNewInstance() receive param as `orgConsumption` only 
  - T: Query service should return new instance of `orgConsumption` data source

- Test Scenario - 7
  - G: Player app is mocked
  - W: When createNewInstance() receive param as `downloadReport` only 
  - T: Query service should return new instance of `downloadReport` data source

- Test Scenario - 8
  - G: Player app is mocked
  - W: When createNewInstance() receive param other than `courseProgress`, `courseConsumption`, `orgCreation`, `orgConsumption`,and `downloadReport`
  - T: Query service should return error - `Invalid param. Data source not found`

## Course progress data source

- Test Scenario - 1
  - G: Player App modules
  - W: When Player app is mocked
  - T: course progress data source service file should be loaded

- Test Scenario - 2
  - G: onAfter course progress data source service injected / object is created
  - W: When client call getData() method with invalid request params. For eg, { 'identifier': {{do_1234}}, 'period': '7d' }
  - T: It should make API call, and return promise value

- Test Scenario - 3
  - G: onAfter course progress data source service injected / object is created
  - W: When client call getData() method with valid request params. For eg, { 'identifier': do_1234, 'period': '7d' }
  - T: It should make API call, parse API response and return promise value

- Test Scenario - 4
  - G: onAfter API returns valid response 
  - W: When parseResponse() function invoked
  - T: It should return required bucket data(course progress per user list)

## Course consumption data source

- Test Scenario - 1
  - G: Player App modules
  - W: When Player app is mocked
  - T: course consumption data source service file should be loaded

- Test Scenario - 2
  - G: onAfter course consumption data source service injected / object is created
  - W: When client call getData() method with invalid request params. For eg, { 'identifier': {{do_1234}}, 'period': '7d' }
  - T: It should make API call, and return promise value

- Test Scenario - 3
  - G: onAfter course consumption data source service injected / object is created
  - W: When client call getData() method with valid request params. For eg, { 'identifier': do_1234, 'period': '7d' }
  - T: It should make API call, parse API response and return promise value

- Test Scenario - 4
  - G: onAfter API returns valid response 
  - W: When parseResponse() function invoked
  - T: It should return required bucket data(course progress per user list)


## Org consumption data source 

- Test Scenario - 1
  - G: Player App modules
  - W: When Player app is mocked
  - T: org consumption data source service file should be loaded

- Test Scenario - 2
  - G: onAfter org consumption data source service injected / object is created
  - W: When client call getData() method with invalid request params. For eg, { 'identifier': {{do_1234}}, 'period': '7d' }
  - T: It should make API call, and return promise value

- Test Scenario - 3
  - G: onAfter org consumption data source service injected / object is created
  - W: When client call getData() method with valid request params. For eg, { 'identifier': do_1234, 'period': '7d' }
  - T: It should make API call, parse API response and return promise value

- Test Scenario - 4
  - G: onAfter API returns valid response 
  - W: When parseResponse() function invoked
  - T: It should return required data - graph series and block data
