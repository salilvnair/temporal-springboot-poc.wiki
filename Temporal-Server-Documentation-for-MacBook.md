[Welcome to the temporal-springboot-poc wiki!
](https://learn.temporal.io/getting_started/java/dev_environment/)


Install the Java JDK
If you haven't done so already, install a JDK. Either download a copy directly from [Oracle](https://www.oracle.com/java/technologies/downloads) or select an [OpenJDK distribution](https://adoptium.net/marketplace/?os=any&arch=any&package=jdk) from your preferred vendor.

Check the version of your current JDK installation by executing java --version at a command prompt. We developed and tested these Java tutorials with Java 21, but they should work with JDKs version 8 or higher.

Add Temporal Java SDK Dependencies
Our Java tutorials use [Apache Maven](https://maven.apache.org/) to manage dependencies and build applications. You can also use [Gradle](https://gradle.org/) or other build automation tools.

Follow these steps to configure Maven or Gradle for Temporal.

Maven
Gradle
Configure Maven
To install [Apache Maven](https://maven.apache.org/), [download a copy](https://maven.apache.org/download.cgi) and follow the [instructions](https://maven.apache.org/install.html) at Apache.org.

Add the following dependencies to your Maven Project Object Model (POM) configuration file (pom.xml) to compile, build, test, and run a Temporal Application in Java.

  <dependencies>
    <!--
      Temporal dependencies needed to compile, build,
      test, and run Temporal's Java SDK
    -->

    <!--
      SDK
    -->
    <dependency>
      <groupId>io.temporal</groupId>
      <artifactId>temporal-sdk</artifactId>
      <version>1.24.1</version>
    </dependency>

    <dependency>
      <!--
        Testing
      -->
      <groupId>io.temporal</groupId>
      <artifactId>temporal-testing</artifactId>
      <version>1.24.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

Next, you'll configure a local Temporal Service for development.

Set up a local Temporal Service for development with [Temporal CLI](https://docs.temporal.io/cli)
The fastest way to get a development version of the Temporal Service running on your local machine is to use Temporal CLI.

Temporal CLI is a tool for interacting with the Temporal Service from the command-line interface. It includes a self-contained distribution of the Temporal Service and [Web UI](https://docs.temporal.io/web-ui) as well which you can use for local development.

Install Temporal CLI on your local machine using the following instructions for your platform.

macOS
Windows
Linux
You can install the latest version with [Homebrew](https://brew.sh/) using the following command:

brew install temporal

Once you've installed Temporal CLI and added it to your PATH, open a new Terminal window and run the following command:

temporal server start-dev

This command starts a local Temporal Service. It starts the Web UI, creates the default [Namespace](https://docs.temporal.io/namespaces), and uses an in-memory database.

The Temporal Service will be available on localhost:7233.
The Temporal Web UI will be available at http://localhost:8233/.
Leave the local Temporal Service running as you work through tutorials and other projects. You can stop the Temporal Service at any time by pressing CTRL+C.

Change the Web UI port
The Temporal Web UI may be on a different port in some examples or tutorials. To change the port for the Web UI, use the --ui-port option when starting the server:

temporal server start-dev --ui-port 8080

The Temporal Web UI will now be available at http://localhost:8080/.

The temporal server start-dev command uses an in-memory database, so stopping the server will erase all your Workflows and all your Task Queues. If you want to retain those between runs, start the server and specify a database filename using the --db-filename option, like this:

temporal server start-dev --db-filename your_temporal.db

When you stop and restart the Temporal Service and specify the same filename again, your Workflows and other information will be available.

With your tooling installed, you're now ready to build Temporal apps on your local machine.Install the Java JDK
If you haven't done so already, install a JDK. Either download a copy directly from [Oracle](https://www.oracle.com/java/technologies/downloads) or select an [OpenJDK distribution](https://adoptium.net/marketplace/?os=any&arch=any&package=jdk) from your preferred vendor.

Check the version of your current JDK installation by executing java --version at a command prompt. We developed and tested these Java tutorials with Java 21, but they should work with JDKs version 8 or higher.

Add Temporal Java SDK Dependencies
Our Java tutorials use [Apache Maven](https://maven.apache.org/) to manage dependencies and build applications. You can also use [Gradle](https://gradle.org/) or other build automation tools.

Follow these steps to configure Maven or Gradle for Temporal.

Maven
Gradle
Configure Maven
To install [Apache Maven](https://maven.apache.org/), [download a copy](https://maven.apache.org/download.cgi) and follow the [instructions](https://maven.apache.org/install.html) at Apache.org.

Add the following dependencies to your Maven Project Object Model (POM) configuration file (pom.xml) to compile, build, test, and run a Temporal Application in Java.

  <dependencies>
    <!--
      Temporal dependencies needed to compile, build,
      test, and run Temporal's Java SDK
    -->

    <!--
      SDK
    -->
    <dependency>
      <groupId>io.temporal</groupId>
      <artifactId>temporal-sdk</artifactId>
      <version>1.24.1</version>
    </dependency>

    <dependency>
      <!--
        Testing
      -->
      <groupId>io.temporal</groupId>
      <artifactId>temporal-testing</artifactId>
      <version>1.24.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

Next, you'll configure a local Temporal Service for development.

Set up a local Temporal Service for development with [Temporal CLI](https://docs.temporal.io/cli)
The fastest way to get a development version of the Temporal Service running on your local machine is to use Temporal CLI.

Temporal CLI is a tool for interacting with the Temporal Service from the command-line interface. It includes a self-contained distribution of the Temporal Service and [Web UI](https://docs.temporal.io/web-ui) as well which you can use for local development.

Install Temporal CLI on your local machine using the following instructions for your platform.

macOS
Windows
Linux
You can install the latest version with [Homebrew](https://brew.sh/) using the following command:

brew install temporal

Once you've installed Temporal CLI and added it to your PATH, open a new Terminal window and run the following command:

temporal server start-dev

This command starts a local Temporal Service. It starts the Web UI, creates the default [Namespace](https://docs.temporal.io/namespaces), and uses an in-memory database.

The Temporal Service will be available on localhost:7233.
The Temporal Web UI will be available at http://localhost:8233/.
Leave the local Temporal Service running as you work through tutorials and other projects. You can stop the Temporal Service at any time by pressing CTRL+C.

Change the Web UI port
The Temporal Web UI may be on a different port in some examples or tutorials. To change the port for the Web UI, use the --ui-port option when starting the server:

temporal server start-dev --ui-port 8080

The Temporal Web UI will now be available at http://localhost:8080/.

The temporal server start-dev command uses an in-memory database, so stopping the server will erase all your Workflows and all your Task Queues. If you want to retain those between runs, start the server and specify a database filename using the --db-filename option, like this:

temporal server start-dev --db-filename your_temporal.db

When you stop and restart the Temporal Service and specify the same filename again, your Workflows and other information will be available.

With your tooling installed, you're now ready to build Temporal apps on your local machine.