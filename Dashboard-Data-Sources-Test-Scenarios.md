**NOTE**
 - G: (Given) some context
 - W: (When) some action is carried out
 - T: (Then) a particular set of observable consequences should obtain

##

- Test Scenario - 1
  - G: Player App modules
  - W: When Player app is mocked
  - T: It should contain
    - course progress data source service
    - course consumption data source service
    - org creation data source service
    - org consumption data source service
    - download report data source


## Course progress data source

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
