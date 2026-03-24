#Programming #Java
Refers to assigning a sub class object to a super class

Syntax: SuperClass ref = new SubClass();

Create a class giraffe which extends the parent class animal  and create a method to make a sound in the class giraffe
Likewise create an object of class giraffe using upcasting 
Store that object in array list zoolist

public class Giraffe extends Animal
{
	static void sound()
		{
			System.out.println("humm")
		}
}

public static void main(String args[])
{
	Animal giraffe1 = new Giraffe();
	ArrayList<Animal> zoolist = new ArrayList<>();
	zoolist.add(giraffe1);
}

