### < [Back](java.md)
# Swing GUI
---
- Background
    - Abstract Window Toolkit (AWT)
        - AWT was Java's original GUI library used for creating window-based applications.
        - It provides basic components such as buttons, labels, text fields, and menus, relying on the native operating system's GUI components.
        - It was part of the _java.awt_ package and uses native platform components, leading it to be platform-dependent in appearance.
        - It provided basic GUI controls and event-handling mechanisms, and serves as the foundation on which Java Swing is built.
    - Java Foundation Classes
        - It is the set of GUI components that simplify desktop applications.
        - There is a common misconception that programmers think; JFC and Java Swing are one and the same thing, but that is not the case.
        - JFC contains Java Swing, and quite a number of other items:
            - Cut and paste — clipboard support.
            - Accessibility features — aimed at developing GUIs for users with disabilities.
            - Desktop Colors Features — introduced in Java 1.1.
            - Java 2D — has improved colors, images, and text support.
- Java Swing
	- Definition:
		- Is a Graphical User Interface (GUI) toolkit, that is part of the JFC.
		- It provides a rich set of lightweight components for building desktop applications, all with a more flexible and feature-rich interface than AWT.
		- The JFC provides a wide variety of GUI components such as buttons, labels, trees, and trees.
		- It also supports a pluggable Look and Feel, allowing applications to have a customized appearance.
		- JFC is platform-independent, allows applications to run consistently across different operating systems.
	- Swing Classes Hierarchy
		- The core GUI components such as _JFrame_, _JButton_, _JLabel_, _JCheckBox_, _JList_, and _JProgressBar_ are derived from base classes like _Container_, _JComponent_ within the Java Swing Framework.
	- Features of Java Swing:
		- Platform Independent
			- Swing components provide a consistent GUI across different operating systems without depending on native OS controls.
		- Lightweight Components
			- Swing components are written entirely in Java and do not rely on platform-specific system resources.
		- Pluggable Look and Feel 
			- Swing allows the appearance of components to be changed dynamically without modifying the application code.
		- MVC Architecture
			- Swing follows the Model-View-Controller (MVC) pattern, separating data, UI, and control logic.
		- Highly Customizable
			- Swing components can be easily customized to match specific application requirements.
		- Rich Set of Controls 
			- Swing provides advanced GUI components such as _JTable_, _JTree_, _JTabbedPane_, and _JScrollPane_.
		- Advanced Event Handling
			- Swing offers a robust event-handling mechanism to efficiently respond to user actions.
	- Advantages of Swing over AWT:
		- Image Support
			- Swing components such as buttons and labels can display images along with or instead of text.
		- Custom Borders 
			- Borders of Swing components can be easily customized to improve the UI appearance.
		- Non-Rectangular Components
			- Swing allows components such as buttons to have custom shapes, including round buttons.
		- Accessibility Support
			- Swing integrates well with assistive technologies like screen readers, making applications more accessible to users with disabilities.
	- GUI Creation:  
		- Prerequisites: 
			- In order to use the Java Swing, the library must first be imported.
		- Syntax:
			```
			import javax.swing.*;
			```
		- Note:
			- _import javax.swing.*_ imports all top-level classes from the _javax.swing_ package.
			- The 'x' in _javax_ stands for extension, due to Swing being built on top of the old AWT.
		- _JButton_
			- Definition:
				- Is a component that allows an interactive visual button object.
			- Syntax:
				```
				JButton <buttonName> = new JButton(<buttonLabel>);
				```
				- Where;
					- buttonName
						- Is the name of the _JButton_ object.
					- buttonLabel
						- Is the label on the button when displayed.
			- Example:
				```
				JButton clickMe = new JButton("Don't Click Me");
				```
			- Methods:
				- _.addActionListener()_
					- Definition:
						- Adds an event listener object to a _JButton_ object's event handling list.
						- The argument is usually the single method of the _ActionListener_ interface, the abstract method of _.actionPerformed()_ which takes an _ActionEvent_ object.
					- Syntax:
						```
						<buttonName>.addActionListener(<listenerObject>);
						```
					- Example:
						```
						// uses a lambda expression implementing the ActionInterface's abstract method
						clickMe.addActionListener(e -> {...});
						```
					- Sample Code:
						```
						clickMe.addActionListener(e -> {
						String maybe = youShouldSay.getText();
						whatToSay.setText("you did not say "+ maybe);
						})
						```
		- _JCheckBox_
			- Definition:
				- Is a square toggle box with a text label, used to represent independent true/false choices or values.
			- Syntax:
				```
				JCheckBox <boxName> = new JCheckBox(<boxLabel>, <boxInitialState>);
				```
				- Where:
					- boxName
						- Is the name of the _JCheckBox_ object.
					- boxLabel
						- Is the text that is present on the check box.
					- boxInitialState
						- is the initially selected boolean, true for checked, false for unchecked.
			- Example:
				```
				JCheckBox chessStuff = new JCheckBox("Checkmate", true);
				```
			- Methods:
				- _.isSelected()_
					- Description:
						- Returns a boolean value to whatever state the button is in, _true_ is ON, _false_ if OFF.
					- Syntax:
						```
						<toggleName>.isSelected();
						```
					- Example:
						```
						turnItOff.isSelected();
						```
		- _JColorChooser_
			- Definition:
				- Is a class that provides a pane of controls to allow a user to manipulate and select a user.
			- Syntax:
				```
				JColorChooser <chooserName> = new JColorChooser(<colorObject>);
				```
				- Where:
					- chooserName
						- Is the name for the _JColorChooser_ object
					- colorObject
						- An instance of the _Color_ class.
			- Example:
				```
				// default value is white
				JColorChooser colorBlind = new JColorChooser();
				```
		- _JFrame_
			- Definition:
				- _JFrame_ is a top-level container class extending _java.awt.Frame_, _java.awt.Window_, _java.awt.Container_, and _java.awt.Component_.
			- Syntax:
				```
				JFrame <windowName> = new JFrame(<windowTitle>);
				```
				- Where:
					- windowName
						- Is the variable that hols the JFrame instance.
					- windowTitle
						- Is the name of the window that has been created.
						- Look at the title bar of the window created using JFrame.
			- Example:
				```
				JFrame idkman = new JFrame("tarcy");
				```
			- Methods:
				- _.add()_
					- Definition:
						- Adds any _JComponent_ object into the _JFrame_ window.
						- In modern Java Swing, the _JFrame.add()_ method forwards this call to _JFrame_'s Content Pane (_JFrame.getContentPane().add(JPanel)_). The content pane acts as the primary layout root for any windows created by _JFrame_.
					- Syntax:
						```
						<windowName>.add(<componentObject>);
						```
					- Example:
						```
						idkman.add(pane);
						```
				- _.setDefaultCloseOperation()_
					- Definition:
						- Sets the default response when the user closes the window, either by clicking the "X" button, or through any other means.
						- This method can take four different arguments, denoting what happens to the window:
							- _DISPOSE_ON_CLOSE_
								- Closes a specific window while leaving the other windows intact.
							- _DO_NOTHING_ON_CLOSE_
								- Does not close the window, leaving it to the programmer on how to close the window.
							- _EXIT_ON_CLOSE_
								- Completely closes everything in the program.
							- _HIDE_ON_CLOSE_
								- Hides the window from view, can be brought back into visibility if desired.
					- Syntax:
						```
						<windowName>.setDefaultCloseOperation(<operation>);
						```
					- Example:
						```
						// closes the program when closed
						idkman.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
						```
				- _.setResizable()_
					- Definition:
						- Sets whether the frame is resizable by the user
					- Syntax:
						```
						<windowName>.setResizable(<boolean>);
						```
					- Example:
						```
						idkman.setResizable(false);
						```
				- _.setSize()_
					- Definition:
						- Sets the width and height of the window.
						- Inherited from _java.awt.Window_.
						- Only takes integers as arguments, denoting the number of pixels as size.
					- Syntax:
						```
						<windowName>.setSize(<width>, <height>);
						```
					- Example:
						```
						// 670 pixels in width
						// 690 pixels in height
						idkman.setSet(670, 690);
						```
				- _.setTitle()_
					- Definition:
						- Sets the window title of the _JFrame_ object.
					- Syntax:
						```
						<windowName>.setTitle(<string>)
						```
					- Example:
						```
						idkman.setTitle("yes")
						```
				- _.setVisible()_
					- Definition:
						- A method that is inherited from _java.awt.Window_.
						- Accepts a boolean as an argument.
						- By default, all newly created Swing windows or _JFrame_ window objects are invisible (_.setVisible(false)_) in memory. This allows building and positioning components without triggering any premature graphical repaints.
						- Passing a _true_ argument validates the layout tree, calculates screen coordinates, binds native OS window handles, and draws the component hierarchy to the screen.
					- Syntax:
						```
						<windowName>.setVisible(<boolean>);
						```
					- Example:
						```
						idkman.setVisible(true);
						```
		- _JFormattedTextField_
			- Definition:
				- A single-line text field that restricts input according to a defined pattern.
				- Useful for having an input where only numbers are allowed.
			- Syntax:
				```
				JFormattedTextField <fFieldName> = new JFormattedTextField(<formatObject>);
				```
				- Where:
					- fFieldName
						- Is the name of the _JFormattedTextField_ object.
					- formatObject
						- Used to specify what type of format the text field should take, e.g. _MaskFormatter_.
			- Example:
				```
				JFormattedTextField stringsOnly = new JFormattedTextField(new MaskFormatter("(##) ###-###-####"));
				```
			- Methods:
				- _.setColumns()_
					- Definition:
						- Used to set the number of columns of the text field.
					- Syntax:
						```
						<fFieldName>.setColumns(<int>);
						```
					- Example:
						```
						stringsOnly.setColumns(15);
						```
		- _JLabel_
			- Definition:
				- A class based on _JComponent_ that is used for displaying non-editable text or images.
				- It can also be used to display images using _Icon_ objects.
			- Syntax:
				```
				JLabel <labelName> = new JLabel(<labelLabel>, <labelAlignment>);
				```
				- Where:
					- labelName
						- Is the name of the _JLabel_ object.
					- labelLabel
						- Is the text that the _JLabel_ object will display.
					- labelAlignment
						- Where the text is aligned, can be Centered, Right, or Left.
						- This argument is optional.
				- Example:
					```
					// justifies the text to the right
					JLabel whatToSay = new JLabel("What to say?: ", JLabel.RIGHT);
					```
			- Methods:
				- _.setFont()_
					- Definition:`
						- Sets the font of the _JLabel_ object.
						- Takes a _Font_ object as an argument.
					- Syntax:
						```
						<labelName>.setFont(<fontObject>);
						```
					- Example:
						```
						whatToSay.setFont(new Font("Serif", Font.ITALIC, 21));
						```
				- _.setHorizontalAlignment()_
					- Definition:
						- Sets the horizontal alignment of a _JLabel_ text.
						- Takes in any of the alignment constants of _Swing_.
					- Syntax:
						```
						<labelName>.setHorizontalAlignment(<direction>)
						```
					- Example:
						```
						whatToSay.setHorizontalAlignment(JLabel.CENTER);
						```
				- _.setText()_
					- Definition:
						- A setter method that sets the text in the _JLabel_ object to whatever the argument is.
					- Syntax:
						```
						<labelName>.setText(<string>);
						```
					- Example:
						```
						whatToSay.setText("you did not say " + maybe);
						```
		- _JPanel_
			- Definition:
				- It is a lightweight intermediate container that is a subclass from _JComponent_.
				- It holds and groups components together before placing them into the frame
				- The constructor of this class can take any _LayoutManager_ layouts, like:
					- _FlowLayout_
					- _BorderLayout_
					- _BoxLayout_
					- _CardLayout_
					- _GridBagLayout_
					- _GridLayout_
					- _GroupLayout_
					- _SpringLayout_
			- Syntax:
				```
				JPanel <panelName> = new JPanel(<panelLayout>);
				```
				- Where:
					- panelName
						- Is the name of the panel to be used.
					- panelLayout
						- Is the panel to be used, refer to the Definition of JPanel for more information.
			- Example:
				```
				// panel layout using FlowLayout()
				JPanel pane = new JPanel(new FlowLayout);
				```
			- Methods:
				- _.add()_
					- Definition:
						- A method that is inherited from _java.awt.Component_.
						- It inserts any of the argument components into the internal _Component[]_ array that is maintained by the _JPanel_ object.
						- Is is where the _LayoutManager_ manage the position of each component. The _FlowLayout_ automatically positions each components side-by-side in the exact order they were added to the _Component[]_ array.
					- Syntax:
						```
						<panelName>.add(<componentObject>);
						```
					- Example:
						```
						pane.add(whatToSay);
						```
		- _JPasswordField_
			- Description:
				- Is a component that presents a single-line text field that obscures characters to securely capture passwords.
			- Syntax:
				```
				JPasswordField <pfieldName> = new JPasswordField(<pfieldSize>);
				```
				- Where:
					- pfieldName
						- Is the name of the _JPasswordField_ object.
					- pfieldSize
						- Is the initial size of the text field to certain number of columns
						- Do note that it does not cap the maximum input length, only sets the width of the text field.
			- Example:
				```
				JPasswordField givLogin = new JPasswordField(10);
				```
			- Methods:
				- _.getPassword()_
					- Definition:
						- Returns a _char[]_ value from what the user has typed in.
					- Syntax:
						```
						<pfieldName>.getPassword();
						```
					- Example:
						```
						givLogin.getPassword();
						```
		- _JRadioButton_
			- Description:
				- Is a component that presents circular buttons for mutually exclusive options.
			- Note:
				- This component requires to be grouped in a _ButtonGroup_ object.
			- Syntax:
				```
				JRadioButton <radioName> = new JRadioButton(<radioLabel>);
				```
				- Where:
					- radioName
						- Is the name of the _JRadioButton_ object.
					- radioLabel
						- Is the text present next to the button.
			- Example:
				```
				JRadioButton idkWhatToNameThisThing = new JRadioButton("This has a name");
				```
		- _JTextArea_
			- Definition:
				- Is a component that displays a box of text that the user can edit.
			- Syntax:
				```
				JTextArea <textAreaName> = new JTextArea(<textAreaLabel>, <textAreaRows>, <textAreaColumns>);
				```
				- Where:
					- textAreaName
						- The name of the _JTextArea_ object.
					- textAreaLabel
						- The text that appears in the _JTextArea_ object.
					- textAreaRows
						- An integer that defines the number of rows in the text area.
					- textAreaColumns
						- An integer that defines the number of columns in the text area.
			- Example:
				```
				JTextArea editMe = new JTextArea("Don't Edit Me");
				```
			- Methods:
				- _.append()_
					- Definition:
						- Appends a string to the text area, used to add text independent from the initial declaration of the object.
					- Syntax:
						```
						<textAreaName>.append(<string>);
						```
					- Example:
						```
						editMe.append("edit here");
						```
				- _.setLineWrap()_
					- Definition:
						- Takes in a boolean to indicate whether text should wrap around or not.
					- Syntax:
						```
						<textAreaName>.setLineWrap(<boolean>);
						```
					- Example:
						```
						editMe.setLineWrap(true);
						```
				- _.setWrapStyleWord()_
					- Definition:
						- Takes in a boolean to indicate whether words should stay together when it line wraps or not.
					- Syntax:
						```
						<textAreaName>.setWrapStyleWord(<boolean>);
						```
					- Example:
						```
						editMe.setWrapStyleWord(false);
						```
		- _JTextField_
			- Definition:
				- Is a component that allows users to type single-line text input.
			- Syntax:
				```
				JTextField <fieldName> = new JTextField(<fieldSize>, <fieldAlignment>);
				```
				- Where:
					- fieldName
						- Is the name of the _JTextField_ object.
					- fieldSize
						- Is the initial size of the text field to certain number of columns
						- Do note that it does not cap the maximum input length, only sets the width of the text field.
					- fieldAlignment
						- Where the text is aligned, can be Centered, Right, or Left.
						- This argument is optional.
			- Example:
				```
				JTextField youShouldSay = new JTextField(10);
				```
			- Methods:
				- _.getText()_
					- Definition:
						- A getter method that retrieves any text that the user may have typed in the text field.
					- Syntax:
						```
						<fieldName>.getText();
						```
					- Example:
						```
						youShouldSay.getText();
						```
		- _JToggleButton_
			- Definition:
				- A button with two states, on or off, that remains visually pressed down when clicked and pops back up when clicked again.
			- Syntax:
				```
				JToggleButton <toggleName> = new JToggleButton(<toggleLabel>, <toggleInitialState>);
				```
				- Where:
					- toggleName
						- Is the name of the _JToggleButton_ object.
					- toggleLabel
						- Is the text that is present on the button.
					- toggleInitialState
						- The initially selected boolean, on or off.
			- Example:
				```
				JToggleButton turnItOff = new JToggleButton("stop", false);
				```
			- Methods:
				- _.isSelected()_
					- Description:
						- Returns a boolean value to whatever state the button is in, _true_ is ON, _false_ if OFF.
					- Syntax:
						```
						<toggleName>.isSelected();
						```
					- Example:
						```
						turnItOff.isSelected();
						```
		- _ActionListener_
			- Definition:
				- Is an interface that is used to create event listeners.
				- Event listeners are objects that define functions that are called when a certain even happens; like when a user clicks the mouse of presses a key on the keyboard.
				- To create an event listener, the _ActionListener_ is inherited (implemented) to a child class.
				- Do note that the _ActionListener_ and _ActionEvent_ classes are imported before any code can be created using them. They are imported from the _java.awt.event_ package.
				- Syntax:
					```
					import java.awt.event.ActionEvent;
					import java.awt.event.ActionListener;
					```
			- Syntax:
				```
				<modifier> class <className> implements ActionListener {
				<modifier> <dataType> actionPerformed(ActionEvent <eventObject>) {...}
				}
				```
			- Example:
				```
				public class eventStuff implements ActionListener {
				// the class must define the abstract method
					public void actionPerformed(ActionEvent yes) {
						System.out.println("smth smth");
					}
				}
				```
		- _SwingUtilities_
			- Definition:
				- Java Swing components are not thread-safe, it is vulnerable to memory corruption and visual glitches.
				- To prevent any unexpected problems, Swing enforces a single-threaded architecture.
				- Almost all code that Swing creates, modifies, or renders must be executed on a single thread, calls the Event Dispatch Thread (EDT).
				- When constructing or modifying any of the _JComponent_ through _main()_, it is directly accessing Swing components from the Main Thread while EDT is actively trying to render them.
				- Having two threads to manipulate the same memory address simultaneously without any form of synchronization can cause unexpected threading bugs.
				- To solve this, the _.invokeLater()_ method is used.
				- The Main Thread vs EDT:
					- Main Thread
						- When launching a normal Java application, the Java Virtual Machine (JVM) starts executing on the Main Thread.
						- It is responsible for executing the entry point (_public static void main(String[] args)_) and the general application logic.
					- EDT
						- When a Swing application is launched, it starts a second background thread—the EDT.
						- It is responsible for painting graphics, managing window repaint cycles, and handling user inputs—like button clicks, key presses, mouse movements, etc.
				- Solution:
					- Main Point:
						- This method acts like a safe bridge between the Main Thread (or other threads) and to the EDT.
						- It takes a _Runnable_ task (can be in the form of a lambda expression) and places it onto the back of _Swing_'s FIFO System Event Queue.
						- The calling thread (e.g, The Main Thread.) does not stop or wait, it places the task on the queue instantly and resumes execution.
						- When the EDT finishes its current tasks, it pulls the Runnable task off the queue and executes it safely on the EDI.
					- Without it:
						- Failing to use _.invokeLater()_ method can break _Swing_'s threading policy and lead to unpredictable behavior.
						- Two threads reading and writing component properties at the same time can cause Race Conditions.
						- Even if the application seemingly runs perfectly but under the hood, there is a chance that the program might fail due to heavy CPU load.
						- Changes made to any components on background threads can often trigger a screen refresh, rendering the GUI looking unresponsive.
			- Methods:
				- _.invokeLater()_
					- Definition:
						- Asynchronous and Non-Blocking.
						- Posts the and immediately continues.
						- Used for almost all UI initialization and standard updates.
					- Syntax:
						```
						SwingUtilities.invokeLater(<runnableTask>);
						```
					- Example:
						```
						SwingUtilities.invokeLater(() -> {...});
						```
				- _.invokeAndWait()_
					- Definition:
						- Synchronous and Blocking.
						- Posts the task and blocks the calling thread until the EDI finishes executing the task.
					- Note:
						- Never call _.invokeAndWait()_ from within the EDT itself, or it might cause the application to permanently deadlock.
					- Syntax:
						```
						SwingUtilities.invokeAndWait(<runnableTask>);
						```
					- Example:
						```
						SwingUtilities.invokeAndWait(() -> {...});
						```