Test Results page contains list of all replayed requests (test-runs) till date. It displays recent 20 results run by any user in system. 

## Filters for result list
1. Filter by User: 
> 'ALL': Default filter to get result run by ALL users.
> 'ME': To show test run by current logged in user
2. Date filter:
> Any past date can be selected by user

## Test results meta data
A sample test-result contains details like who ran the Test suite, Test suite used for collections of Services, 
![Sample test result](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-4-1-sample-test-result.png)

* **User**: The user who executed the result
* **Test suite**: Test collection used for service and mock definition or recorded requests
* **Label**: Label of Test suite. Test suite may have same name but different label to uniquely identify
* **Test-Config**: Configuration settings for a test to run. Contains server/instance details.
* The RED line shows that Service doesn't match with corresponding definition in Test suite. It contains some errors due to mismatch.
* The GREEN line shows the service has matched with its definition.

Please note, there might be some services listed on left column, for which RED/GREEN line is not displayed. These services are ones not part of definition as well execution.

## What determines errors (RED line) or Success (GREEN line)?
* Mismatch in headers, request or response is flagged as error.
* Mismatch, which has a rule to ignore is not flagged. [link: Please see more about Template rules]
* Any missing/unmatched request is also deemed as an error.
* Any value, not matching with rule is flagged as error. [Example: If a rule definition expects a response filed to be number, but it appears to be a string in result, then it is an error]

## Test report details
Test report can be viewed on clicking on icon at Test-reports. [marked (1) in above image]
Test report contains the mismatch count, error counts for each service and summary of test-run as below:
![Test report page](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-4-2-test-report-page.png)

## How to find exact difference for errors?
You can navigate to Diff-View for a test-run on clicking RED/GREEN line. [marked (2) in above image]. The page would filter the results by selected service. 

### Filters
There are multiple helpful filters to switch the results:
![Diff view Filters](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-4-4-diff-view-filters.png)

* **Service and Paths:** list of available services and paths from test execution
* **Matched Requests:** It will show request(service and path combination) that are matched in test-execution and test-suit definition. **Unmatched Requests** will display results other than un-matched requests.
* **Diff type**: _All_ will show all request as well response data. Choose specific ones in filter.
* **Resolution type** It will list the error types, resolutions(as per rule defined), ignored values and their count.
* **Filters for fields**: Request Headers, Request Query Params, Request Form Params, Request Body, Response Headers, Response Body, Show fragments only
* **Search**: find a text across fields or filter by XPath

### Finding error in test-result
The filter fields containing error will be highlighted in RED, to help user quickly navigate to erroneous data.
You may scroll down the page to view more details of error. Below is an example of error, where value is mismatched.

![Errors on diff view](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/7-4-3-error-on-diff-view.png)


