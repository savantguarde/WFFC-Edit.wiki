When we first covered dialogues, we looked at a simple example using only a dialogue resource and a callback function to handle messages for button and control functionality. This is fine for these simple dialogues but in the tool we use a custom  dialogue class (see selectDialogue.h for the object selection functionality and starting it with its own "create()" method (see menueditselect() in MFCmain.cpp).  This way of workings means we cannot specify a message handler and work as we did before. 

Instead, we have to use the functionality of the message mapping system (see the macros at the top of MFCmain.cpp and selectdialogue.cpp).  The message map allows us to map messages to be handled by distinct messages.  These messages can range thru many different types but we are interested in intercepting messages from button presses.  

If you examine selectDialogue.cpp and .h you will see an example of how this is setup->

**in the message map (cpp file at the top) we have:**
`ON_BN_CLICKED(IDOK, &SelectDialogue::OnBnClickedOk)	`

**in the cpp we have**
`void SelectDialogue::OnBnClickedOk()`
`{`
	`// TODO: Add your control notification handler code here`
	`CDialogEx::OnOK();`
`}`

**and in the .h**
`afx_msg void OnBnClickedOk();`

These three components allow the button click for the ok button to be mapped to the "OnBnClickedOk()" method.  this method can then do any processing required. Access other assets in the dialogue box (text boxes etc).  

So for a new button: 

1. Create a new method prototype in the header (note that you NEED the afx_msg prefix for the message map to be able to use it. 
2. Define the method in the .cpp file.  at first just fill out a blank method so we can get things up and running before adding any complexity.
3. add in the new map into the message map that ties the method to the button you wish. in the example here, the button is the IDOK button,  all the buttons you create will have an ID.  To determine the ID of any control in a dialogue box, Select it in the resource editor for the dialogue box and the properties tab will contain the ID value. Placing the ID for your custom button should correctly bing that button press to your custom method. 

