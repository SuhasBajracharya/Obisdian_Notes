Note: need to  import java.awt.event.*

Process of responding to user actions like button clicks, key presses or mouse movement in GUI.

Event
It refers to the result of users action
Eg: selecting an item on JRadio button


Event Source
AN event source is an object that generates and fires an event
Eg: JButton, JRadioButton, JTextFeilds, JCheckBoxes etc event sources
 

They are responsible to generate a response for a fired event
It responds whenever an event occurs

There are 2 major requirements for event listeners:
1) Must be registered with event source
2) Implement the methods to process the event

Action Listener 
Responsible for genereating response whenever the 
user click on Jbutton
User selects a new item in JComboBox
User checks/Unchecks in JCheckBox	

Key listener 
Responsible for generating response whenever the
User enters any key in the JTextFeild
User enters any key in the JTextArea

getText()
It is used to retrieve the value the value in JTextFeild

getSelectedItem()
it is used to retrieve values from JCoboBox
Eg: String selectedCountry = (String) countryBix.getSelectedItem();

Steps of Event Handling
Step 1: Create a class that implements the ListenerInterface
Step 2: Add or register the listener to the source
Step 3: Implement the method to receive and process the event

Should contain [[Exception handlers]]


#Programming  #Java