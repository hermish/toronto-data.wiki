# Analyses

The analysis script which is run is `transform/transform.R` which runs the function the analysis function in `transform/analysis.R`. Modify the `analyze` function in `transform/analysis.R` to run your own analysis:

    analyze <- function(data, output) {
        # High-level function which runs the sample functions which are used to
        # analyze the data provided. This function should be changed to
        # utilize the desired functions for analysis.
        #
        # @param data: the data frame which contains the information to be analyzed
        # @param output: a character which represents rgw directory of all output
        #   files; must end with '/'
    }

The `data` parameter represents the data frame which contains the current DineSafe data and the `output` parameter the desired relative directory of all the file output. It is recommended that other subroutines be defined in the file and run within the analyze function for easier unit testing. Three examples are provided: `inspection_histogram`, `pie_chart`, and `pizza_comparison`.

# Database

Uploading data to a MongoDM server is implemented in the `io/export.sh` bash script. In order to use this with an existing database you need to create the file `destination.txt` within the `literals/` folder. It must only contain the following contents:

    <mongo_db_server_ocation>
    <database_name>
    <collection_name>
    <username>
    <password>

# Unit Testing

The `test` folder contains useful utilities for unit testing of the analysis functions. The tests can be written in separate files within the folder, which are run in the `run_test.R` using the package `test_that`. A simple example is given, which tests the `inspection_histogram` function in `analysis.R`