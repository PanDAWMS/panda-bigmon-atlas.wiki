# Work with steps in request
### General description
In this section you will find how to work with steps and slices inside a single request, how to deal with broken tasks and how to extend request with new data.
### Main concepts
It's a four main concepts in the system: Request, Slice(Chain), Step, Task.
Task - instance which do actual work(data transformation).
Step - template for Task. After submitting Step parameters translated to Task or group of Tasks. Submitted Steps are not mutable, but could be cloned. Steps are hierarchical, one Step can have one ancestor and many descendants. 
Slice(Chain) - set of consecutive Steps.
Request - set of Steps.

  

 