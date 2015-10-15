QUESTION:what is mutable and mutable?
ans:immutable:
            an immutable objects is a kind of 
 objects whose state cannot be modifier.this ia as opposed to a mutable object which can ba modified after it is created.in java objects are refered .if ab objects is known to be immutable,the object reference can be shared.for exampe boolen ,byte,character,double,float,integer,long,short,and string are immutable claases in java,but the class
 stringbuffer is a mautable object in addition to the immutable.

class Program {
  public static void main(String[] args) {
    String str = "HELLO";
    System.out.println(str);
mutable:
When you have a reference to an instance of an object the content of that instance can be alterd.
       THE STRING CLASS:
String Class:
String is a sequence of charcter for e.g. "Hello" is a string of 5 charcters.In java string is an immutable object which means it is constant and cannot be changed once it has been created.

String MThe java.lang.String class provide a lot of methods to work on string.By the help of these methods we can performes operation on stringsuch as concating, searching,comparing,converting,replacing string etc.Methods:
1-Char charAt(int index)

Return the charcter at spe3- int compareTo(string another string)

Compare two strings lexicographically.

4- int compareToIgnoreCase(string str)

compare two strings ignore case difference.

2- String concat(string str)

Concat the specified string to thecific index.

3-int compareTo(object o)

4- boolean contentEqual(string buffer)

Return true if and only if this string represent the same sequence of charcters as the specified string buffer.

5- static string copyValueof(char[] data)

