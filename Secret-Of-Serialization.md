# Secret Of Serialization

Serialization in Java is an operation in which an object's internal state is translated into a stream of bytes. This binary stream or image of the object is created in an operating system-neutral network byte order. The image can be written to a disk, stored in memory, or sent over a network to a different operating system. This amazing feat requires little or no work on the part of the programmer. Just implement the serializable interface, which contains no methods, and call the writeObject() method on your object, and it's serialized! You can serialize an object to or from any I/O device that Java supports.


Refrence
* http://www2.sys-con.com/itsg/virtualcd/java/archives/0511/Callahan/index.html
* QA[QA](https://javarevisited.blogspot.com/2011/04/top-10-java-serialization-interview.html)