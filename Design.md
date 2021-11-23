# Design

##  Conforming to SOLID design principles.
The design of the FileFixer application tries its best to conform to the SOLID design principles to increase code readability and reusability. In order to conform to the Single Responsibility Principle, most classes consist of either one or two methods that are tightly coupled and usually serve a singular purpose. This also facilitates the Open/Closed Principle, as each operation is delegated to their respective class. Each class is also delegated their own interface. These interfaces or supertypes are used throughout the source code to declare their subtype's instances at compile-time, therefore fulfilling the Liskov Substitution Principle. The use of these supertypes also fulfils the Dependency Inversion Principle as both high-level and low-level modules depend on an abstraction instead of a concrete class. Lastly, subtypes only use supertypes they fully implement, thereby fulfilling the Interface Segregation Principle.

## Design Patterns
Two design patterns were implemented during the development of the FileFixer application.

1. The Strategy Design Pattern
2. The Facade Design Pattern

### The Strategy Design Pattern
As a general rule of thumb, the strategy design pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime. Our implementation of the Strategy Design Pattern attempts to do this by handling the retrieval of multiple file types. As of now, the FileFixer application handles three file types: PDF, CSV and ZIP files. These are our three concrete strategies:

**PdfCollection.java**

```java
public class PdfCollection implements fileCollectionInterface{
    /** 
     * Returns all PDF files present within a directory.
     * @param path The folder-path of the directory.
     * @return {@link Collection}<{@link File}>: A collection of all PDF files.
     */
    @Override
    public Collection<File> getFiles(String path) {
        File dir = new File(path);
		String[] extension = new String[] { "pdf" };
	    Collection<File> pdfFiles = FileUtils.listFiles(dir, extension, false);
        return pdfFiles;
    }
}
```

**CsvCollection.java**

```java
public class CsvCollection implements fileCollectionInterface{
    /**
     * @param path The folder-path of the directory.
     * @return {@link Collection}<{@link File}>: A collection of all CSV files.
     */
    @Override
    public Collection<File> getFiles(String path) {
        File dir = new File(path);
		String[] extension = new String[] { "csv" };
	    Collection<File> csvFiles = FileUtils.listFiles(dir, extension, false);
        return csvFiles;
    }
}
```

**ZipCollection.java**

```java
public class ZipCollection implements fileCollectionInterface{
    /** 
     * Returns all ZIP folders present within a directory.
     * @param path The folder-path of the directory.
     * @return {@link Collection}<{@link File}>: A collection of all ZIP files.
     */
    @Override
    public Collection<File> getFiles(String path) {
        File dir = new File(path);
		String[] extension = new String[] { "zip" };
	    Collection<File> zipFiles = FileUtils.listFiles(dir, extension, false);
        return zipFiles;
    }
}
```

Our supertype or strategy interface defines each of the operations our concrete strategies must do, that is, getFiles().

**FileCollectionInterface.java**

```java
public interface FileCollectionInterface{
    /**
     * @param path The folder-path of the directory.
     * @return {@link Collection}<{@link File}>: A collection of all files.
     */
    public Collection<File> getFiles(String path);
}
```

