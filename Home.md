Welcome to the tkeasy wiki!
**#--- Example ---**
`from tkeasy import *`

`title('cleaner')`
`labels(text="Choose file",colortext="green",font="Verdana 14 bold",`
       `background="",row=0,column=0)`
`buttons(text='File browse',command=dialog,row=0,column=1)`

`root.mainloop()`

**#The same code with short version**
`from tkeasy import *`

`title('cleaner')`
`labels("Choose file","green","Verdana 14 bold","",0,0)`
`buttons('File browse',dialog,0,1)`

`root.mainloop()`