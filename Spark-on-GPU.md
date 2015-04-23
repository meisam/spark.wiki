
# Goal
The main goal of this project to offload Spark operations to GPU to speed up its execution.

# Requirements
1. Scala 2.11
1. An OpenCL enabled GPU
1. Java 1.7

# How to run tests
1. You may need to run this command after checking out Spark's git repository.
    $ .$SPARK_HOME/dev/change-version-to-2.11.sh

1. use Maven to run the tests
    $ build/mvn -Pyarn -Phadoop-2.4 -Dscala-2.11 -Dhadoop.version=2.4.0 -DwildcardSuites=org.apache.spark.gpu test
