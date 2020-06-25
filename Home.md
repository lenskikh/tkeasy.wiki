**#--- Example ---**

`from tkeasy import *`

`title('cleaner')`

`labels(text="Choose file",colortext="green",font="Verdana 14 bold",background="",row=0,column=0,sticky="center")`

`buttons(text='File browse',command=selectfile,row=0,column=1,sticky="center")`

`root.mainloop()`

**#The same code with short version**

`from tkeasy import *`

`title('cleaner')`

`labels("Choose file","green","Verdana 14 bold","",0,0,"center")`

`buttons('File browse',selectfile,0,1,"center")`

`root.mainloop()`