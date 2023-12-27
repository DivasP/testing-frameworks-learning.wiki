### A word about testing using Spring boot.

Today's world of Software Development is fast changing in terms of the changes that we have, so to cope with the changes we have to make the changes and test them locally before pushing them into the environment and being tested manually by the testing team.

For this purpose the test case can be divided into 2 main category.

1. unit test cases.
2. Integration test cases.

In the unit test cases the method is tested as an individual entity and all the calls to the other methods from there can be mocked. For that there are a lot of frameworks in the market like Mockito which can be used to mock the behavior of the caller beans.

The comes the integration testing where we want to test the end to end flow of the application.

The annotation that we use in integration testing is @SpringBootTest. This Annotation makes sure that the entire application context is up with the beans that are required by the application for running end to end.

If we only want to test the web part of the application we can slice the application context by using the @WebMVCTest annotation, when this annotation is used, the mockMVC comes into the context and that can be used to form our application request.

