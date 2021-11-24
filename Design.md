# Design

## Class Diagram

<a href="https://ibb.co/RpP2TF4"><img src="https://i.ibb.co/Lz6SdFh/filefixer-classdiagram.png" alt="filefixer-classdiagram" border="0"></a>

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
public class PdfCollection implements FileCollectionInterface{
    /** 
     * @param path The folder-path where the PDF files are located.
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
public class CsvCollection implements FileCollectionInterface{
    /**
     * @param path The folder-path where the CSV files are located.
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
public class ZipCollection implements FileCollectionInterface{
    /** 
     * @param path The folder-path where the ZIP files are located.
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

Our supertype or strategy interface defines each of the operations our concrete strategies must do, that is, '''getFiles'''.

**FileCollectionInterface.java**

```java
public interface FileCollectionInterface{
    /**
     * @param path A folder-path.
     * @return {@link Collection}<{@link File}>: A collection of all files requested.
     */
    public Collection<File> getFiles(String path);
}
```

The context class should therefore contain a field to enable referencing each one of the concrete strategies. The context class then executes this strategy, delegating the work to a linked strategy object instead of executing it on its own.

**FileGetter.java**

```java
public class FileGetter implements FileGetterInterface{
    /**
     * The file-collection to be created. See {@link CsvCollection}, {@link PdfCollection} and {@link ZipCollection}.
     */
    private FileCollectionInterface fileCollectionStrategy;

    /**
     * @param fileCollectionStrategy See {@link #fileCollectionStrategy}.
     */
    public FileGetter(FileCollectionInterface fileCollectionStrategy){
        this.fileCollectionStrategy = fileCollectionStrategy;
    } 

    
    /** 
     * Creates and returns a collection of files based on the 'fileCollectionStrategy' received. See {@link #fileCollectionStrategy}.
     * @param path The folder-path of the files being requested.
     * @return {@link Collection}<{@link File}>: The collection of files.
     */
    public Collection<File> getFiles(String path) {
        Collection<File> files  = fileCollectionStrategy.getFiles(path);

        return files;
    }

    
    /** 
     * Changes the 'fileCollectionStrategy' being requested.
     * @param fileCollectionStrategy See {@link #fileCollectionStrategy}.
     */
    public void changeFileCollectionStrategy(FileCollectionInterface fileCollectionStrategy){
        this.fileCollectionStrategy = fileCollectionStrategy;
    }
}
```

In the above snippet, the client decides to obtain all ZIP files within the directory 'filesToRename' first. The client defines the concrete strategy to be used and the fileGetter retrieves all ZIP files present within the directory. The client then decides to change the concrete strategy to return all PDF files in the directory using the method provided by the context class. This is subsequently repeated to retrieve all CSV files in the directory as well.

The Strategy Design Pattern therefore provides flexibilty as it allows the clients to switch between different algorithms (strategies) at runtime using polymorphism. The source code is also cleaner as result, since the Strategy Design Pattern reduces conditional-infested code, as algorithms are separated into classes.

**Strategy Design Pattern located in Class Diagram:**

<a href="https://ibb.co/HTRD6CD"><img src="https://i.ibb.co/gZQMNdM/strategy-classdiagram.png" alt="strategy-classdiagram" border="0"></a>

***

### The Facade Design Pattern

The main purpose and advantage of the facade design pattern is to provide a simplified and convenient interface to a complex subsystem. It hides the complex operations of a system and allows users to access said system via easy-to-use methods. Our FileFixer application implements the Facade Design Pattern by encapsulating objects and object methods into a singular class with three distinct methods that can be used by the client.

****FixingProcedureFacade.java****

```java
public class FixingProcedureFacade implements FixingProcedureFacadeInterface{

    private DirectoryHandlerInterface directoryHandler;
    private ZipCollectionHandlerInterface zipCollectionHandler;
    private CsvCollectionHandlerInterface csvCollectionHandler;
    private CsvHandlerInterface csvHandler;
    private PdfHandlerInterface pdfHandler;
    /**
     * The List containing student information.
     */
    private List<Student> student_info;
    private MissingStudentsInterface missingStudents;
    /**
     * The folder-path where renamed files should be placed.
     */
    private String directory;

    /**
     * Initializes all class instances needed for the renaming of PDF files as well as the creation of a missing students text file.
     * @param directory See {@link #directory}.
     */
    FixingProcedureFacade(String directory){
        directoryHandler = new DirectoryHandler();
        zipCollectionHandler = new ZipCollectionHandler();
        csvCollectionHandler = new CsvCollectionHandler();
        csvHandler = new CsvHandler();
        pdfHandler = new PdfHandler();
        missingStudents = new MissingStudents();
        
        this.directory = directory;
    }
```

In the first code snippet, all classes useful to the file-fixing procedure are declared and then initialized by the constructor. The facade class encapsulates six other classes for use.

```java
    /** 
     * Loads and stores all CSV student information in a List.
     * @param csvPath The file-path of the CSV.
     */
    private void loadStudents(String csvPath){
        csvHandler.loadStudentInfo(csvPath);
        student_info = csvHandler.getStudentInfo();
    }

    
    /** 
     * Extracts files from ZIP folder. The collection parameter should only contain 1 ZIP folder. See {@link ZipCollectionHandler}.
     * @param zipFiles A collection of ZIP folders. 
     */
    public void extractFiles(Collection<File> zipFiles){
        String zipPath = zipCollectionHandler.zipCheck(zipFiles);
        if(zipPath != null){
            File zipFile = new File(zipPath);
            ZipFolderInterface zipFolder = new ZipFolder();
            zipFolder.extractZip(zipFile);
        }
    }
    
    
    /**
     * @param pdfFiles A collection of all PDF files to be renamed.
     * @param csvFiles A collection of CSV files to be parsed. See {@link CsvCollectionHandler#getLastModified(Collection<File> files)}.
     */
    public void renameAndMovePdfs(Collection<File> pdfFiles, Collection<File> csvFiles){
        directoryHandler.newDirectory(directory);
        String csvPath = csvCollectionHandler.getLastModified(csvFiles);
        System.out.println(csvPath);
        loadStudents(csvPath);
        for(File pdf: pdfFiles){
            pdfHandler.manipulatePdf(pdf, student_info, directory);
        }
    }

    
    public void storeMissingStudents(){
        missingStudents.addMissingStudents(student_info);
        missingStudents.storeMissingStudents();
    }
}
```

In our second code snippet, we utilize all six objects and their methods to produce three distinct methods for use by the client. The extractFiles method utilizes the 'zipCollectionHandler' and 'zipFolder' objects, as well as an external 'File' object. The 'renameAndMovePdfs' method utilizes the 'directoryHandler', 'csvCollectionHandler' and 'pdfHandler' objects, as well as the 'csvHandler' object from the private 'loadStudents' method. Lastly, the 'storeMissingStudents' method utilizes the 'missingStudents' object. This, by definition, is a facade. We’re simplifying the process of extracting, renaming PDF files and storing missing students to three methods instead of eight.

**Facade Design Pattern located in Class Diagram:**

<a href="https://ibb.co/vQvHVY1"><img src="https://i.ibb.co/X3kbj8X/facade-classdiagram.png" alt="facade-classdiagram" border="0"></a>

***

## Javadoc

The javadoc is located in the 'doc' folder in the project's repository.
