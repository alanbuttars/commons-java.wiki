Java provides the [ProcessBuilder](https://docs.oracle.com/javase/7/docs/api/java/lang/ProcessBuilder.html) to create OS-level system processes. This library wraps the `ProcessBuilder` in an effort to make deploying and interpreting these processes easier.

## Processes
The entrypoint to the API is super simple:
```java
CommandLineRequest request = createRequest();
CommandLineResponse response = Processes.execute(request);
```

## CommandLineRequestBuilder
First begin by building a `CommandLineRequest` using the `CommandLineRequestBuilder`. For example:
```java
CommandLineRequest request = new CommandLineRequestBuilder()//
  .interruptOnFailure()//
  .interruptAfter(5000)//
  .build("ls");
```
There is a large amount of customization available:

### `.withEvaluator(CommandLineEvaluator)` ###
Command line results are evaluated using a `CommandLineEvaluator` function. A couple implementations are provided:
* `CommandLineEvaluatorExitStatusImpl`: The default. It simply checks that the exit status of the process is 0.
* `CommandLineEvaluatorKeywordImpl`: Takes a white-and-blacklist approach to interpreting processes. Just provide words or phrases that can be ignored (i.e., if a success or failure flag occurs on the same line, it will be ignored), or that indicate failure or success:
```java
new CommandLineEvaluatorKeywordImpl()//
  .succeedOn("SUCCESS")//
  .failOn("ERROR")//
  .ignore("ERROR - Soft failure");
```
* `CommandLineEvaluatorAbstractImpl`: An abstract implementation which you can extend.

### `.interruptOnFailure()` ###
Indicates that if the evaluator function discovers that the process has failed, it will immediately be interrupted, potentially before completing.
```java
CommandLineResponse response = Processes.execute(new CommandLineRequestBuilder()//
  .interruptOnFailure()//
  .build("/path/to/failing_script.sh"));
System.out.println("Failed: " + response.failed());
System.out.println("Interrupted: " + response.interrupted());
System.out.println("Non-interruption exception thrown: " + response.exceptionThrown());
```
Console output:
```
Failed: true
Interrupted: true
Non-interruption exception thrown: false
```

### `.interruptAfter(long)` ###
By default, long-running processes will not be interrupted until either (1) the process completes, or (2) the process fails and `.interruptOnFailure()` has been called. This function allows you to set a time limit, in milliseconds, on how long the process can run before it will be interrupted.
```java
CommandLineResponse response = Processes.execute(new CommandLineRequestBuilder()//
  .interruptAfter(5000)//
  .build("/path/to/long_running_script.sh"));
System.out.println("Failed: " + response.failed());
System.out.println("Interrupted: " + response.interrupted());
System.out.println("Non-interruption exception thrown: " + response.exceptionThrown());
if (response.interrupted()) {
  System.out.println("Interruption message: " + response.getException().getMessage());
}
```
Console output when the script takes longer than 5 seconds to run:
```
Failed: true
Interrupted: true
Non-interruption exception thrown: false
Interruption message: Process interrupted after 5000 millis
```

### .build(String) ###
Most often, you will provide your command-line arguments in a simple `String`:
```java
new CommandLineRequestBuilder().build("/path/to/script -firstname Alan -lastname Buttars");
```
### .build(List<Argument>) ###
However, depending on the specific process you deploy or the OS used, you may need to wrap some arguments with a character wrapper:
```java
List<Argument> arguments = Arrays.asList(//
  new Argument("/path/to/script"), //
  new Argument("-name", '"'), //
  new Argument("Alan Buttars", '"'), //
  new Argument("-email", '"'), //
  new Argument("abuttars@example.com", '"'));
new CommandLineRequestBuilder().build(arguments);
```
This would deploy a command line process with these arguments:
```
/path/to/script -name "Alan Buttars" -email abuttars@example.com
```
# CommandLineResponse
`Processes.execute(CommandLineRequest)` returns a response object which indicates the details of the process result. How you parse this object depends on the process you are deploying, but here is a general purpose solution:
```java
CommandLineResponse response = Processes.execute(request);
if (response.succeeded()) {
  String infoStream = response.getInfoStream();
  String[] infoStreamLines = infoStream.split("\n");
  // examine info stream lines however you like
}
else if (response.failed()) {
  if (response.interrupted()) {
    InterruptedException exception = (InterruptedException) response.getException();
    throw exception;
  }
  else if (response.exceptionThrown()) {
    IOException exception = (IOException) response.getException();
    throw exception;
  }
  else {
    int exitCode = response.getExitCode();
    String errorStream = response.getErrorStream();
    String[] errorStreamLines = errorStream.split("\n");
    // examine error stream lines however you like
  }
}
else { // non-conclusive
  String infoStream = response.getInfoStream();
  String[] infoStreamLines = infoStream.split("\n");
  // examine info stream lines however you like

  String errorStream = response.getErrorStream();
  String[] errorStreamLines = errorStream.split("\n");
  // examine error stream lines however you like
}
```