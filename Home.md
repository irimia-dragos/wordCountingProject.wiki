This is a word counting project.

There are two implementations available, one with stream compatible with java 9, and one using collections framework.

There is a maven profile which will choose the current available java jdk version and compile the proper version.

The project is configure to use travis and run on multiple jdks in order to showcase this.

There is one integration test which will run in the example file. The parser will use the InputStream class. This will ease up UnitTests effort as it can easily load files from test/resource folder or just instantiate from Sting class.