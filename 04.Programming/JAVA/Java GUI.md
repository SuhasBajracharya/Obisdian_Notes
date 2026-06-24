#Java  #Programming 
In java to interact with GUI components we use 
a) AWT 
b) Swing

In java components refer to elements that are displayed on screen 

Container 
A container refers to object that holds or stores all the components 
Example: Window, frame 

AWT
- heavyweight components(they use resources of OS)
- Components are platform dependent
- all the components are available in java.awt package

Swing
- components of Swing are platform independent
- lightweight components(they use resources of java)
- Highly customizable

JFrame
The class JFrame is used to create a window

JButton
Used to create a button

JLabel
Used to display a text

JTextFeild
Single line user input

JTextArea
Multi-line user input

JCheckBox
Multiple selection form list of options


JCheckBox


Q. Create a window with the title MyFirstApp, the width of the frame should be 450 and height should be 300

import javax.swing.JFrame;

public class Gui
{
	public static void main (String[] args)
	{
		JFrame frame = new JFrame("MyFirstApp")
		frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		frame.setSize(450, 300);
		frame.setVisible(true);	
	}
}

ComboBox 
It is a combination of text feild and drop down list
We use the class Jcombobox to create a combo box

JTextFeild allows single line of text whereas JTextArea defines multi-line text



differences between JTextFeild and JTextArea
Jtextfeild
- Allows only one line of text
- By default, there is no scrollbar

JTextArea
- Allows multiple lines of texts
- supports scrollbar via JScrollpane



JComboBox<String> genderComboBox = new JComboBox<>();
genderComboBox.addItem("Male");
genderComboBox.addItem("Female");
genderComboBox.addItem("Other");

[[Event Handling]]


