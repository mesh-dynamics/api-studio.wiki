The API Request/Response pairs are grouped and stored under two types of containers in meshd, the following are those

1. Collection
2. Test suite

A Collection is a mutable set where any new Request/Response pairs can be added or existing one can be removed. It is also possible to edit the existing Request/Response pair's content. A collection can be created either manually using API Editor or by converting an existing Test-suite.

A Test suite is an unmutable set of Request/Response pairs along with the assertion rules. In End to End testing use cases, Test suites are generally created by capturing API Traffic through mesh listeners integrated with the target application at each service.

There are cases where the Test suites created through recording the API Traffic might need some manual update or one might need to add addition variant of the Request/Response pairs into the Test Suite or might want to remove some of them. As the Test suites are immutable, this is not possible directly on the Test suite, so to achieve the same, the following steps can be followed

1. Convert Test suite to a collection 
2. Edit the collection as required
3. Convert the collection back to Test Suite



## How to create Test suite from a collection?

1. A user collection can be used to create a Test suite.
2. Following are different ways using which a request can be added to a User Collection

    **(A) Create a fresh request**
* Navigate to API Client page
* Start a fresh new tab
* Add a URL. Select a service from dropdown to fetch endpoint
* Add any required Authorization headers, params
* `Run` the request. 
* `Set as reference` to copy the response headers, response body, request trace, request params from RHS to LHS.
* `Save` the request. It will ask a User Collection to select. Create one if required.
![Create a fresh request](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-1.png)

    **(B) Edit and Copy an existing request from History or User's collection**
* Open a request from History or User Collection tab in API Client page
* You can edit headers/params/request body/response body/response status code of this request.
![Edit and copy existing request](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-2.png)

* If request is opened from an existing collection you can `Save As` option under `Save` button and select a User collection. This would copy the request to desired collection

    **(C) Copy/edit a request from existing test-suit or other user's collection**
* Navigate to 'API Catalog' page (1)
* Select `Test Suit` or `Collections` from `SOURCE` dropdown (2)
* Select a collection. This should open the Service request list on right side. (3)
* Select the required request (4)
* Click `View` (5)
(Above 1-5 steps in below image)
![Copy from test-suit](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-3.png)

* Step 5 should navigate to API Client page and open selected requests in separate tabs.
* These requests can be edited and saved as mentioned in [Link to above items here] 

3. Convert User Collection to test-suit
Follow below steps above created User Collection to test-suit
* Navigate to API catalog page (1)
* Select `Collection` from `SOURCE` dropdown (2)
* Select last created User Collection from dialog box (3)
* Click `Convert to Test Suite` button (4)
![Convert User Collection to test-suit](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-4.png)

* This should open a dialog box
* Edit the name of test-suite if you wish to (5)
* Click on `Save` button (6)
* You can validate the same by selecting `Test Suite` in Source and selecting the newly created collection from dialog box for `Select Test Suite`
![Dialog box](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-5.png)

4. Running the tests using this test suite [Link to test-runner for test suite running wiki]

## Additional tips for editing

### Create an empty service with a status code
* Go to API Client page and add a new Tab
* Add a URL to test (1)
* Update the request method type (POST, GET, PUT etc) (2)
* Update the status code (3)
![Create an empty service with a status code](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-6.png)

* Save to user collection
This request is helpful to test an expected URL to return specific Status code. It could be to test 404 Not found URL data.

### Add a custom mock request
* Create an empty service as above
* Expand the `TRACE` on service request (1)
* Click on `Add Mock Request` (2)
* This should open a dialog box (3)
* Update the service name (4) and API Path (5)
* Click `Save` (6)
* This should add the mock service to `Trace`
* Select the created service (7)
* Update the path (8), request params (9), response text (10) and response status code
* Save the request

![Add a custom mock request](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-7.png)
![Add a custom mock request](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-8.png)
![Add a custom mock request](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-5-9.png)

Adding a mocked request is useful in case where we create a request from scratch, this request calls an egress request equivalent to added mocked service, then the custom response will be served to test-run.


