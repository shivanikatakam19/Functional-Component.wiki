-> The **super** method is used in the constructor method to call the constructor of the parent class, which in this case is React. Component
-> To access the **this** keyword in react it is necessary to call the super() method to call in the constructor ().
-> Features of super() method

1. Initialization of 'this':
* When you extend a class in JavaScript, the super method needs to be called to initialize the 'this' context in the derived class.
2. Passing props to the Parent Class:
* By calling super(props), you pass the props to the React. Component constructor. This ensures that this. props is correctly set up in the component, and you can access props inside the constructor.
3. Access to this. state and Lifecycle Methods:
* Calling super(props) allows you to properly use this. state and React lifecycle methods in the class component.