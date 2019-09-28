Contribution:
Nikhitha: Functionality of CRUD operations, Video
Dileep: Documentation and Code

ASSIGNMENT 6
CRUD API USING YARGS

![](https://github.com/NikhithaKolluri8563/SourceCode/blob/master/Assignment6/CRUD.png?raw=true)
 
Authored by 
Nikhitha Kolluri
Dileep Reddy Peddakam
Introduction

Objective: 
	Implementing CRUD operations on customer data or details using YARGS.

Features:
	Create: This operation creates a customer record with the information we provide, like the customer details. While creating we need to give all the required details.
	Read: After performing any operation on the record, if we wish to view all the customers records or a specific customer record, then we can perform this operation. This has two options
o	Single record: In this option we need to provide the customer Id we intend to view.
o	All records: If we want to view all the customer records, we can just opt this option, then all the available customer records would be displayed.
	Update: If we want to update a customer record, this operation enables us to do that. We need to provide all the fields, then based on the customer Id, that specific record gets updated. You can also view the updated record.
	Delete: Delete operation allows us to remove or delete a customer record. To delete a record we need to provide the customer Id. Then that specific customer record gets deleted.
Design:
	Technologies used:
o	Node
o	Express
o	YARGS
	Implemented CRUD operations using YARGS module
 ![](https://github.com/NikhithaKolluri8563/SourceCode/blob/master/Assignment6/1yargs.png?raw=true)

	Creating a customer record. Here we have provided customer details such as customer Id, customer email and customer name. The provided customer details will be stored. We can also view them in the notes-data.json. You can also view by using the read or list option.
![](https://github.com/NikhithaKolluri8563/SourceCode/blob/master/Assignment6/2create.png?raw=true)
 

	Reading or Listing record/s. You can view the customer records in two ways. One way you can view all the present customer records. Second way, you can provide a customer Id and can view that specific customer record.

 ![](https://github.com/NikhithaKolluri8563/SourceCode/blob/master/Assignment6/3list.png?raw=true)

![](https://github.com/NikhithaKolluri8563/SourceCode/blob/master/Assignment6/4read.png?raw=true)

 

	Deleting a record. We can delete a customer’s record easily just by providing his customer Id. After deleting the record you can view all the records to check whether the specific record is deleted or not.
 
![](https://github.com/NikhithaKolluri8563/SourceCode/blob/master/Assignment6/5delete.png?raw=true)
	Updating a record. If you wish to update any details of the customer, we can do that with this option. We need to provide all the details of the customer record, then the changed details will get updated and the other details remain the same.

 ![](https://github.com/NikhithaKolluri8563/SourceCode/blob/master/Assignment6/6update.png?raw=true)
