# Work with steps in request
### General description
In this section you will find how to work with steps and slices inside a single request, how to deal with broken tasks and how to extend request with new data.
### Main concepts
It's a four main concepts in the system: Request, Slice(Chain), Step, Task.
* Task - instance which do actual work(data transformation).
* Step - template for Task. After submitting Step parameters translated to Task or group of Tasks. Submitted Steps are not mutable, but could be cloned. Steps are hierarchical, one Step can have one ancestor and many descendants. 
* Slice(Chain) - set of consecutive Steps. Slice also could store some common for these Steps data.
* Request - set of Steps and some common bookkeeping values. 
## Working with steps
On request page Steps are grouped by Slices:

pic1

Each Step could have one of the following states:
* Default - orange background with black border. Step will become a Task after Approval(Submitting).
* Approved(Submitted) - orange background with green border. Step was submitted for tasks creation. Step are nor mutable.  If no problem occurs, link on Tasks for this Step will be placed below it. 
* Waiting - orange background with blue border. Step will be approved after Task created from first Step in Slice reaches some goal(e.g. 50% done).
* Skipped - white background with black or green border. Needed for bookkeeping and input search. Step will not be used for Task creation.

Also if Slice has a Step with yellow background, it is the link to the Step from other Slice, which are parent for this Slice Steps.

pic2 

To approve and by that submit Steps user could use 'Approve' or 'Approve only steps before' button. Clicking 'Approve' command to approve all Steps in selected Slices is sent. In some cases(e.g. for MC) only first Step will be submitted, other will be changed to "Waiting" state.

pic3

Button 'Approve only steps before' sends command to submit only steps before value in the to this button list box.

pic4 

If approved Step has no Tasks defined it status could be changed back to default by clicking Reject button. It could be useful if problem is spotted immediately or Tasks were not created because of any problem.

picwithreject

It's two ways to make Step skipped: 1) using pattern(link) for many slices 2) for individual slice by clicking on slice top fields or '+':
picSliceExtension

and clicking on Step name which should be changed until it background becomes white:
picSkip

Step parameters could be changed using several ways: "edit(save)" form, "Bulk steps modification" form, using pattern. Step is modified on client side without propagating changes to the server. When any Steps in a Slice are changed, Slice has "edit(not saved)" state. Steps could be saved by clicking on 'Save' button:  
 