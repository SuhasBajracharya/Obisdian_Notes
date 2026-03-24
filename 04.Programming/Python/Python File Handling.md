Refers to the process of performing operations on a file, such as creating, opening, reading, writing and closing it through a programming interface. It involves managing the data flow between the program and the file system on the storage device, ensuring that data is handled safely and efficiently.

**Opening a  File in python** 
file = open('filename.txt', 'mode;)

**Closing a File in python**
file.close()

**Reading a file**
using file.read() which reads the entire content of the file 
eg:
file = open("geeks.txt", "r")
content = file.read()
print(content)
file.close()

**Using with Statement**
Instead of manually opening and closing the file, we can use the *with statement* which automatically handles closing.
eg:
with open("geeks.txt", "r") as file:
    content = file.read()
    print(content)

#Programming #Python