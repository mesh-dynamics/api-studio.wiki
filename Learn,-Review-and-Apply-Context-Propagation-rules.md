# What are Context Propagation Rules

While running the meshd Test Suite, the REST APIs that are part of the Test Suite called with the static data stored as part of the Request. In other words, the values of the headers, parameters and body of the Request are picked from the stored Request in the Test Suite and sent as it is by default when the Test Suite is executed.

The above behaviour may not be fine in all use cases. Often there are cases where the values in the Request might need to dynamically supplied and these dynamics values might need to be picked from the Response of the earlier REST API calls made as part of Test Suite execution.

Here is an example use case where a user group is created and a user is added as a member to the group

POST /api/groups - This is an API create group and the response is expected to have the group id something like below

''' {
   id : 1,
   ...
   ...
}'''


POST /api/groups/<groupId>/memebers