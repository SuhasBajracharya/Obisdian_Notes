**Question 01. For a particular cipher system the alphabet consists of the 26 letters A to Z plus the symbols ‘space’, !, ., ?, *, £. The enciphering key is a pair of distinct integers in the range 1 to 5. The enciphering process is:**  

**Assign numbers 0 to 31 to the letters of the new alphabet as follows:**  
**A=0, B=1, …, Z=25, space=26, !=27, .=28, ?=29, \*=30, £=31**  

**Convert these numbers to 5-bit binary sequences.** 
**So A=00000, B=00001, …., Z=11001 and  £=11111.**  

**Choose a key and, for each 5-bit block, interchange the entries in the positions (position 1 on  the left,…, 5 on the right) given by your chosen key.**  
**(NOTE: This does not mean change 0 to 1 and 1 to 0!)**  

**So, for example, to encrypt the message A DOG. With key 2 and 5 A DOG. Becomes 0, 26,3,14,6,28 (Remember ‘space’ and. are both represented by numbers.)**  

**Converting to binary gives:**  
**00000 11010 00011 01110 00110 11100**  

**Encryption now gives:**  
**00000 10011 01010 00111 00110 10101**  
**In ‘numbers’ the cryptogram is 0, 19, 10, 7, 6, 21**  

**So, as a string of alphabet symbols, the cryptogram is ATKHGV.**  

**Encrypt HOW ARE YOU? With key 1 and 4.**  

**Write the answer as a string of alphabet characters in HEX.**  

**For any enciphering key what is the corresponding deciphering key?** 

==*Solution*== 

Key = 1 and 4

|Character|Number|5-bit Binary|
|---|---|---|
|A|0|00000|
|B|1|00001|
|C|2|00010|
|D|3|00011|
|E|4|00100|
|F|5|00101|
|G|6|00110|
|H|7|00111|
|I|8|01000|
|J|9|01001|
|K|10|01010|
|L|11|01011|
|M|12|01100|
|N|13|01101|
|O|14|01110|
|P|15|01111|
|Q|16|10000|
|R|17|10001|
|S|18|10010|
|T|19|10011|
|U|20|10100|
|V|21|10101|
|W|22|10110|
|X|23|10111|
|Y|24|11000|
|Z|25|11001|
|space|26|11010|
|!|27|11011|
|.|28|11100|
|?|29|11101|
|*|30|11110|
|£|31|11111|

Encrypting the message "HOW ARE YOU?":
Converting to number it becomes: 7,14,22,26,0,17,4,26,24,14,20,29

Converting to binary:
00111, 01110, 10110, 11010, 00000, 10001, 00100, 11010, 11000, 10100, 11101

Encrypting with key 1 and 4( changing position 1 and 4 of binary ) give:
10101, 11100, 10110, 11010, 000000 ,00011, 00100, 11010, 01010, 00110, 01111

In 'numbers' the cryptogram is 21,28,22,26,0,3,4,26,10,6,15

So, as a string of alphabet symbols, the cryptogram is 'V.W ADE KGP'




**Question 02. Study this paragraph and all that is in it. What is odd about it? Actually, nothing is wrong**  **but you must admit it is unusual. Study it slowly and thoughtfully. With luck you should spot what is** **significant about this wording. Can you find out what it is? Try, try again and again. Do not miss** **anything out - It's not all that difficult!**  

**Hint: compare the letter frequencies in this text with the letter frequencies in English!**  

