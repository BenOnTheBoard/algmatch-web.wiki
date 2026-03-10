The old protractor end to end tests have two main problems:
1) protractor hits its end of life in August 2023,
2) they excessively check all the details of the page.

The app now uses Cypress for its e2e testing and tests the simple user journey of navigating to specific algorithm and stepping through it using the playback controls. This removes dependence on the exact text and styling information and should therefore make the tests much easier to maintain going forward.