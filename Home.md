
AUK V1:
 
This module aims to increase the reusability of the testing suite which can be used, during CI/CD by the DevOps and developers. Its aim is not to replace the existing testing environment or tools. With the help of this module, we aim to introduce API testing in every step of a sprint development.

Environments :
1) postman collection with testing modules written by javascript
2) library of python(i.e. Matplotlib, Document, parse_json, Numpy and JSON)
3) Newman, a command-line collection runner for Postman
4) Jenkins


Our goal is to take the collection extracted from postman which is in JSON format. And execute the collection with the help of Newman. And generate the result which is also in JSON format. We additionally built additional documentation generation tools which will help us to generate custom reports for all the test done inside of the collection.


Future goals:
1)a complete end to end Jenkins integration
2) Extend this module to do the automatic parametrization
