Java provides built-in classes to work with files

File - 
Filewriter-
Filereader-
buffered reader






Writing to a file 
We use: 
File Writer
Buffered Writer
Print Writer



import java.io.FileWriter;

public class filewrite {
    public static void main(String[] args) 
    {            
	    FileWriter writer = new FileWriter("Hello.txt");
        writer.write("Hello");
        writer.close();
    }
}

#Programming #Java